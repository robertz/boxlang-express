# BoxExpress

[![Tests](https://github.com/robertz/boxlang-express/actions/workflows/test.yml/badge.svg)](https://github.com/robertz/boxlang-express/actions/workflows/test.yml)

An Express.js-style web framework for BoxLang. Runs as a standalone HTTP server
(backed by [Undertow](https://undertow.io/), with a virtual thread per
request) — no servlet container required.

BoxExpress is a BoxLang module (`ModuleConfig.bx` at the project root, `type:
"boxlang-modules"` in `box.json`). Installed into a project's
`boxlang_modules/boxexpress/` (or the runtime-wide `~/.boxlang/modules/`),
BoxLang registers a `bxModules.boxexpress` mapping automatically, and a global
`boxExpress()` factory function — the closest match to Node's
`const app = require('express')()`:

```js
app = boxExpress()

app.get( "/", ( req, res ) => {
	res.send( "Hello World" )
} )

app.listen( 3000, ( port ) => {
	println( "listening on #port#" )
} )
```

`boxExpress()` is a custom BIF (`bifs/boxExpress.bx`), auto-registered by the
module system the moment BoxExpress loads — no `new` or namespace needed. It's
just a thin wrapper: `new bxModules.boxexpress.models.BoxExpress()` still
works identically if you'd rather be explicit about where it comes from. Every
other model gets the same treatment, each its own thin BIF wrapper: the
built-in middleware factories — `boxExpressJSON()`, `boxExpressUrlencoded()`,
`boxExpressText()`, `boxExpressRaw()`,
`boxExpressStatic()`, `boxExpressUpload()`, `boxExpressSession()`,
`boxExpressHelmet()`, `boxExpressCors()`, `boxExpressRateLimit()`,
`boxExpressCsrf()`, `boxExpressValidate()`, `boxExpressStomp()` (see
[Middleware](docs/middleware.md)) — and
`boxExpressRouter()`, wrapping `new
bxModules.boxexpress.models.Router()` and mirroring Express's own
`express.Router()`.

## Documentation

The API reference lives in [docs/](docs/), one page per feature — see
[API reference](#api-reference) below. For guides — getting started, configuration, routing, middleware, request/response,
views, sessions, static files & uploads, error handling, and process
lifecycle, each with runnable examples — see
[kisdigital.com/projects/boxlang-express/docs/getting-started](https://kisdigital.com/projects/boxlang-express/docs/getting-started).

For design decisions and the reasoning behind them, see
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). To contribute, see
[CONTRIBUTING.md](CONTRIBUTING.md).

## Install

Published on [ForgeBox](https://www.forgebox.io/) as `boxlang-express`:

```bash
box install boxlang-express
```

If you would like to install the module locally, use the `--local` flag
during installation.

```bash
box install boxlang-express --local
```

That drops it into a project's local `boxlang_modules/boxexpress/`. Either
way, the mapping (`bxModules.boxexpress`) is registered by the BoxLang
runtime the moment it discovers the module — but for a local install, that
discovery is relative to the **process's current working directory** (no
upward search), so `boxlang` has to be invoked from the directory
containing `boxlang_modules/`, same as `node_modules` resolution rules of
thumb in npm-land.

**Gotcha:** if a module of the same name exists in *both* places — a
project-local `boxlang_modules/boxexpress/` and a global
`~/.boxlang/modules/boxexpress/` — the global copy wins, even though
BoxLang's own `modulesDirectory` config lists the project-local path first.
If a local change doesn't seem to take effect, check whether a global
install is shadowing it.

To develop against a local checkout instead (e.g. to test unreleased
changes), symlink it in rather than installing from ForgeBox:

```bash
mkdir -p boxlang_modules
ln -s /path/to/boxlang-express boxlang_modules/boxexpress
```


## API reference

Core:

- [App](docs/app.md) — routes, settings, `listen()` / `close()`
- [Router](docs/routing.md) — mountable sub-apps, route params, chainable routes
- [Request](docs/request.md) — query strings and repeated keys, content negotiation (`req.accepts()`, `req.is()`), `req.fresh`
- [Response](docs/response.md) — header helpers, `res.format()`, cookies and signed cookies, ETags and `304`s, range requests
- [Views](docs/views.md) — `res.render()`, layouts and partials, `app.locals` / `res.locals`
- [Error handling](docs/error-handling.md) — default `404`/`500` responses
- [Timeouts and size limits](docs/limits.md) — `requestTimeoutMs`, `maxBodySize`, `req.setTimeout()`

Middleware:

- [Middleware](docs/middleware.md) — handler shape, body parsers (JSON, form, text, raw; webhook signature checks), static files
- [File uploads](docs/uploads.md) — `boxExpressUpload()`
- [Sessions](docs/sessions.md) — `boxExpressSession()`, durable stores
- [Security headers](docs/helmet.md) — `boxExpressHelmet()`
- [CORS](docs/cors.md) — `boxExpressCors()`
- [Rate limiting](docs/rate-limiting.md) — `boxExpressRateLimit()`
- [CSRF protection](docs/csrf.md) — `boxExpressCsrf()`
- [Request validation](docs/validation.md) — `boxExpressValidate()`

Realtime and background work:

- [Server-Sent Events](docs/sse.md) — `res.sse()`
- [WebSockets](docs/websockets.md) — `app.ws()`
- [STOMP](docs/stomp.md) — `boxExpressStomp()`
- [Scheduler](docs/scheduler.md) — `app.schedule()`, intervals and cron schedules
- [Cluster support](docs/cluster.md) — `app.getClusterManager()`

Operations:

- [Testing without a server](docs/testing.md) — `app.inject()`
- [Observability](docs/observability.md) — request IDs, `app.metrics()`, access log
- [Lifecycle events](docs/lifecycle-events.md) — interception points for requests, scheduled jobs, WebSockets and warnings
- [Health checks and graceful shutdown](docs/health-and-shutdown.md)
- [Auto-restart on file change](docs/auto-restart.md)

Project:

- [BoxLang gotchas worth knowing](docs/gotchas.md)
- [Hacking on BoxExpress itself](docs/development.md) — running the example and the tests
- [Changelog](CHANGELOG.md)

## Lifecycle events

BoxExpress announces three BoxLang interception points per request, for
logging, metrics or auditing. Nothing is announced, and nothing is built,
while nobody listens.

| Point | When | Data |
|---|---|---|
| `onExpressRequestStart` | before any middleware or route | `{ req, method, path, startedAt }` |
| `onExpressError` | the first time an error is thrown or passed to `next( err )` | `{ exception, method, path, route, responseSent }` |
| `onExpressRequestEnd` | after the response is sent, once per request | `{ method, path, route, status, durationMs, streamed, timedOut }` |

`route` is the matched pattern (`GET /feeds/:id`), or `<unmatched>`.
Scheduled jobs (`onExpressJobStart` / `JobError` / `JobEnd`), WebSockets
(`onExpressSocketOpen` / `SocketError` / `SocketClose`) and operational
warnings (`onExpressWarning`) are announced the same way.

```js
boxRegisterInterceptor( ( data ) => {
	println( "#data.route# #data.status# #data.durationMs#ms" )
}, "onExpressRequestEnd" )

boxRegisterInterceptor( ( data ) => {
	println( "#data.route# failed: #data.exception.message#" )
}, "onExpressError" )

app = boxExpress()
app.get( "/feeds/:id", ( req, res ) => res.json( { id: req.params.id } ) )
app.listen( 3000 )
```

Listeners run on the request thread, so keep them fast and hand slow work
to a thread of their own. One that throws is logged and never changes the
response. Details: [Lifecycle events](docs/lifecycle-events.md).

## Scope (v1)

Routing, middleware chaining, mountable routers, params/query parsing, opt-in
JSON/urlencoded/multipart body parsing, static file serving, file
upload/download, cookie-based sessions, `.bxm` view rendering, and
default 404/500 handling.
