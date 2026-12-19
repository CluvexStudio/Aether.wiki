# Library

Besides the `aether` binary, the crate builds `libaether.a` and `libaether.so` with a C API, so an application can link the core instead of running it. The iOS client uses it, and a Go program can use it through cgo.

```sh
cd aether
cargo build --release              # binary and both libraries
cargo build --release --bin aether # binary only
```

Everything lands in `aether/target/release/`.

The API is handle based and polled, with no callbacks, so it is safe from any runtime. `aether_core_start` runs the whole pipeline and returns a job handle, `aether_job_poll` reports progress and `aether_job_cancel` stops it. Separate calls cover each step: identity, Zero Trust sign-in, scan, verification and the tunnel. Every reply is JSON, every returned string is freed with `aether_string_free`, and no panic crosses the boundary. The header is `ios/Shared/aether.h` in the Oblivion client.

The data path is channel based with no tun code, so the host feeds packets in and reads them out itself.
