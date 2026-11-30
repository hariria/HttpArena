# Proa

Proa compiles the Fortunes HTML component and serves HTTP/1.1, HTTP/2 (TLS + h2c), HTTP/3 (QUIC), gRPC, and WebSocket over thread-per-core Axum/Hyper workers with `mimalloc` v2, `SO_REUSEPORT`, `TCP_NODELAY`, `simd-json-derive` for the dataset JSON, thread-local `libdeflater` gzip compression, TLS 1.3 (`TLS_AES_128_GCM_SHA256` via `aws-lc-rs`), `quinn` + `h3`, and per-worker `deadpool-postgres` pools.

- **`:8080` TCP**: HTTP/1.1 (`/baseline11`, `/pipeline`, `/delay/{ms}`, `/json/{count}`, `/echo`, `/async-db`, `/fortunes`), WebSocket (`/ws`), and cleartext h2c gRPC (`/benchmark.BenchmarkService/GetSum`).
- **`:8081` TCP (TLS 1.3, ALPN `http/1.1`)**: `/baseline11`, `/json/{count}`, and zero-copy `/echo`.
- **`:8082` TCP (h2c)**: `/baseline2` and `/json/{count}`.
- **`:8443` TCP (TLS 1.3, ALPN `h2`)**: `/baseline2`, `/static/*` (read fresh from disk with `.br`/`.gz` precompressed selection), and TLS gRPC (`/benchmark.BenchmarkService/GetSum`).
- **`:8443` UDP (QUIC / TLS 1.3, ALPN `h3`)**: per-worker `SO_REUSEPORT` `quinn` + `h3` serving `/baseline2` and `/static/*`.

## HTTP/1.1 connection handling

- **Idle connections hold no buffers** (`src/park.rs`). hyper keeps an 8 KiB read buffer and an 8 KiB write buffer for the life of a connection. Once a worker holds more than 1,024 connections, a keep-alive connection that has answered everything and flushed it is taken apart with `Connection::into_parts`, and the socket waits for readability with nothing allocated. The next request gets a fresh hyper connection, with any bytes hyper had already read replayed into it. Below that threshold the buffers are kept, which is faster on busy connections.
- **Crowded workers hand TLS sessions to the kernel** (`src/ktls.rs`). On `:8081`, a worker already holding more than 1,024 connections runs the TLS 1.3 handshake in rustls, reading whole records so nothing past the client's Finished is buffered, then installs the traffic keys with `TCP_ULP` "tls". The kernel runs the record layer from there, so the connection keeps no rustls state or buffers. Below that threshold sessions stay in rustls, because aws-lc's AES-GCM in user space is cheaper per request than the kernel's on CPUs without VAES. A host without the `tls` module serves every session with rustls.
- **The first read does the HTTP/2 detection** on `:8080`. The bytes are replayed into whichever protocol serves the connection, so no `peek` is added in front of hyper's own read.
- **`TCP_NODELAY` is set on the listeners** and inherited by accepted sockets, which saves a `setsockopt` per connection.
- **`/delay/{ms}` waits on a per-worker timer** (`src/timer.rs`): a deadline queue and a `timerfd` in the worker's own event loop, accurate to microseconds, instead of tokio's whole-millisecond wheel. Expired deadlines are also released whenever a new delay starts. Nothing is released before its deadline.
