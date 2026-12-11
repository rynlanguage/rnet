# TLS & HTTPS (`rnet::tls`, `rnet::https`)

## `rnet::tls`

`TlsStream` provides an encrypted TCP socket using native Windows SChannel (`secur32.dll`).

### Methods
- `TlsStream::connect(host: String, port: u16) -> TlsStream`
- `stream.ok() -> bool`
- `stream.write(data: String) -> bool`
- `stream.write_vec(data: Vec<u8>) -> bool`
- `stream.write_bytes(ptr: *u8, total_len: u64) -> bool`
- `stream.read() -> String`
- `stream.read_vec() -> Vec<u8>`
- `stream.close()`

### Example

```ryn
use rnet::tls

fun main() {
    mut stream := tls::TlsStream::connect(String("example.com"), 443)
    when !stream.ok() {
        echo "TLS handshake failed"
        return
    }
    stream.write(String("GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n"))
    echo stream.read()
    stream.close()
}
```

## `rnet::https`

Used automatically by `rnet::http::get`, `post`, and `request` whenever the URL uses the `https://` scheme.
