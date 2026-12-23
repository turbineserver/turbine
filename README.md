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
  val server = table.serve("127.0.0.1", 8080).ok.get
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

### Typed handlers

Beside a raw `Handler`, every verb takes a function of up to three parameters whose types say what
each is read from. A path parameter's type (`long`, `int`, `string`, `bool`, `real`, `Uuid`, or a
type of the program's own that `derives PathParam`, below) reads the next parameter of the route's
pattern, **by position**; the result is answered as its type's
`Reply` says:

```avin
import avin.net.http.Response
import dev.turbineserver.turbine.{get, post, router}

val notes = router
  get("/health", () -> "ok")
  get("/users/:id", (id: long) -> s"user $id")
  get("/users/:id/posts/:post", (id: long, post: int) -> s"post $post of user $id")
  post("/raw", r -> Response.text(201, r.text))
```

The parameter types are always written: a lambda whose types are written chooses the typed form, and
a lambda without them or a `Handler` value chooses the raw one, so both sit side by side on one
router. The builder form takes the same handlers: `router().get("/users/:id", (id: long) -> …)`.

Other inputs take no position:

- `ServerRequest` is the whole request, as a raw handler has it. A lambda taking the request alone
  answers a `Response` as a raw handler, or any other `Reply` through the typed form:
  `get("/x", (r: ServerRequest) -> "x")`.
- `PathRest` reads a last `*name` parameter: `get("/files/*rest", (rest: PathRest) -> rest.text)`.
- A type that `derives Query` reads its fields from the query string by name, a field the query does
  not give taking its default: `data Page(page: int = 1, size: int = 20) derives Query`. An `Option`
  field without a default is `None` where the query leaves it out. Each field's type is a
  `ParamType`: a type `FromParam` reads that says what its text may be. Every type `FromParam` reads
  is one, and so is an `Option` of one; a type of the program's own implements both (see **Parameter
  types that describe themselves** below).
- A type that `derives Headers` reads its fields from the request's headers the same way (see
  **Headers** below).
- A body input reads the body. Core has no body codec of its own: an add-on supplies one by
  implementing `Input` with the source `FromBody`, decoding `r.body` or answering the `StatusError`
  a client gets where it cannot (`400`, `415`), which the router's error format renders.

**Route data.** Instead of positions, one data type can gather what a route reads, a field marked
`@Bound` reading the route parameter of its own name, and every other field read as its type says:

```avin
data Rename(@Bound org: string, @Bound id: long, page: Page) derives RouteData

val renames = router
  put("/orgs/:org/users/:id", (r: Rename) -> s"${r.org} ${r.id} page ${r.page.page}")
```

**Headers.** A type that `derives Headers` reads one request header per field, each read as its
type reads a query parameter. A field reads the header its name spells with a hyphen before each
word, `requestId` reading `Request-Id`, or the one its `@HeaderName` names where its name cannot
spell it:

```avin
data Caller(
    apiKey: string,
    @HeaderName("X-B3-TraceId") trace: Option[string],
    maxForwards: int = 10,
) derives Headers

val callers = router
  get("/me", (c: Caller) -> s"${c.apiKey} ${c.trace.getOrElse("-")} ${c.maxForwards}")
```

A request with `API-Key: k1` and `x-b3-traceid: t9` answers `k1 t9 10`. Names are compared without
regard to case, as RFC 9110 has them, and are said in lower case: a request without `api-key` is a
`400` saying ``the header `api-key` is missing``, and `Max-Forwards: many` one saying ``the header
`max-forwards` is `many`, which is not an int``. A header given more than once is read as its values
joined by `, `, in the order they came, as RFC 9110 combines them, so `Max-Forwards` given twice does
not read as an int. A `Headers` type nests in route data as a `Query` type does.

