# rnet Documentation

Full reference and guides for **rnet** (`0.2.3`) — native networking for Ryn.

## Guides
- [Getting Started](docs/getting-started.md)
- [TCP & UDP](docs/tcp-udp.md)
- [TLS & HTTPS](docs/tls-https.md)
- [HTTP & Router](docs/http-router.md)
- [WebSocket](docs/websocket.md)

## Quick Overview
- `rnet::tcp` — `connect`, `connect_host`, `listen`, `listen_port`, `resolve`
- `rnet::udp` — `bind`, `bind_port`, `encode_packet`, `decode_packet`
- `rnet::tls` — `TlsStream::connect(host, port)` (Windows SChannel)
- `rnet::ws` — `ws::connect(url)` (`ws://` / `wss://`), `accept_handshake`, `encode_frame`, `decode_frame`
- `rnet::http` — `http::get`, `http::post`, `http::request`, `HttpServer`, `HttpExchange`
- `rnet::router` — `Router` with `.get`, `.post`, `.put`, `.delete`, and `:param` matching
- `rnet::https` — Native TLS transport for `https://` URLs
- `rnet::url` — `Url::parse`
