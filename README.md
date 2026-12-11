# rnet

Networking library for Ryn: **TCP**, **UDP**, **TLS (`TlsStream`)**, **WebSocket (`ws://` / `wss://`)**, **HTTP/1.1 client & server**, **HTTP Router**, and native **HTTPS**.

## Modules
- `rnet::tcp` — `connect`, `connect_host`, `listen`, `listen_port`, `TcpConn`, `TcpServer`, `resolve`
- `rnet::udp` — `bind`, `bind_port`, `UdpPeer`, `encode_packet`, `decode_packet`
- `rnet::tls` — `TlsStream` (raw encrypted TCP socket via Windows SChannel)
- `rnet::ws` — WebSocket client (`ws://` / `wss://`), RFC 6455 frame codec, and `accept_handshake`
- `rnet::router` — `Router` (`get`, `post`, `put`, `delete`, `:param` path matching)
- `rnet::url` — `Url::parse`, `scheme`, `host`, `port`, `path`, `query`, `is_https()`
- `rnet::http` — `get`, `post`, `request`, `Request`, `Response`, `HttpServer`, `HttpExchange`
- `rnet::https` — Native TLS transport for `https://` URLs
