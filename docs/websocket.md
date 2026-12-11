# WebSocket (`rnet::ws`)

Supports `ws://` and `wss://` clients, RFC 6455 frame encoding/decoding, and server-side handshake acceptance.

## Constants
- `OP_TEXT: u8 = 1`
- `OP_BINARY: u8 = 2`
- `OP_CLOSE: u8 = 8`
- `OP_PING: u8 = 9`
- `OP_PONG: u8 = 10`

## Client API
- `ws::connect(raw_url: String) -> Result<WsClient, String>`
- `client.ok() -> bool`
- `client.send_text(text: String) -> bool`
- `client.send_binary(data: Vec<u8>) -> bool`
- `client.ping(payload: String) -> bool`
- `client.recv() -> Option<WsMessage>`
- `client.close()`

```ryn
use rnet::ws

fun main() {
    res := ws::connect(String("wss://echo.websocket.events"))
    when res.is_err() { return }
    mut client := res.unwrap()
    client.send_text(String("Hello WebSocket!"))
    msg := client.recv()
    when msg.is_some() {
        echo msg.unwrap().text
    }
    client.close()
}
```

## Server / Codec Helpers
- `ws::accept_handshake(req: &http::Request) -> Option<http::Response>`
- `ws::encode_frame(opcode: u8, payload: Vec<u8>, masked: bool) -> Vec<u8>`
- `ws::decode_frame(raw: Vec<u8>) -> Option<WsMessage>`
- `ws::compute_accept(sec_key: String) -> String`
