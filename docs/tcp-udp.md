# TCP & UDP (`rnet::tcp`, `rnet::udp`)

## `rnet::tcp`

### Functions
- `connect(address: str) -> TcpConn` — Connects to `"host:port"`.
- `connect_host(host: str, port: u16) -> TcpConn` — Connects to `host` and `port`.
- `listen(address: str) -> TcpServer` — Binds and listens on `"ip:port"`.
- `listen_port(port: u16) -> TcpServer` — Binds and listens on `0.0.0.0:port`.
- `resolve(host: str) -> Vec<String>` — Resolves a hostname to IPv4/IPv6 addresses.

### Example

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

## `rnet::udp`

### Functions
- `bind(address: str) -> UdpPeer`
- `bind_port(port: u16) -> UdpPeer`
- `encode_packet(kind: u8, seq: u32, payload: str) -> String`
- `decode_packet(raw: String) -> UdpPacket`
