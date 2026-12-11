# rnet

Networking library for **Ryn**: **TCP**, **UDP**, **TLS (`TlsStream`)**, **WebSocket (`ws://` / `wss://`)**, **HTTP/1.1 client & server**, **HTTP Router**, and native **HTTPS**.

Zero external dependencies — implemented directly in Ryn on top of OS sockets (`ws2_32.dll` / POSIX sockets) and Windows SChannel (`secur32.dll`) for native TLS.

## Installation

Add `rnet` to your `ryn.yaml`:

```yaml
dependencies:
  rnet: "0.2.2"
```

## Modules

| Module | Summary |
| --- | --- |
| `rnet::tcp` | TCP client/server sockets (`connect`, `connect_host`, `listen`, `listen_port`, `TcpConn`, `TcpServer`, `resolve`) |
| `rnet::udp` | UDP datagrams and framed packet helpers (`bind`, `bind_port`, `UdpPeer`, `encode_packet`, `decode_packet`) |
| `rnet::tls` | Encrypted TCP socket (`TlsStream`) using Windows SChannel |
| `rnet::ws` | WebSocket client (`ws://` / `wss://`), RFC 6455 frame codec (`encode_frame`, `decode_frame`), and `accept_handshake` |
| `rnet::router` | HTTP method/path router (`Router::get`, `post`, `put`, `delete`, `:param` matching) |
| `rnet::http` | HTTP/1.1 client & server (`get`, `post`, `request`, `Request`, `Response`, `HttpServer`, `HttpExchange`) |
| `rnet::https` | Native TLS transport for `https://` requests |
| `rnet::url` | URL parser (`Url::parse`, `scheme`, `host`, `port`, `path`, `query`, `is_https()`) |

---

## Quick Start

### HTTP / HTTPS Client (`rnet::http`)

```ryn
use rnet::http

fun main() {
    res := http::get("https://httpbin.org/get")
    when res.is_ok() {
        r := res.unwrap()
        echo "Status: {r.status}"
        echo r.body
    } else {
        echo "Request failed: {res.unwrap_err()}"
    }
}
```

Sending a `POST` request with a body:

```ryn
use rnet::http

fun main() {
    res := http::post("https://httpbin.org/post", "application/json", "{\"hello\":\"ryn\"}")
    when res.is_ok() {
        echo res.unwrap().body
    }
}
```

### HTTP Server & Router (`rnet::http` + `rnet::router`)

```ryn
use rnet::http
use rnet::router

fun main() {
    mut r := router::Router::new()
    r.get(String("/"), 1)
    r.get(String("/users/:id"), 2)

    mut srv := http::HttpServer::bind_port(8080)
    when !srv.is_ready() { return }

    while true {
        mut ex := srv.accept()
        when !ex.is_valid() { continue }
        m := r.resolve(&ex.request)
        when m.matched && m.handler_id == 1 {
            ex.send_text(200, "Hello from rnet!")
        } else when m.matched && m.handler_id == 2 {
            ex.send_json(200, "{\"ok\":true}")
        } else {
            ex.send_text(404, "Not Found")
        }
    }
}
```

### Raw TLS Socket (`rnet::tls`)

```ryn
use rnet::tls

fun main() {
    mut stream := tls::TlsStream::connect(String("example.com"), 443)
    when !stream.ok() {
        echo "TLS handshake failed"
        return
    }
    stream.write(String("GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n"))
    reply := stream.read()
    echo reply
    stream.close()
}
```

### WebSocket Client (`rnet::ws`)

```ryn
use rnet::ws

fun main() {
    res := ws::connect(String("wss://echo.websocket.events"))
    when res.is_err() {
        echo "WS error: {res.unwrap_err()}"
        return
    }
    mut client := res.unwrap()
    client.send_text(String("Hello WebSocket!"))
    msg := client.recv()
    when msg.is_some() {
        echo msg.unwrap().text
    }
    client.close()
}
```

### TCP & UDP (`rnet::tcp`, `rnet::udp`)

```ryn
use rnet::tcp

fun main() {
    mut conn := tcp::connect_host("127.0.0.1", 9000)
    when conn.is_ready() {
        conn.write("ping\n")
        echo conn.read()
        conn.close()
    }
}
```

---

## API Reference

### `rnet::tcp`
- `connect(address: str) -> TcpConn`
- `connect_host(host: str, port: u16) -> TcpConn`
- `listen(address: str) -> TcpServer`
- `listen_port(port: u16) -> TcpServer`
- `resolve(host: str) -> Vec<String>`

### `rnet::udp`
- `bind(address: str) -> UdpPeer`
- `bind_port(port: u16) -> UdpPeer`
- `encode_packet(kind: u8, seq: u32, payload: str) -> String`
- `decode_packet(raw: String) -> UdpPacket`

### `rnet::tls`
- `TlsStream::connect(host: String, port: u16) -> TlsStream`
- `stream.ok() -> bool`
- `stream.write(data: String) -> bool` / `stream.write_vec(data: Vec<u8>) -> bool` / `stream.write_bytes(ptr: *u8, len: u64) -> bool`
- `stream.read() -> String` / `stream.read_vec() -> Vec<u8>`
- `stream.close()`

### `rnet::ws`
- `ws::connect(raw_url: String) -> Result<WsClient, String>`
- `client.ok() -> bool`
- `client.send_text(text: String) -> bool` / `client.send_binary(data: Vec<u8>) -> bool` / `client.ping(payload: String) -> bool`
- `client.recv() -> Option<WsMessage>`
- `client.close()`
- `ws::accept_handshake(req: &http::Request) -> Option<http::Response>`
- `ws::encode_frame(opcode: u8, payload: Vec<u8>, masked: bool) -> Vec<u8>`
- `ws::decode_frame(raw: Vec<u8>) -> Option<WsMessage>`
- Opcodes: `OP_TEXT`, `OP_BINARY`, `OP_CLOSE`, `OP_PING`, `OP_PONG`

### `rnet::router`
- `Router::new() -> Router`
- `router.route(method: String, pattern: String, handler_id: u32)`
- `router.get(pattern: String, handler_id: u32)` / `post` / `put` / `delete`
- `router.resolve(req: &http::Request) -> RouteMatch`

### `rnet::http` & `rnet::url`
- `http::get(raw_url: str) -> Result<Response, String>`
- `http::post(raw_url: str, content_type: str, body: str) -> Result<Response, String>`
- `http::request(method: str, raw_url: str, headers: Vec<Header>, body: str) -> Result<Response, String>`
- `http::parse_request(raw: String) -> Result<Request, String>` / `http::parse_response(raw: String) -> Result<Response, String>`
- `Url::parse(raw: str) -> Url`

## Documentation

- [Getting Started](https://github.com/rynlanguage/rnet/blob/main/docs/getting-started.md)
- [TCP & UDP](https://github.com/rynlanguage/rnet/blob/main/docs/tcp-udp.md)
- [TLS & HTTPS](https://github.com/rynlanguage/rnet/blob/main/docs/tls-https.md)
- [HTTP & Router](https://github.com/rynlanguage/rnet/blob/main/docs/http-router.md)
- [WebSocket](https://github.com/rynlanguage/rnet/blob/main/docs/websocket.md)

## License

Licensed under the [Mozilla Public License 2.0 (MPL-2.0)](LICENSE).
