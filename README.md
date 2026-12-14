# ZeroEdge [Rust]

> **High-throughput Rust edge networking, L7 API gateway, declarative Caddy proxy control, zero-alloc FastCGI framing, sandboxed VFS, and Linux `/proc` telemetry.**

[![Crates](https://img.shields.io/badge/Crates-5-0284c7.svg)](Cargo.toml)
[![Depends on](https://img.shields.io/badge/Core-zero-core--rs-64748b.svg)](https://github.com/kzxl/zero-core-rs)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Crates Overview

| Crate | Capabilities | Target Environments |
| :--- | :--- | :--- |
| **[`zero-gateway`](crates/zero-gateway)** | Prefix Radix Trie L7 router, atomic load balancers, lock-free rate limiter, active circuit breaker | Edge API gateway (`ZGate`) |
| **[`zero-caddy`](crates/zero-caddy)** | Caddy v2 Caddyfile & JSON route builders, Admin API (`POST /load`) | Dynamic SSL reverse proxy (`ZPanl`) |
| **[`zero-fastcgi`](crates/zero-fastcgi)** | Pure-Rust zero-alloc FastCGI v1.0 framing & PHP-FPM Unix socket client | PHP app hosting (`ZPanl`) |
| **[`zero-vfs`](crates/zero-vfs)** | Virtual file system sandbox, path-traversal guard, atomic rename, MIME engine | Web File Manager (`ZPanl`) |
| **[`zero-sys`](crates/zero-sys)** | Zero-alloc Linux `/proc` telemetry, Systemd control, POSIX permissions | Linux edge hosts (`ZPanl`) |

---

## Installation

```toml
[dependencies]
zero-gateway = { git = "https://github.com/kzxl/zero-edge-rs.git", tag = "v0.1.0" }
zero-caddy = { git = "https://github.com/kzxl/zero-edge-rs.git", tag = "v0.1.0" }
zero-fastcgi = { git = "https://github.com/kzxl/zero-edge-rs.git", tag = "v0.1.0" }
zero-vfs = { git = "https://github.com/kzxl/zero-edge-rs.git", tag = "v0.1.0" }
zero-sys = { git = "https://github.com/kzxl/zero-edge-rs.git", tag = "v0.1.0" }
```

---

## Quick Start

### Caddy Config & FastCGI Binary Framing (`zero-caddy` & `zero-fastcgi`)

```rust
use zero_caddy::{VhostBuilder, VhostDescriptor, VhostKind};
use zero_fastcgi::FastCgiRequestBuilder;

let desc = VhostDescriptor::new("example.com", "/var/www/example.com", VhostKind::PhpFpm);
let caddyfile = VhostBuilder::build_caddyfile(&desc, Some("unix//run/php/php8.2-fpm.sock"));

let mut stream_buf = [0u8; 1024];
let mut builder = FastCgiRequestBuilder::new(1, &mut stream_buf);
let written = builder.build_request("GET", "/index.php", &[], &[]).unwrap();
```

---

## Build & Test

```powershell
cargo test --workspace
```

---

## License

Licensed under the [MIT License](LICENSE).
