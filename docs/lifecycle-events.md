# Lifecycle events

BoxExpress announces BoxLang interception points as it works: three for
each request, and others for [scheduled jobs](#scheduled-jobs),
[WebSockets](#websockets) and [warnings](#warnings). Anything can listen
to them — a logger, a metrics exporter, an
audit trail — with `boxRegisterInterceptor()` or a module's interceptor.
BoxLang's own request points (`onRequestStart`, `onRequestEnd`, `onError`)
are announced by the `Application.bx` lifecycle, which a BoxExpress
request never enters, so they do not fire here; these do.

| Point | When | Data |
|---|---|---|
| `onExpressRequestStart` | once the request is read, before any middleware or route | `{ req, method, path, startedAt }` |
| `onExpressError` | the first time an error is thrown or passed to `next( err )` | `{ exception, method, path, route, responseSent }` |
| `onExpressRequestEnd` | after the response is sent, whatever the outcome | `{ method, path, route, status, durationMs, streamed, timedOut }` |

```js
// A slow-request and error log, in the app's own start script.
boxRegisterInterceptor( ( data ) => {
	if ( data.durationMs > 500 ) {
		println( "SLOW #data.route# #data.status# #data.durationMs#ms" )
	}
}, "onExpressRequestEnd" )

boxRegisterInterceptor( ( data ) => {
	println( "ERROR #data.route#: #data.exception.message#" )
}, "onExpressError" )

app = boxExpress()
```

## The data

- `method` — the request method, as `req.method`.
- `path` — the full request path without the query string (`/feeds/42`),
  the same value the access log prints. It does not change inside a
  mounted router the way `req.path` does. It is what the client sent,
  decoded, so it can hold a newline or a terminal escape: strip control
  characters before printing it, or print `route` instead.
- `route` — the method and the **pattern** of the route that matched:
  `GET /feeds/:id`, not `GET /feeds/42`. A route in a mounted router has
  the mount path in front (`GET /api/v:version/items/:itemId`). When no
  route matched it is `<unmatched>`: a `404`, a request answered by
  middleware (a static file, a rate-limit `429`, a `413`), or an error
  thrown before a route was reached. A route that calls `next()` has
  passed the request on and no longer counts, so a `404` behind
  `app.all( "/api/*", requireAuth )` is still `<unmatched>`. Group metrics
  by `route`, never by
  `path` — a path has an id in it, so every record would get its own
  series.
- `req` — the [Request](request.md) itself, on `onExpressRequestStart`
  only. Middleware hasn't run yet, so there is no `req.session`,
  `req.body` or `req.params`.
- `startedAt` — the wall-clock time the request arrived, a date.
- `status` — the status code that was sent.
- `durationMs` — time from the request arriving to the response being
  sent, in milliseconds to two decimal places, from a monotonic clock
  (`System.nanoTime()`). It is the same figure the access log and
  `app.metrics()` record. For an SSE stream or a download it covers the
  whole stream.
- `streamed` — `true` when the response was a [server-sent event
  stream](sse.md). Its `durationMs` is how long the client stayed
  connected, not how long the app took, so leave these out of latency
  percentiles: one open stream would otherwise set a whole server's p95.
- `timedOut` — `true` when the [request timeout](limits.md) answered
  with its `503`, which tells it apart from a `503` the app sent.
- `exception` — what was thrown, or whatever was passed to `next( err )`.
- `responseSent` — `true` when the error came after the response had
  gone out, so the client never saw it. A client that disconnects in the
  middle of a download or an SSE stream arrives this way; an error
  monitor will usually want to count these separately, or not at all.

The matched pattern is also on the request as `req.routePattern`
(`/feeds/:id`, without the method), from the moment a route matches. It
is not set while app-level middleware runs, since no route has matched
yet, and it is emptied again if the route calls `next()`; middleware that
wants it can read it after `next()` returns or in `res.onBeforeSend()`.

## What fires when

- **Start and end pair up.** Every request that reaches the app fires
  `onExpressRequestStart` once and `onExpressRequestEnd` once, including a
  `404`, a request refused for its size, one that timed out (`status`
  `503`) and one whose handler threw.
- **`onExpressError` fires at most once per request**, when the error
  first appears, whether or not an error-handling middleware then turns it
  into a tidy response. It comes before `onExpressRequestEnd`, except for
  an error raised [after the response was sent](error-handling.md#errors-after-the-response-is-sent)
  from another thread; either way such an error has `responseSent: true`.
  A request timeout is not an error here; look for
  `timedOut: true` on the end event.
- **`app.inject()`** fires all three, the same as a real request.
- **WebSockets:** an `app.ws()` upgrade request fires no start or end
  event, and neither do the messages on an open socket; a socket has
  [events of its own](#websockets). An error in a route's `use`
  middleware does fire `onExpressError`, with the route `<unmatched>`.
- **Not covered:** a request so malformed that the `Request` object could
  not be built (it gets a bare `500`).

## Scheduled jobs

A run of an [`app.schedule()`](scheduler.md) job announces its own
events, on the thread that runs the job. BoxLang's scheduler points
(`schedulerBeforeAnyTask` and the rest) belong to BoxLang's own
schedulers and do not fire for these jobs.

| Point | When | Data |
|---|---|---|
| `onExpressJobStart` | before the job's callback runs | `{ name }` |
| `onExpressJobError` | the callback threw | `{ name, exception }` |
| `onExpressJobEnd` | after the run, whatever the outcome | `{ name, durationMs, failed }` |

`name` is the job's `name` option, or its generated id when it has none,
so name the jobs you want to tell apart. A tick that is skipped (the
previous run is still going, or another node of the cluster is the
manager) is not a run and announces nothing.

```js
boxRegisterInterceptor( ( data ) => {
	println( "job #data.name# #data.failed ? 'failed' : 'ran'# in #data.durationMs#ms" )
}, "onExpressJobEnd" )
```

## WebSockets

| Point | When | Data |
|---|---|---|
| `onExpressSocketOpen` | the handshake is done, before the `app.ws()` handler runs | `{ path }` |
| `onExpressSocketError` | the handler, or an `onMessage()` / `onBinary()` callback, threw | `{ path, exception }` |
| `onExpressSocketClose` | the socket closed, from either side | `{ path, code, durationMs }` |

`path` is the path the route was registered with, without the query
string. `code` is the close code, and `durationMs` how long the socket
was open. A socket announces its close once. Messages are not
announced: a busy socket carries thousands, and a listener that needs
them can count in its own `onMessage()`.

```js
openSockets = createObject( "java", "java.util.concurrent.atomic.AtomicInteger" ).init( 0 )
boxRegisterInterceptor( ( data ) => openSockets.incrementAndGet(), "onExpressSocketOpen" )
boxRegisterInterceptor( ( data ) => openSockets.decrementAndGet(), "onExpressSocketClose" )
```

## Warnings

Some things BoxExpress survives but an operator should hear about: a
session store that is full, a rate limiter out of keys, a job that
stalled, a cache that stopped answering, a cluster peer that can't be
reached. Each is printed as before, and announced as `onExpressWarning`
with `{ source, message }`.

| `source` | From |
|---|---|
| `scheduler` | a job that stalled, could not be submitted, or skipped a tick because the cluster could not be asked |
| `session` | the session store is full, or a save failed |
| `rate-limit` | the limiter is tracking its maximum number of keys |
| `cache` | a cache-backed store's cache is missing or failing |
| `cluster` | peer discovery, relaying or manager election |
| `stomp` | a STOMP hook, listener or frame handler threw |
| `health` | a readiness check threw |
| `metrics` | a metrics source failed |

`message` is the printed line without its `[Tag]` prefix. It is written
for people and its wording can change between versions: count warnings
by `source`, and show `message` rather than matching on it. A job or a
socket callback that throws is not a warning; it has an error event
above.

## Rules for listeners

- **Be fast.** Listeners run on the thread that did the work (the
  request's, the job's, the socket's) — so they can read thread-local
  context — and `onExpressRequestStart` runs before the response. Do the minimum (push to a queue, bump a counter) and do
  anything slow, such as an HTTP call, on a thread of the listener's own.
- **A listener that throws cannot break a response.** The exception is
  caught and printed (`[BoxExpress] onExpressRequestEnd listener failed:
  message`), and the request, job or socket carries on. It does stop the *other*
  listeners on that point for that request, so catch inside the listener
  if others must still run.
- **Don't change the request.** The events are for observing. Use
  middleware to change what a request does.
- **Register anywhere, any time.** The interceptor pool belongs to the
  BoxLang runtime, not to an app: a listener hears every BoxExpress app in
  the process, and can be registered before or after `listen()`.
- **No listeners, no cost.** A point nobody listens to is skipped before
  its data is built, so there is nothing to switch off.
