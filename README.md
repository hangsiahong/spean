# Spean

A distributed, stateless reverse-tunneling service built in Rust.

Expose any local port to the internet via `<name>.jersen.app` — with automatic HTTPS via Cloudflare Orange Proxy.  
No certbot. No letsencrypt. No single point of failure.

## Architecture

- **Engine**: [Pingora](https://github.com/cloudflare/pingora) (Cloudflare's Rust proxy framework)
- **Discovery**: SWIM gossip protocol (leaderless, no central DB)
- **Routing**: Consistent hashing (deterministic, stateless)
- **Multiplexing**: yamux (many HTTP streams over 1 tunnel)
- **SSL**: Cloudflare Orange Proxy (automatic edge certificates)

## Components

| Crate | Description |
|-------|------------|
| `spean-server` | Pingora-based relay server |
| `spean-client` | CLI binary for end users |
| `spean-common` | Shared protocol and hashing |

## Quick Start

```bash
# Start the server
cargo run -p spean-server -- --listen 0.0.0.0:8080

# In another terminal, expose a local service
cargo run -p spean-client -- --server ws://localhost:8080 --subdomain my-app --port 3000
```

## License

MIT
