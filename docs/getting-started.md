# Getting Started with rnet

`rnet` is the native networking library for **Ryn**, implemented directly in Ryn on top of OS sockets (`ws2_32.dll` / POSIX sockets) and Windows SChannel (`secur32.dll`) with zero external dependencies.

## Installation

Add `rnet` to your `ryn.yaml`:

```yaml
dependencies:
  rnet: "0.2.2"
```

## Available Modules

- `rnet::tcp` — TCP client/server sockets and DNS resolution
- `rnet::udp` — UDP peer sockets and framed packet helpers
- `rnet::tls` — Raw encrypted TCP streams (`TlsStream`)
- `rnet::ws` — WebSocket client (`ws://` / `wss://`), RFC 6455 frame codec, server handshake
- `rnet::http` — HTTP/1.1 client and server
- `rnet::https` — Native TLS transport for `https://` URLs
- `rnet::router` — Method and `:param` path router
- `rnet::url` — URL parser

## Guides

- **TCP & UDP** (`tcp-udp.md`)
- **TLS & HTTPS** (`tls-https.md`)
- **HTTP & Router** (`http-router.md`)
- **WebSocket** (`websocket.md`)
