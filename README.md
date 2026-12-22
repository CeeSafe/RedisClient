# redis

An async Redis client for CeeSafe: RESP2 and RESP3, TLS, pipelines, transactions, Lua scripts, pub/sub and a
connection pool. It is written for CeeSafe's port of Laravel for Rust, whose cache, session and queue drivers need
Redis, and its feature set follows what those drivers use.

```ceesafe
import redis.RedisConfig;
import redis.RedisConnection;
import redis.RedisPool;
import redis.RedisScript;
import redis.SetOptions;

let config = RedisConfig.parse("redis://app:secret@cache.internal:6379/1?client_name=web&timeout=2")?;
let pool = RedisPool.create(config, 16)?;          // share it between every task of the server

var lease = await pool.acquire()?;
let c = lease.connection();
await c.setEx("user:1:name", "Ada", 3600)?;
let name = await c.get("user:1:name")?;            // String?: null for a missing key
let taken = await c.setWith("lock:report", "token-1", SetOptions.create().ifAbsent().expireMillis(10000))?;
let hits = await c.incrBy("hits", 1)?;

let release = RedisScript.create("""
    if redis.call("get",KEYS[1]) == ARGV[1] then return redis.call("del",KEYS[1]) else return 0 end
    """)?;
let released = await c.runScript(release, ["lock:report"][..], ["token-1"][..])?;  // EVALSHA, EVAL on NOSCRIPT
```

## What it does

- **Connecting.** `RedisConfig.parse` reads `redis://[[user]:password@]host[:port][/db][?option=…]`, `rediss://` for
  TLS, and `unix:///path/redis.sock` (or `redis+unix://`) for a Unix domain socket. Options: `db`, `protocol`
  (`2`, `3`), `client_name`, `connect_timeout` and `timeout` in seconds, `user`, `password`, and `insecure` (or the
  fragment `#insecure`) for `rediss://`. `RedisConfig.create(host, port)` and `unixSocket(path)` build one directly,
  with `password`, `credentials`, `database`, `clientName`, `connectTimeout`, `commandTimeout`, `protocol`, `useTls`
  and `tlsName`. `connect` tries every address the host resolves to, in order.
- **Handshake.** `HELLO 3` with `AUTH` and `SETNAME` in one round trip. A server without `HELLO` (before Redis 6)
  gets RESP2 with `AUTH` and `CLIENT SETNAME`; `protocol=2` asks for RESP2 directly. Then `SELECT`. A refused login is
  `RedisError.Auth(kind)`: `WRONGPASS`, `NOAUTH` or `NOPERM`.
- **TLS** through ceetls (OpenSSL 3). `rediss://` checks the server's certificate against Mozilla's roots and the host
  name or IP address; `useTls(config)` takes a private CA (`trustPem`) or a client certificate. Build one
  `RedisConfig` and share it: it holds the loaded trust store.
- **Values.** `RedisValue` holds every RESP2 and RESP3 type: simple string, error, integer, bulk string, array,
  null, map, set, double, boolean, big number, verbatim string and push (RESP3 attributes are read and dropped).
  Accessors read a reply the same in either protocol: `text()`, `bytes()`, `integer()` and `double()` accept the
  bulk strings RESP2 sends for numbers, `boolean()` takes `0` and `1`, `field(key)` reads a map or a RESP2 key/value
  array, `items()` an array, set or map.
- **Commands.** `command(cmd)` runs any `RedisCommand` (`RedisCommand.of(["HSET", "h", "f", "v"][..])`, or `create`
  and `arg`, `bytes`, `int`, `uint`, `float`) and gives the reply, with an error reply as `RedisError.Server(kind)`
  and its message in `lastError()`; `raw` keeps error replies as values; `run(parts)` is the short form. Typed
  helpers cover what Laravel's drivers use: `get`, `getBytes`, `set`, `setBytes`, `setWith` (`NX`/`XX`,
  `EX`/`PX`/`EXAT`/`PXAT`/`KEEPTTL`), `setGet`, `setEx`, `pSetEx`, `setNx`, `mget`, `mset`, `del`, `delMany`,
  `exists`, `existsMany`, `expire`, `pexpire`, `persist`, `ttl`, `pttl`, `incr`, `incrBy`, `decrBy`, `incrByFloat`;
  lists (`lpush`, `rpush`, `lpop`, `rpop`, `llen`, `lindex`, `lrange`, `lrem`, `blpop`, `brpop`); sorted sets
  (`zadd`, `zaddMany`, `zrem`, `zscore`, `zincrBy`, `zcard`, `zcount`, `zrange`, `zrangeByScore`,
  `zrangeByScoreLimit`, `zremRangeByRank`, `zremRangeByScore`); hashes (`hset`, `hsetMany`, `hget`, `hdel`,
  `hgetAll`, `hincrBy`, `hexists`, `hlen`); sets (`sadd`, `srem`, `smembers`, `sismember`, `scard`); `publish`,
  `ping`, `flushDb`, `dbSize`, `select`, `watch`, `unwatch`.