The headers that frame the message or manage the connection, `Content-Length`, `Transfer-Encoding`,
`Trailer`, `Connection`, `Keep-Alive`, `Proxy-Connection`, `TE` and `Upgrade`, are the server's: a
field reading one is a `HeaderOfTheServer` problem of `compile`, and a `@HeaderName` that is not a
header name a `NotAHeaderName` one. Every other header may be read, `Host`, `Content-Type`,
`Accept` and `Authorization` among them, and is described as read (see
[Describing routes](#describing-routes)).

**Replies.** A `Response` answers as it is, a `string` is `200` with it as plain text, `unit` is
`204`, an `Option` is its value's reply or `404`, a `StatusError` is that error, and a
`Result[T, E]` whose sides are both replies answers with whichever it holds, so a handler answering
`Result[User, StatusError]` ends early with an error (see [Errors](#errors)).

**Errors.** A handler that does not fit its pattern is a `RouteError` from `compile`, before the
router serves: more path inputs than the full pattern binds, a parameter no input reads, a
single-segment type at a `*name` parameter or `PathRest` at a `:name` one, a route data field naming
a parameter the route does not bind, a path field without `@Bound` or a `@Bound` field not read from
the path, a header field reading a header of the server's or a name that is no header's. A
value that does not read as its type is answered `400` naming it at request time, never a trap:
``the route parameter `id` is `abc`, which is not a long``.

**Mount prefixes.** Positions are counted in the full pattern a route is reached through, its mount
and scope prefixes included. A handler taking no more path inputs than its own pattern binds reads
its own parameters, first to last, wherever its router is mounted. One taking more reads the rest
from its prefixes: its path inputs line up with the last parameters of the full pattern, so a nested
resource takes its parent's parameter as its first input. A prefix's parameter is also reached by
name, through a route data field:

```avin
val members = router
  get("/:id", (id: long) -> s"member $id")
  get("/:id/role", (org: string, id: long) -> s"member $id of $org")
  get("/:id/org", (m: Membership) -> s"${m.id} of ${m.org}")

data Membership(@Bound org: string, @Bound id: long) derives RouteData

val orgs = router
  mount("/orgs/:org/members", members)
  mount("/teams/:org/members", members)
```

Here `/orgs/acme/members/7` answers `member 7`, its handler reading only its own `id`, and
`/orgs/acme/members/7/role` answers `member 7 of acme`, its handler taking one input more than
`/:id/role` binds, which reads the prefix's `org`. A route data field reads a parameter by its name;
a positional input reads whichever parameter stands at its place, whatever it is named. Each place a
router is mounted is checked on its own when the root router is compiled: under `/people`, a prefix
binding nothing, both `/people/:id/role`, whose handler takes two inputs from a full pattern binding
one, and `/people/:id/org`, which reads `org` by name, are `RouteError`s. `Router.endpoints()`
describes a prefix's parameter with the type the input reading it reads it as.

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

### Errors

Every error response turbine makes is a `StatusError(status, detail, headers)` rendered by one
function, the router's `ErrorFormat`: the table's `404` and `405`, a typed handler's input that does
not read as its type (`400`, or an add-on's `415`), a `None` reply, an error a handler or a middleware
answers, the `500` of either trapping, and the answers the server makes itself. A handler signals
an error as a value, never by trapping; a middleware or a raw handler answers one through
`errorResponse(request, error)`, which renders it in the format in scope for the request:

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{ErrorFormat, errorFormat, errorResponse, get, Middleware, mount, router, StatusError, use}

// The name of user `id`, or a `404` saying which user there is none of.
userName(id: long) -> Result[string, StatusError] =
  if id == 1 then Ok("ada") else Err(StatusError(404, s"there is no user $id"))

// Errors as one line, `error 404: there is no user 7`.
val oneLine: ErrorFormat = (e, _) -> Response.text(e.status, s"error ${e.status}: ${e.detail}")

// A `401` with a challenge, in whatever format the request's router renders errors in.
val requireKey: Middleware = h -> r ->
  if r.header("X-Key").isDefined then h(r)
  else errorResponse(r, StatusError(401, "an API key is required").withHeader("WWW-Authenticate", "Key"))

val api = router
  errorFormat(oneLine)
  use(requireKey)
  get("/users/:id", (id: long) -> userName(id))

val site = router
  get("/", () -> "home")
  mount("/api", api)
```

As a builder, `router().errorFormat(oneLine).use(requireKey).get("/users/:id", (id: long) -> userName(id))`.

Here, given an `X-Key`, `/api/users/7` answers `404` with `error 404: there is no user 7`,
`/api/users/x` `400` with ``error 400: the route parameter `id` is `x`, which is not a long``, and
`/api/nothing` `404` with `error 404: `; without one, anything under `/api` answers `401` with
`error 401: an API key is required` and `WWW-Authenticate: Key`; and `/nothing` answers a plain `404`. A `StatusError`'s detail is a sentence for the client, and its headers are sent
whatever the format answers, in place of any of the same name the format gave, so a custom format
never loses a `405`'s `Allow`; the status and reason phrase are always the error's. `?` passes a
parameter's `ParamError` on as a `400` from a handler answering `Result[T, StatusError]`, and a
form's `FormError` as the status the engine gives it.

`errorFormat` is scoped as `use` is: it renders the errors of its router's subtree, every router
mounted under it that sets none of its own taking it, and the root's renders where no router sets one,
`plainErrors` (the detail as plain text, or the reason phrase where there is none) when the root
sets none either. Every middleware covering a route renders in the route's format, the root's
`requireKey` included, so a request is answered in one format however far out the error is made. A
`404` or `405` takes the format as it takes the middleware: that of the router at the most specific
prefix the path reaches, or of every route matching the path, and where several routers stand there,
only one they share.

A trap is answered `500` in the route's format, whether the handler traps or a middleware covering it,
before or after calling it, and the trap's message is never sent: it is the server's to log. The `500`
is rendered before any failure observer runs, so a middleware's `onFailed` observer sees it as the
response so far. A streamed body whose read fails in the handler or a middleware is answered in the
route's format too: `413` over the reader's limit, `408` too slow, `400` malformed. Every answer the
server makes before a route or its middleware has the request, such as the `413` of a buffered body past
`maxBodyBytes`, `table.serve` renders in the root's format; the table's `errorPage` is that rendering,
for serving `handle` with the engine's `serve` directly. The server's reason for such an answer, a phrase
for the client like `the body is over the limit of 8 bytes`, is the error's `detail`, so the plain format
sends it as the body; it may hold text the client sent, so a format writing HTML or JSON escapes the
detail as it escapes any text. The `500` of a trap has no detail.

A format is a function from the error and the request to the response's headers and body, so a format
such as RFC 9457's `application/problem+json` is an add-on's value of `ErrorFormat`, not core's. The
request is `None` for an answer the server makes before a route has it. For a trap's `500` and a failed
streamed body it is the request as the server read it: the method, target, path, query, headers and
`remote` are there, and the body, the route and its parameters, and whatever a middleware changed or
added with `withValue` are not.

What a format needs beyond the status and the detail, such as a problem's type URI or the fields that
did not validate, an error carries as typed values: `error.withValue(v)` answers the error carrying
`v`, and `error.value[T]()` reads the one of type `T`, `None` where there is none, as
`ServerRequest`'s methods of those names do. The type is the key, compared exactly, so a second value
of one type replaces the first:

```avin
import avin.net.http.Response
import dev.turbineserver.turbine.{ErrorFormat, errorFormat, get, router, StatusError}

// The fields of a request that did not validate.
data Invalid(fields: Vector[string])

// Errors as their detail, then the invalid fields where the error carries them.
val withFields: ErrorFormat = (e, _) -> e.value[Invalid]() match
  Some(invalid) -> Response.text(e.status, s"${e.detail}: ${invalid.fields.mkString(", ")}")
  None -> Response.text(e.status, e.detail)

val signup = router
  errorFormat(withFields)
  get("/signup", () -> StatusError(422, "some fields are not valid").withValue(Invalid(["name", "age"])))
```

`/signup` answers `422` with `some fields are not valid: name, age`. Values are for the format alone:
they are never sent by turbine, `plainErrors` ignores them, the error's message does not show them, and
the errors turbine makes itself carry none.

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

### Several sites on one port

`host(pattern, router)` places a router to answer only requests for a host its pattern matches, so
one server answers several sites or APIs. A pattern is a name, `api.example.com`, or a name whose
first label is `*`, matching exactly one label more: `*.example.com` matches `www.example.com` but
neither `example.com` nor `a.b.example.com`. A request goes to the routes of the exact name its
host matches, else of the `*` pattern, else to the routes outside any `host`; among those alone it
is routed by path, and answered `404` or `405` past them, so one site's routes never answer
another's requests:

```avin
val app = router
  get("/", _ -> Response.text(200, "the main site"))
  host("api.example.com")
    use(traced)
    get("/users/:id", user)
  host("*.example.com")
    get("/", r -> Response.text(200, s"the site of ${r.host.getOrElse("-")}"))
```

As a builder, `router().get("/", home).host("api.example.com", api).host("*.example.com", sites)`.

The host is compared as `ServerRequest.host` gives it, ignoring case, its port and a trailing `.`;
a request without one goes to the routes outside any `host`. A `host`'s router nests mounts and
middleware as a mounted router does, inside the middleware of the router it is placed in, and its
error format renders its `404`s. `endpoints` names each route's host pattern. `compile` refuses a
malformed pattern, two `host`s of one pattern and a `host` inside another's router. The route is
chosen before any middleware runs, so a host forwarded by a proxy that `trustedProxies`, attached
with `use`, believes does not choose it: the proxy's `Host` header does.

### Streamed request bodies

A route's request body is read whole before its handler is called, within the server's
`maxBodyBytes` (1 MiB unless given). A route declared with `streaming(method, pattern, handler)`
streams it instead: the server calls the handler as soon as the request's head is read, the body
still on the connection, and the handler reads it through `bodyReader`, a piece at a time, within
the limit it gives there. A typed handler streams its route by taking a `BodyStream`, whose `reader`
is that reader:

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{BodyStream, get, post, router, streaming}

// An upload of up to 1 GiB, read 64 KiB at a time and never held whole.
received(r: ServerRequest) -> Response
  val body = r.bodyReader(1073741824)
  var total = 0
  loop
    val piece = body.read(65536) match
      Ok(bytes) -> bytes
      Err(e) -> return Response.text(400, s"$e\n")
    if piece.isEmpty then return Response.text(200, s"${r.param("name")}: $total bytes")
    total += piece.length

val uploads = router
  streaming("PUT", "/files/:name", received)
  post("/sizes", (s: BodyStream) -> s"${s.reader().readAll().ok.get.length} bytes")
  get("/files", _ -> Response.text(200, "the files"))
```

As a builder, `router().streaming("PUT", "/files/:name", received)`.

The compiled table decides which requests stream, choosing the route from the request's head exactly
as it dispatches: mounts, prefixes, specificity and the `GET` route a `HEAD` request takes all decide
it, and a request the table answers `404` or `405` is read whole. `table.serve(host, port, …)` serves
the table with the engine's `serve`, each setting as `serve` takes it, giving it the table's
`streamsBody`; serving `table.handle` with the engine's `serve` directly reads every body whole
unless it is given `streamsBody = table.streamsBody` too.

A streamed route's `body` is empty, so a middleware that reads `r.body` reads nothing on one. A
typed handler that reads the body both whole (an add-on's body input) and as it arrives, or as it
arrives in two inputs, is a `RouteError` of `compile`, a route data field among its inputs counted.

### Testing

`TestClient` in `dev.turbineserver.turbine.testing` asks a compiled table for responses in one call,
with no `ServerRequest` built by hand. `TestClient(table)` answers in-process through the table's
`handle`; `TestClient.served(table)` serves the table on an ephemeral port of `127.0.0.1` and sends
each request over a connection, and `close` stops it:

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{ErrorFormat, errorFormat, get, post, router, StatusError}
import dev.turbineserver.turbine.testing.TestClient

// Errors as one line, `error 404: no note 2`.
val oneLine: ErrorFormat = (e, _) -> Response.text(e.status, s"error ${e.status}: ${e.detail}")

// A handler with a bug.
crash() -> string = fail("the cache is gone")

val notes = router
  errorFormat(oneLine)
  get(
    "/notes/:id",
    (id: long) -> if id == 1 then Ok("milk") else Err[string, StatusError](StatusError(404, s"no note $id"))
  )
  post("/notes", (r: ServerRequest) -> Response.json(201, r.text))
  get("/crash", () -> crash())

@test("notes answer, refuse and trap in the format they set")
notesAnswer()
  val client = TestClient(notes.compile().ok.get)
  assertEq(client.get("/notes/1").text, "milk")
  assertEq(client.get("/notes/2").text, "error 404: no note 2")
  assertEq(client.request("POST", "/notes").json("{\"text\":\"eggs\"}").send().status, 201)
  assertEq(client.request("GET", "/notes/1").header("Accept", "text/plain").query("v", "2").send().status, 200)
  val served = TestClient.served(notes.compile().ok.get)
  defer served.close()
  assertEq(served.get("/crash").text, "error 500: ")
```

Each verb has its call (`get`, `head`, `delete`, `options`, and `post`, `put` and `patch` with a body
and its type); `request(method, target)` builds any request, adding `header`, `query` (encoded),
`body` (text or bytes, with its type), `json`, `form` and `remote`, the client's address, then
`send`s it. Every call answers the engine's `Response`. Neither client follows a redirect or
decompresses a body, and both keep the cookies responses set and send them with the requests after,
unless made with `cookies = false`.

An in-process request comes from `127.0.0.1`, or the address `remote` names, with a `Host` and a
`Content-Length` where it gives none, as a served one does, and a `HEAD` is answered without its body.
What only a server can do, the in-process client refuses, trapping with a message naming
`TestClient.served`: a route streaming its request body, a streamed response, and the `500` a
trapping handler is answered with, which only a server renders (in-process, the handler's trap traps
the test). The served client answers exactly as a deployed server does, the
answers the server makes itself (`413` past `maxBodyBytes`, which `served` takes) included; its
requests all come from `127.0.0.1`. Decoding a JSON response into a type is the `json-body` add-on's.

### Compiling

`compile()` walks the tree once into a `RouteTable`, a segment trie that answers each request
without scanning the routes, and answers `Err` with every problem found rather than the first:
two routes of one method matching exactly the same paths (`/users/:id` and `/users/:name`), a route
declared twice, an empty parameter name, a `*name` segment before the last, a name bound twice in
one pattern (its mount prefixes counted), a pattern not beginning with `/`, a method that is not a
token, and a malformed mount prefix. Each problem is a `RouteError` naming the full patterns of the
routes it concerns. The table's `serve` and `serveUnix` serve it; its `handle` is the `Handler`
the engine's `serve` takes and its `streamsBody` that `serve`'s `streamsBody`; its `dispatch` says how
it would answer a request without running a handler, and `endpoints` lists every route, in the order the
code declares routes and mounts, with its full
pattern, its middleware and whether it streams its body.

### Describing routes

A router can say what its routes are, for a program that writes their documentation or makes a client
of them. Every verb, in both forms, takes a text for the route as `about`: a summary alone, or an
`About` with a longer `description`, `tags` and a `name` too. Turbine gives the text back as written.

Each parameter can be described as well. A field of a `Query`, `Headers` or `RouteData` type says what its
parameter is with `@Describe`, for every route that reads the type; a route's `About` describes any of
its parameters by name in `parameters`, which a handler reading plain values such as `id: long` needs.
A name there that is not a parameter of the route is an error `compile` reports,
`UnknownDescribedParameter`.

```avin
import dev.turbineserver.turbine.{About, Describe, get, Query, router}

data Paging(@Describe("The page to show") page: int = 1, size: int = 20, sort: string) derives Query

val people = router
  get("/people", (p: Paging) -> s"page ${p.page}", about = "Everyone, a page at a time")
  get(
    "/people/:id",
    (id: long) -> s"person $id",
    about = About("One person", tags = ["people"], name = "findPerson", parameters = {"id": "Their number"})
  )
```

`endpoints()`, on a router or its table, lists the routes with their texts and with what the types of
their handlers say:

```avin
import dev.turbineserver.turbine.{Endpoint, Parameter}

described(p: Parameter) -> string
  val optional = if p.required then "" else ", optional"
  val text = if p.description.isEmpty then "" else " - " + p.description
  s"${p.name}: ${p.types.map(t -> t.text()).mkString(" & ")}$optional$text"

line(e: Endpoint) -> string
  val summary = e.about.map(a -> a.summary).getOrElse("")
  s"${e.method} ${e.pattern} (${e.parameters.map(described).mkString("; ")}) $summary"

// GET /people (page: int, optional - The page to show; size: int, optional; sort: string) Everyone, a page at a time
// GET /people/:id (id: long - Their number) One person
people.endpoints().map(line)
```

- `parameters` are the route's parameters, each listed once: those its full pattern binds, its mount
  prefixes included, then those its handler reads from the query and the headers, in the order it
  first reads them. Each has its `name`, its `place` (`InPath`, `InRest` for a `*name` parameter,
  `InQuery`, `InHeader`), the `types` it is read as, whether it is `required`, as a query parameter
  or a header without a default is, its `description`, empty where nothing describes it, and its
  `schemas`, what its text may be. `types` holds one type unless a handler reads the parameter several
  times as different ones, and none where nothing reads it; `schemas` holds the schema of each type
  that gives one, each once.
- A header's `name` is in lower case, the form HTTP/2 and HTTP/3 send, whatever case a
  `@HeaderName` wrote it in, so one header read by two types is one parameter; `About.parameters`
  names a header in any case. Every header a handler reads is listed, `Accept`, `Content-Type` and
  `Authorization` too: a writer of OpenAPI leaves those three out of its parameters, as OpenAPI 3.1
  has it, since its request body, responses and security schemes say them.
- A parameter described more than once takes one text: the route's `About.parameters` text of its
  name where there is one, since it is written for that route alone, and otherwise the first
  `@Describe` text among the fields that read it, in the order the handler reads them.
- `signature` is `None` for a raw `Handler`, which says nothing more. A typed handler's has the `body` it
  reads, whole or `streamed`, and the `answers` its result's type tells of: a `string`'s `200`, a `unit`'s
  `204`, the `404` of an `Option`.

**Body types that describe themselves.** A type implementing `Input` or `Reply` describes its body by
answering a `Content`: the content type, and any values the type has to say of itself. Turbine carries
the values without knowing them, so a body type and the program reading the endpoints need only agree
on a type, here `Columns`:

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{Answer, Content, FromBody, Input, post, Reply, router, Source, StatusError}

data Columns(names: Vector[string])

data Score(player: string, points: int)

val scoreContent = Content("text/csv").withValue(Columns(["player", "points"]))

impl Input for Score
  static source() -> Source = FromBody
  static read(r: ServerRequest, param: string) -> Result[Score, StatusError] = r.text.split(",") match
    [player, points] if points.toIntOption.isDefined -> Ok(Score(player, points.toIntOption.get))
    _ -> Err(StatusError(400, "expected a player and a whole number of points"))
  static contents() -> Vector[Content] = [scoreContent]

impl Reply for Score
  toReply() -> Result[Response, StatusError] = Ok(Response.bytes(200, s"$player,$points".utf8, "text/csv"))
  static answers() -> Vector[Answer] = [Answer(Some(200), Some(scoreContent))]

val scores = router
  post("/scores", (s: Score) -> Score(s.player, s.points + 1))

val signature = scores.endpoints()(0).signature.get
signature.body.get.contents(0).value[Columns]()         // Some(Columns([player, points]))
signature.answers(0).content.get.value[Columns]()       // Some(Columns([player, points]))
```

An input written by hand says the type a path parameter's text is read as with `valueType` and what
that text may be with `valueSchema`, and one that reads parameters by name lists them with
`parameters`; a path input that derives `PathParam`, below, gets the first two from its type.
All five members have defaults, so a type that gives none is served all the same and says nothing of
itself. They are asked only when an endpoint is read, never while a request is served.

**Parameter types that describe themselves.** A parameter is text, and each of its `schemas` is a
`ParamSchema` saying which texts its type reads: a `value`, a `format` naming a well-known form of it,
and a `description` of what any value of the type is. The value is one of five kinds:

- `IntegerValue(minimum, maximum)`: a whole number, within the bounds that are given. `int` is
  `ParamSchema(IntegerValue(), "int32")` and `long` the same with `"int64"`.
- `RealValue(minimum, maximum)`: a number, as `real` reads it (format `double`).
- `BoolValue`: `true` or `false`.
- `ChoiceValue(choices)`: exactly one of a closed set of texts.
- `TextValue(pattern, minLength, maxLength)`: text matching a regular expression, of a length within
  the bounds that are given. `string` is `ParamSchema(TextValue())`, any text, and `Uuid` the same
  with the format `uuid`.

A type of the program's own that a query parameter or a header is read as implements `FromParam`,
which reads it, and `ParamType`, which says what it reads. One read from a `:name` parameter of the
path also derives `PathParam`, and is then a path input as a `long` is: its `parse` reads the text, a
text it does not read answers `400` naming the parameter and the type's `kind`, and its `paramSchema`
describes the parameter, in a route's own pattern, a prefix's, or a `@Bound` field of a `RouteData`:

```avin
import avin.net.http.FromParam
import dev.turbineserver.turbine.{
  ChoiceValue, get, Headers, IntegerValue, ParamSchema, ParamType, PathParam, Query, router
}

// A member's number, from 1.
data MemberId(n: long) derives PathParam

impl FromParam for MemberId
  static parse(text: string) -> Option[MemberId] = text.toLongOption.filter(n -> n >= 1).map(n -> MemberId(n))
  static kind() -> string = "a member's number"

impl ParamType for MemberId
  static paramSchema() -> ParamSchema = ParamSchema(IntegerValue(minimum = Some(1)), "int64", "A member's number")

// The order to list members in.
data MemberOrder
  Newest
  Oldest

impl FromParam for MemberOrder
  static parse(text: string) -> Option[MemberOrder] = text match
    "newest" -> Some(Newest)
    "oldest" -> Some(Oldest)
    _ -> None
  static kind() -> string = "newest or oldest"

impl ParamType for MemberOrder
  static paramSchema() -> ParamSchema = ParamSchema(ChoiceValue(["newest", "oldest"]))

data MemberPage(order: MemberOrder = Newest, after: Option[MemberId], limit: int = 20) derives Query

data Acting(onBehalfOf: Option[MemberId]) derives Headers

val members = router
  get("/members", (p: MemberPage, a: Acting) -> s"members by ${p.order}")
  get("/members/:id", (id: MemberId) -> s"member ${id.n}")

val page = members.endpoints()(0).parameters
page(0).schemas   // [ParamSchema(ChoiceValue(["newest", "oldest"]))]
page(1).schemas   // [ParamSchema(IntegerValue(minimum = Some(1)), "int64", "A member's number")]
page(2).schemas   // [ParamSchema(IntegerValue(), "int32")]
page(3).schemas   // the header on-behalf-of: the same as `after`
members.endpoints()(1).parameters(0).schemas   // the path's id: the same again
// GET /members/0 answers 400: the route parameter `id` is `0`, which is not a member's number
```

An `Option` reads what the type it holds reads, so `after` has `MemberId`'s schema, and that it may
be left out is its `required`. A schema can start from another: `long.paramSchema() with {value =
IntegerValue(minimum = Some(1))}`. A `ParamType` that gives no `paramSchema`, written as the line
`impl ParamType for Note` alone, says it reads any text, `ParamSchema(TextValue())`, which is true of
every type and says nothing more. Turbine checks no schema against what `parse` reads; the two are
the type's to keep in step. A describer renders a schema in its own vocabulary; as a JSON Schema,
`ParamSchema(IntegerValue(minimum = Some(1)), "int64")` is `{"type": "integer", "format": "int64",
"minimum": 1}` and a `ChoiceValue` is an `enum` of strings.

## Lifecycle

A `Lifecycle` runs a server between the services it needs: a database pool, a background worker,
anything opened before the first request and closed after the last. A `Service` has a `name`, a
`start()` and a `stop()`, each answering `Err` with a reason where it fails; `service(name, start,
stop)` makes one from two functions. The services are ordinary values made first, so the routers are
built with them, each handler given what it uses:

```avin
import avin.net.http.Response
import avin.threads.Atomic
import avin.time.seconds
import dev.turbineserver.turbine.{get, lifecycle, Lifecycle, router, Router, service, Service}

// A pool of database connections, opened before the server listens and closed once it has drained.
class Pool(val url: string): Service
  private val open = Atomic(false)

  override name -> string = "db"

  override start() -> Result[unit, string]
    open.store(true)
    Ok(())

  override stop() -> Result[unit, string]
    open.store(false)
    Ok(())

  query(sql: string) -> string = if open.load() then s"the rows of $sql" else fail("the pool is closed")

// The routes, given the pool they read and the lifecycle whose state they answer.
routes(pool: Pool, life: Lifecycle) -> Router = router
  get("/items", () -> pool.query("items"))
  get("/readyz", () -> if life.isReady() then Response.text(200, "ok") else Response.text(503, s"${life.state()}"))

main()
  val pool = Pool("postgres://localhost/shop")
  val mailer = service("mailer", () -> Ok(()), () -> Ok(()))
  val life = lifecycle([pool, mailer], grace = seconds(5), deadline = seconds(30))
  val table = routes(pool, life).compile().ok.get
  life.serve(table, "0.0.0.0", 8080) match
    Ok(ended) -> if not ended.drained then eprintln("requests were still running at the deadline")
    Err(e) -> eprintln(e.message)
```

`serve(table, host, port)` starts `db`, then `mailer`, each only once the one before it has started,
and the server listens once both have. A service that cannot start stops those already started,
newest first, and `serve` answers `Err(StartFailed(…))` without listening; a server that cannot
listen stops them too (`ListenFailed`). `run(listen)` is the same with the server started by a
function, for a table served with other settings or at a Unix socket:
`life.run(() -> table.serveUnix("/run/shop.sock"))`.

`SIGTERM` and `SIGINT` ask the lifecycle to stop, and so does `requestStop()`, from any thread, and a
server stopped by other code. It drains: the state turns `Draining` at once, so a readiness route
answers `503`; the server goes on accepting for the `grace` (none by default), which lets a load
balancer see it; it stops accepting; the requests in flight are given the `deadline` (thirty seconds
by default) to finish; then the services stop in the reverse of their order, `mailer` before `db`,
every one even where one before it fails. `serve` answers an `Ended`: whether the server listened,
whether every request finished within the deadline (`drained`), whether the end was forced, and each
service that did not stop cleanly, as a `StopFailure`. A stop asked for while the services start
starts no more of them and stops those that did.

A second request to stop, the operator pressing Ctrl-C again, forces the end: `onForce` runs, given
the signal that forced it, or `None` where `requestStop` did. Unless the lifecycle is given another,
it is `forcedExit`, which ends the program with the shell's status for a program a signal ended, 128
and the signal's number (`130` for a second `SIGINT`, `143` for a second `SIGTERM`), or `1` without a
signal; `forcedStatus` answers that number. An `onForce` that returns cuts the grace and the deadline
short and the services are stopped. `signals` chooses the signals watched
(`[signal.Terminate, signal.Interrupt]` by default; `[]` watches none, leaving `requestStop` and the
server); while the lifecycle runs, they no longer end the program. The lifecycle looks for a signal
every 20 milliseconds, and the arrivals of one signal between two looks count as one request, so a
second signal must come at least that long after the first to force the end. A signal that cannot be watched is
`Err(SignalRefused(…))` before anything starts. A lifecycle runs once.

`state()` is `Starting`, `Ready`, `Draining` or `Stopped`, and `isReady()` is true exactly while it is
`Ready`; both may be read from any thread, so a readiness route, the `health` add-on's among them,
answers from the lifecycle rather than from a flag of its own. Passing services to the functions that
build routers is all the wiring there is: the compiler checks that each handler has what it uses, and
nothing is looked up when a request comes.

### Restarting without dropping requests

`serve` takes the socket options to listen with, `listen`, the engine's `ServerListen` unless given
others. With `reusePort = true` a new process binds the port the old one still listens on, so a
deploy is: start the new process, then signal the old one. The old lifecycle drains (its in-flight
requests finish within the `deadline`) and the process exits, while the new one has been answering
since it bound.

```avin
val sharing = ListenOptions(reusePort = true, connections = ServerListen.connections)
life.serve(table, "0.0.0.0", 8080, listen = sharing)
```

Every process sharing the port sets `reusePort`; one that does not fails to bind with the engine's
error. While both listen, the system decides which gets each new connection: Linux spreads them
across both, so for a moment the old process still receives some, while macOS gives them to the newest
listener. The old process finishes what it received as part of its drain; a connection already
waiting in its queue when it stops accepting may be refused, which a load balancer's retry covers.

### Resources

A service that makes a value, a database pool or a client, is a `Resource[T]`:
`resource(name, open, close)` opens the value with `open`, answering `Err` with a reason where it
cannot, and closes it with `close` (nothing by default). A resource is a `Service`, given to the
lifecycle in the same list, opened in its order and closed in the reverse with the others. It is made
before the lifecycle, so the routers are built with it, and a handler takes the value by `get()`:

```avin
import avin.threads.Atomic
import dev.turbineserver.turbine.{get, lifecycle, resource, Resource, router, Router, service}

// A pool of connections to `url`, which refuses queries once it is closed.
class ShopPool(val url: string): Sendable
  private val closed = Atomic(false)

  query(sql: string) -> string = if closed.load() then fail("the pool is closed") else s"the rows of $sql"

  close() = closed.store(true)

// What the shop knows at its start, read from the pool once it is open.
data Catalogue(items: string)

routes(db: Resource[ShopPool], catalogue: Resource[Catalogue]) -> Router = router
  get("/items", () -> db.get().query("items"))
  get("/catalogue", () -> catalogue.get().items)

main()
  val db = resource(
    "db",
    () -> Ok(ShopPool("postgres://localhost/shop")),
    pool ->
      pool.close()
      Ok(())
  )
  val catalogue = resource("catalogue", () -> Ok(Catalogue(db.get().query("catalogue"))))
  val life = lifecycle([db, catalogue, service("mailer", () -> Ok(()))])
  val table = routes(db, catalogue).compile().ok.get
  life.serve(table, "0.0.0.0", 8080) match
    Ok(_) -> ()
    Err(e) -> eprintln(e.message)
```

`serve` opens `db`, then `catalogue`, whose `open` reads `db` by `get()`, since a resource listed
earlier is open by then; then it starts `mailer` and listens. A failed `open` is a failed start: the
resources and services before it are closed and stopped, newest first, and the server never listens.
At the end `mailer` stops, then `catalogue` and `db` close, each even where one before it fails; a
failed `close` is a `StopFailure`, and the value is gone either way.

The server listens only once every resource is open and stops accepting before any closes, so in a
handler `get()` always answers the value, read from any thread without a lock. Outside that time
`get()` traps, naming the resource (in a handler, a `500`): code that reads a resource before the
lifecycle has started it is wrong, and the trap says so rather than handing every handler an `Option`
to unwrap. Code that may run outside that time asks `current()`, an `Option[T]`, or `isOpen()`. A
request that is still running when the `deadline` passes may find its resources closed. A resource
opens once per run: listed twice, its second open fails.
