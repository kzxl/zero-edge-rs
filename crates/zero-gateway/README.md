# `zero-gateway`

Sovereign, ultra-high-throughput, sub-millisecond API Gateway and L7 reverse proxy engine.

## Capabilities

- **Prefix Radix Trie Router**: O(K) route matching
- **Multi-Strategy Atomic Load Balancers**: Round-Robin, Least-Connections, Random
- **Zero-Allocation Hot Path**: Cacheline-aligned pre-allocated buffer pool
- **Active Upstream Health Probing**: Autonomous circuit breaker
- **Lock-Free Rate Limiting**: Atomic Token Bucket limiter

## Usage

```toml
[dependencies]
zero-gateway = { git = "https://github.com/kzxl/zero-edge-rs.git", tag = "v0.1.0" }
```