- **Scripts.** `eval`, `evalSha`, `scriptLoad`, and `runScript(RedisScript, keys, args)`, which sends `EVALSHA` with
  the script's SHA-1 and falls back to `EVAL` when the server answers `NOSCRIPT`.
- **SCAN.** `RedisScan.matching("cache:*")?` with `count(n)`; `await scan.next(mut c)?` gives keys one at a time
  until `null`, fetching pages as needed.
- **Pipelines and transactions.** `pipeline(p)` sends every command of a `RedisPipeline` in one write and gives the
  replies in order, error replies as values. `transaction(p)` wraps them in `MULTI`/`EXEC` in the same round trip: a
  command refused while queuing is `Server(EXECABORT)` with its error in `lastError()`, a changed `WATCH`ed key is
  `TransactionAborted`.
- **Pub/sub** on a connection of its own: `RedisSubscriber.connect(config)`, `subscribe`, `psubscribe`,
  `unsubscribe`, `punsubscribe`, and `next(mut message)`, which gives `message.channel`, `message.payload` (bytes;
  `text()` as UTF-8), and `message.pattern` with `matched` for pattern subscriptions. It works over RESP2 and RESP3;
  waiting in `next` can be cancelled or put under `Async.timeout` and the subscriber stays usable.
- **Pushes.** RESP3 pushes that arrive between replies, such as client-side caching invalidations after
  `CLIENT TRACKING ON`, are queued for `takePush()`.
- **Timeouts and cancellation.** `connectTimeout` (5 s by default) bounds resolving, TCP, TLS and the handshake.
  `commandTimeout` (none by default) bounds each reply; `commandWithin(cmd, ms)` sets one for a single command.
  `blpop`/`brpop` extend it by their own timeout. Every operation can be cancelled. A timeout, cancellation or
  failure partway leaves the reply unread, so the connection reports `RedisError.Broken` from then on
  (`isReady()` is false): drop it. An error reply is an answer, not a failure: the connection stays usable.
- **Pool.** `RedisPool.create(config, max)` shares up to `max` connections between every task, on any worker of
  `Async.runWorkers`. `var lease = await pool.acquire()?;` then `lease.connection()`; the lease's drop returns it.
  Connections open lazily. One that can't be reused safely is dropped instead: broken, in a `MULTI`, with keys under
  `WATCH`, on another database than its configuration's, after a command that changes the session (`SUBSCRIBE`,
  `CLIENT TRACKING`, `HELLO`, `AUTH`, …, alone or in a pipeline), or older than `lifetime(ms)`. One idle longer than
  `idleLimit(ms)` (a minute by default) is checked with `PING` when next taken and replaced if that fails, so the
  pool recovers from a restarted server. A cancelled or failed `acquire` gives its slot back. `lease.discard()`
  drops the connection explicitly.
- **Cluster.** `RedisConfig.cluster(["redis://10.0.0.1:7000", "redis://10.0.0.2:7000"][..])?` makes connections and
  pools for a Redis Cluster, through any of its nodes; the same commands work on them. A connection keeps the map of
  hash slots and at most one session with each node, opened when first needed, sends each command to its key's node,
  and follows `MOVED`, `ASK`, `TRYAGAIN` and a failover's `READONLY`. `MGET`, `MSET`, `DEL`, `UNLINK`, `EXISTS` and
  `TOUCH` over several slots are divided (and so aren't atomic); `FLUSHDB`, `DBSIZE`, `KEYS` and `SCRIPT LOAD` go to
  every primary; `RedisScan` walks each. A pipeline is divided between the nodes, one node after another, so its
  commands on one slot run in order; one for every primary runs after all that are before it and before all that
  follow. A `transaction` needs its keys in one slot (`{user:1}:name`; `RedisCluster.slotOf(key)`). Other commands
  over several slots fail with `CROSSSLOT`, and those that need one server's session (`MULTI`, `WATCH`, `SELECT`,
  `CLIENT SETNAME`, `WAIT`, `WAITAOF`, a raw `SCAN`) with `ERR`. A command whose session was lost partway may have
  run, so it fails and isn't sent again; the next one reads the map anew. Replicas are never read from.
