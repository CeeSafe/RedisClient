# Gaps found in CeeSafe

Gaps met while writing this Redis client for CeeSafe's port of Laravel for Rust, to fix later. Each says what it is,
what Laravel needs it for, and how it was worked around here, if it was.

Checked against: ceesafec 0.95.107, ceetls 972652b.

| Gap | Kind | Laravel needs it for | Here |
|---|---|---|---|
| ceetls's `TlsStream` wraps only an `AsyncTcpStream`. It can't run over a Unix domain socket or another stream, though async interface methods with generics would allow it. | workaround | `REDIS_SCHEME=tls` with a socket path, rare; any TLS over a stream that is not TCP. | Unix sockets connect without TLS; a configuration with both is `RedisError.Config`. The connection keeps an enum of the three transports and matches it in each read and write. |
| `?` converts an `AllocError` only into a variant that carries it (`@from Variant(AllocError)`); a unit variant such as `OutOfMemory` can't be the target. | workaround | Every driver's error enum, where out of memory needs no payload. | A package function `allocated(r)` maps `Result<void, AllocError>` to `RedisError.OutOfMemory`, called around each allocation that `?` would otherwise take. |
| An error enum can't carry an owned message cheaply: a `StringView` in an enum needs a region parameter, and a `String` makes the error non-Copy for every `?` and `match`. | workaround | Laravel's exceptions show the server's message (`WRONGTYPE Operation against a key …`). | `RedisError.Server(kind)` carries the first word as an enum; the whole message is `connection.lastError()`. A failed connect has no connection, so `Auth(kind)` names `WRONGPASS`, `NOAUTH` or `NOPERM` only. |
| `private` is private to the file, so a struct's methods can't be split over files and still reach its private fields. | workaround | Large clients split by area (connection, commands, pub/sub). | Fields without a modifier are package-internal where another file needs them; `commands.cee` reaches the command timeout through a package-internal accessor. |
| `as` refuses conversions that can lose nothing in context: a non-negative `i32` loop variable to `u64`, `usize` to `i64`, `i64` to `f64`, `i64` to `u64` after a sign check. | workaround | Counters and scores move between `i64`, `u64` and `f64` throughout the cache and queue. | `truncate<u64>(i)`, `truncate<i64>(i)`, `round<f64>(n)`. |
| `ChildOptions` can't ask for a child to be killed when the parent dies, and a panic runs no drops. | workaround | Test suites that start a server (Redis, MySQL, Postgres) per test. | Each live test stops its redis-server in a drop. A test that panics, as under `--sweep alloc`, leaves its server running; the README says so. |
| `Process.spawn` and `Process.run` take `borrow Vector<StringView>`, not a slice, so a literal argument list is copied into a vector first. | workaround | Artisan commands and tests that run programs. | Tests build the vector (`openssl(...)` in `tests/live_tls.cee`). |
| An empty slice literal `[][..]` has no type in one arm of an `if` expression (N0259) even when the other arm gives one. | workaround | Optional lists of keys and arguments. | Written as statements. |
| A method can't share a field's name (N0228). | workaround | Accessors named after what they return (`subscriber.connection()`). | The field is `session`. |

Not settled: Redis Cluster and Sentinel aren't implemented here (not a language gap); see the README's "Not yet".
