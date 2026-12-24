## Monero Mining Proxy

A high-performance Monero mining proxy written in Rust. Combines multiple computers for Monero mining by acting as an intermediary between your miners and the mining pool. All miner wallet addresses are transparently replaced with your configured address.

## Features

- **Multi-computer aggregation** — connect any number of miners to one proxy
- **Address replacement** — all miners mine to your wallet, regardless of their local configuration
- **Cross-platform** — Linux and Windows builds included
- **High performance** — async I/O with Tokio for maximum throughput
- **Minimal dependencies** — small binary size, no bloat

## Quick Start

```bash
# Basic usage (replace with your wallet)
./monero-proxy --wallet 4...

# Custom pool and port
./monero-proxy --bind 0.0.0.0:4444 --pool pool.supportxmr.com:3333 --wallet 4...
```

## Usage

```
Usage: monero-proxy [OPTIONS] --wallet <WALLET>

Options:
      --bind <BIND>    Address to bind the proxy server (IP:Port)
                       [default: 0.0.0.0:3333]
      --pool <POOL>    Upstream mining pool address (host:port)
                       [default: pool.supportxmr.com:3333]
      --wallet <WALLET>  Your Monero wallet address for mining
  -h, --help           Print help
  -V, --version        Print version
```

## Example: Connecting Miners

1. Start the proxy on a central computer:
```bash
./monero-proxy --bind 0.0.0.0:3333 --wallet 48edfHu7V9Z...your_wallet_here
```

2. Configure each miner (XMRig, etc.) to connect to the proxy:
```
# In each miner's config
"url": "proxy_ip_address:3333"
"user": "anything"   # wallet address doesn't matter, proxy handles it
```

3. All miners will now collectively mine to your wallet.

## Environment Variables

- `RUST_LOG` — set log level: `error`, `warn`, `info`, `debug`
  ```bash
  RUST_LOG=debug ./monero-proxy --wallet 4...
  ```

## Architecture

```
┌─────────┐     ┌──────────────┐     ┌─────────┐
│  Miner 1 │────▶│              │────▶│         │
├─────────┤     │              │     │ Mining  │
│  Miner 2 │────▶│    Proxy     │────▶│  Pool   │
├─────────┤     │  (replaces   │     │         │
│  Miner 3 │────▶│   wallets)  │     │         │
├─────────┤     │              │     └─────────┘
│  ...    │────▶│              │
└─────────┘     └──────────────┘
```

## Building from Source

```bash
# Prerequisites: Rust toolchain
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Linux
cd mining-proxy
cargo build --release
./target/release/monero-proxy --wallet 4...

# Windows (cross-compile from Linux)
sudo apt install mingw-w64
cargo build --release --target x86_64-pc-windows-gnu
# Binary: target/x86_64-pc-windows-gnu/release/monero-proxy.exe

# Windows (native with MSVC)
cargo build --release --target x86_64-pc-windows-msvc
```

## Supported Pools

Any Monero mining pool using the Stratum protocol:
- `pool.supportxmr.com:3333`
- `mine.xmr.pt:443`
- `xmrpool.eu:3333`
- `gulf.moneroocean.stream:10128`
- Custom pools

## License

Open source software.