- **Sentinel.** `RedisConfig.sentinel("mymaster", ["redis://10.0.0.1:26379"][..])?` asks the Sentinels for the primary
  at each connect, and checks its `ROLE`. The Sentinels share the connect timeout, as a cluster's nodes do at the
  first connect, so one that hangs, or that names a server that does, is passed over. The URLs' credentials and TLS
  are the Sentinels'; set the primary's on the result. A connection that got `READONLY` isn't reused, so a pool finds
  the new primary after a failover.
- **Errors.** `RedisError` is `Io`, `Tls`, `OutOfMemory`, `Server(kind)`, `Auth(kind)`, `Timeout`, `Protocol`,
  `UnexpectedReply`, `NotText`, `Closed`, `Broken`, `Config`, `TooLarge` or `TransactionAborted`. `ServerErrorKind`
  names the first word of an error reply: `WRONGTYPE`, `NOSCRIPT`, `NOAUTH`, `WRONGPASS`, `NOPERM`, `BUSY`,
  `LOADING`, `READONLY`, `EXECABORT`, `MOVED`/`ASK`, `TRYAGAIN`/`CLUSTERDOWN`, `OOM`, `MISCONF`, `NOPROTO`, or `ERR`.
  `RedisErrors.describe(e)` gives a sentence.
- **Limits.** One value may be 512 MiB at most (Redis's own `proto-max-bulk-len`) and nesting 512 levels deep;
  larger is `TooLarge`. A reply is parsed once it has arrived whole: a first pass measures it without allocating,
  then it is decoded.

## Not yet

- Reading from a cluster's replicas, and sending a pipeline's parts to several nodes at once.
- Sharded pub/sub (`SSUBSCRIBE`) messages arrive as messages, but `ssubscribe` has no helper.
- Retrying a command on a pooled connection the server closed while it sat idle for less than `idleLimit`: that
  command fails (`Closed` or `Io`) and the next lease opens a fresh connection.
- TLS over a Unix socket.

## Tests

```sh
ceesafec test --jobs 2                     # unit tests, and live tests if /usr/bin/redis-server is installed
REDIS_SERVER=/path/to/redis-server ceesafec test --jobs 2   # live tests with another redis-server
ceesafec test --jobs 2 --sweep cancel
```

The unit tests cover the RESP parser and writer (every RESP2 and RESP3 type, replies that arrive in pieces, input
that is not RESP, limits), commands and options as sent, URL parsing, error kinds, the value accessors, which
commands change a session, and SHA-1 names of scripts.

Each live test starts its own `redis-server` on 127.0.0.1 on a free port, with `--save '' --appendonly no` and a
temporary directory, and stops it when the test ends. Without redis-server they pass without running. They cover:

- **Connecting:** RESP3, RESP2 and the automatic choice; client names and databases; a server without `HELLO` (renamed
  away) falling back to RESP2; a Unix socket.
- **Authentication:** `requirepass` (none, wrong, right) in both protocols, ACL users, percent-encoded credentials
  in a URL, and `NOPERM`.
- **Commands:** strings, expiry, counters, binary and 1 MiB values, `WRONGTYPE` and other errors; lists, sorted sets,
  hashes and sets in both protocols; blocking pops between two connections; every RESP3 type from the server
  (`DEBUG PROTOCOL`).
- **Scripts:** `EVAL`, `EVALSHA` and the `NOSCRIPT` fallback, Laravel's lock release and delayed-job migration
  scripts, and a 100,000-item reply.
- **Batches:** 1,000-command pipelines, transactions with runtime errors, `EXECABORT`, and `WATCH` conflicts; `SCAN`.
- **Pub/sub and pushes:** channels and patterns in both protocols, a timed-out wait, binary payloads, and
  client-side caching invalidations.
- **Failures:** command and connect timeouts, a cancelled command, a connection killed by the server.
- **Pool:** reuse and the cases that drop a connection; 12 tasks over 4 workers sharing 3 connections; cancelled
  acquires; recovery after the server restarts.
- **TLS:** a CA and server certificate made with `openssl` in the test's directory, checked by host name and by IP
  address; the public roots and a wrong name refused; `#insecure`; RESP2 and the pool over TLS. The server must be
  built with TLS; `OPENSSL` names another `openssl` than `/usr/bin/openssl`.
- **Cluster:** three primaries and a replica: commands, `SCAN`, pipelines and scripts over all of them, a slot that
  moves under an open connection (`ASK`, `MOVED`), a handover to the replica, and a primary that is killed.
- **Sentinel:** a Sentinel that is down, a service none knows, and a failover to the replica. `tests/cluster.cee` has
  the cases that real servers don't give on demand, against fake nodes.

A live test that panics (as under `--sweep alloc`, where the test harness's own allocations fail) leaves its
redis-server running.

## License

RedisClient is licensed under the GNU General Public License, version 2 only ([COPYING](COPYING)).
