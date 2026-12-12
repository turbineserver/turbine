# turbine

A production API server for avin. Every connection and every request runs on a lightweight thread,
and long-lived services run as actors, so one process carries very heavy traffic.

turbine is built on the HTTP engine of avin's standard library (`avin.net.http`): it answers
requests through the engine's server, with the engine's `ServerRequest`, `Response` and `Handler`.

## Routers

A `Router` is an immutable value. `router()` makes an empty one, and each of `get`, `post`, `put`,
`patch`, `delete`, `head`, `options` and `route(method, …)`, `use` and `mount` answers a new router,
leaving the one it was called on as it was:

```avin
import avin.net.http
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{Middleware, router}

user(r: ServerRequest) -> Response = Response.text(200, s"user ${r.param("id")}")

me(r: ServerRequest) -> Response = Response.text(200, "the signed-in user")

val users = router().get("/me", me).get("/:id", user)

val app = router().get("/health", _ -> Response.text(200, "ok")).mount("/users", users)

main()
  val table = app.compile().ok.get
  val server = http.serve("127.0.0.1", 8080, table.handle).ok.get
  server.join()
```

A router knows nothing of where it is mounted: its patterns are relative, routers nest to any depth,
and one router may be mounted in several places. Patterns are written as the engine's router writes
them: `:name` matches one segment that is not empty and binds it, a last segment `*name` binds the
rest of the path, and any other segment matches its own text. Segments are compared with their
escapes decoded, and a trailing `/` is a segment of its own, so `/users/` is not `/users`.

### Specificity, not declaration order

A request is answered by the route of its method whose pattern matches its path most specifically,
wherever in the tree each route was declared and in whatever order. Reading two patterns from the
left, the first position where their segments differ in kind decides: a literal beats a `:name`,
which beats a `*name`, and a pattern that has ended beats a `*name` that would match nothing. So
`/users/me` answers `/users/me` and `/users/:id` answers `/users/7`, in either order and from either
router. A `HEAD` request with no `HEAD` route is answered by the matching `GET` route; a path matched
for other methods only is answered `405` with an `Allow` header, and one matched by none `404`.

### Middleware

A middleware is a `Handler -> Handler`: it is given the handler it covers and answers the one that
runs in its place, calling that handler or answering without it. There is no `next()`. `use` covers
every route in the router's subtree, its own and those mounted under it, whether they are declared
before or after the `use`, and nothing outside it. Middleware run in the order written, the first
outermost, a parent's outside its child's:

```avin
val traced: Middleware = h -> r -> h(r).withHeader("X-Traced", "yes")

forbidden() -> Response = Response.text(403, "admins only")

val requireAdmin: Middleware = h -> r -> if r.header("X-Admin") == Some("yes") then h(r) else forbidden()

val admin = router().use(requireAdmin).get("/stats", stats)

val app = router().use(traced).mount("/admin", admin).get("/", home)
```

Here `/admin/stats` runs `traced`, then `requireAdmin`, then `stats`; `/` runs `traced` and `home`.

### Compiling

`compile()` walks the tree once into a `RouteTable`, a segment trie that answers each request
without scanning the routes, and answers `Err` with every problem found rather than the first:
two routes of one method matching exactly the same paths (`/users/:id` and `/users/:name`), a route
declared twice, an empty parameter name, a `*name` segment before the last, a name bound twice in
one pattern (its mount prefixes counted), a pattern not beginning with `/`, a method that is not a
token, and a malformed mount prefix. Each problem is a `RouteError` naming the full patterns of the
routes it concerns. The table's `handle` is the `Handler` the engine's `serve` takes; its
`dispatch` says how it would answer a request without running a handler, and `endpoints` lists every
route with its full pattern and middleware.
