# HTTP & Router (`rnet::http`, `rnet::router`, `rnet::url`)

## HTTP Client (`rnet::http`)

- `http::get(raw_url: str) -> Result<Response, String>`
- `http::post(raw_url: str, content_type: str, body: str) -> Result<Response, String>`
- `http::request(method: str, raw_url: str, headers: Vec<Header>, body: str) -> Result<Response, String>`

```ryn
use rnet::http

fun main() {
    res := http::get("https://httpbin.org/get")
    when res.is_ok() {
        r := res.unwrap()
        echo "Status: {r.status}"
        echo r.body
    }
}
```

## HTTP Server & Router

- `Router::new() -> Router`
- `router.route(method: String, pattern: String, handler_id: u32)`
- `router.get(pattern: String, handler_id: u32)` / `post` / `put` / `delete`
- `router.resolve(req: &http::Request) -> RouteMatch`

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
