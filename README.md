# turbine

A production API server for avin. Every connection and every request runs on a lightweight thread,
and long-lived services run as actors, so one process carries very heavy traffic.

turbine is built on the HTTP engine of avin's standard library (`avin.net.http`): it answers
requests through the engine's server, with the engine's `ServerRequest`, `Response` and `Handler`.

## Routers

A `Router` is an immutable value. `router` followed by an indented block declares one, a route,
middleware or mount on each line: `get`, `post`, `put`, `patch`, `delete`, `head`, `options` and
`route(method, …)` declare routes, `use` adds middleware, `mount(prefix, router)` mounts another
router, and `scope(prefix)` followed by a block of its own declares a router mounted at that prefix:

```avin
import avin.net.http
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{get, mount, router, scope}

user(r: ServerRequest) -> Response = Response.text(200, s"user ${r.param("id")}")

me(r: ServerRequest) -> Response = Response.text(200, "the signed-in user")

posts(r: ServerRequest) -> Response = Response.text(200, s"posts of ${r.param("id")}")

val users = router
  get("/me", me)
  get("/:id", user)

val app = router
  get("/health", _ -> Response.text(200, "ok"))
  mount("/users", users)
  scope("/users/:id")
    get("/posts", posts)

main()
  val table = app.compile().ok.get
  val server = http.serve("127.0.0.1", 8080, table.handle).ok.get
  server.join()
```

A block runs once, when `router` is called, and answers the router it declared; the verbs exist only
inside one, so a `get` written anywhere else does not compile. A block is ordinary code, so routes
may come from a loop or a condition, and `return` leaves the block, keeping what it declared so far.
A block of no declarations is `router(())`.

### The builder form

The same routers can be built by calling methods on them. `router()` makes an empty router, and each
of the same verbs, as a method, answers a new router, leaving the one it was called on as it was:

```avin
val users = router().get("/me", me).get("/:id", user)

val app = router()
  .get("/health", _ -> Response.text(200, "ok"))
  .mount("/users", users)
  .mount("/users/:id", router().get("/posts", posts))
```

Both forms make the same `Router`, so they mix: a router declared by a block can be mounted in a
builder chain, a built one mounted in a block, and the builder's methods derive new routers from a
block's.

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
before or after the `use`, and nothing outside it; in a block, the block's subtree, so a `use` in a
`scope` covers only that scope. Middleware run in the order written, the first outermost, a parent's
outside its child's:

```avin
val traced: Middleware = h -> r -> h(r).withHeader("X-Traced", "yes")

forbidden() -> Response = Response.text(403, "admins only")

val requireAdmin: Middleware = h -> r -> if r.header("X-Admin") == Some("yes") then h(r) else forbidden()

val app = router
  use(traced)
  scope("/admin")
    use(requireAdmin)
    get("/stats", stats)
  get("/", home)
```

As a builder, the same router is
`router().use(traced).mount("/admin", router().use(requireAdmin).get("/stats", stats)).get("/", home)`.

Here `/admin/stats` runs `traced`, then `requireAdmin`, then `stats`; `/` runs `traced` and `home`.

Middleware covers every request under its router's prefix, not only those a route answers: the
table's `404` or `405` runs through the same chain, standing where a handler would, so the root's
middleware sees every request. A `405` runs the middleware shared by every route matching the path;
a `404` that of the router mounted at the most specific prefix the path reaches, and where several
routers are mounted there, only what they share. Here `/nothing` answers `404` carrying
`X-Traced`, and `/admin/nothing` runs `requireAdmin` too, answering `403` unless the request carries
`X-Admin`, and `404` when it does.

### Behind a reverse proxy

A proxy in front of the server reports the client's address, scheme and host in `Forwarded` or
`X-Forwarded-For`, `X-Forwarded-Proto` and `X-Forwarded-Host`, but any client can send those headers
too. `trustedProxies` takes the CIDR blocks the proxies' connections come from and believes the
headers only from a peer in one of them:

```avin
val app = router
  use(trustedProxies(["10.0.0.0/8", "fd00::/8"]))
  get("/whoami", r -> Response.text(200, s"${r.remote.getOrElse("-")} ${r.scheme.getOrElse("http")} ${r.host.getOrElse("-")}"))
```

As a builder, `router().use(trustedProxies(["10.0.0.0/8", "fd00::/8"])).get("/whoami", whoami)`.

From a trusted proxy, every middleware and handler inside it reads the client from the request's
`remote`, `scheme` and `host`, as it would with no proxy in front, and the proxy itself from
`forwarding`. The client is found by walking the addresses from the nearest hop past every trusted
one, so addresses a client wrote at the front of the list are never believed; a malformed list
leaves the peer as the client. From any other peer the forwarding headers are removed. Attach it at
the root, so it covers the table's `404` and `405` too, and before anything that sets a body
decoding.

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
