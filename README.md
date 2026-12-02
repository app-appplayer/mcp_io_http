# mcp_io_http

HTTP / REST adapter for [`mcp_io`](https://pub.dev/packages/mcp_io) —
talk to REST APIs, webhook endpoints, and SSE streams through the
4-Primitive surface, with auth, cookies, multipart, retry, and
Server-Sent Events all wired in.

## Capability matrix

| Area | Support |
|---|---|
| Methods | GET / HEAD / OPTIONS / POST / PUT / PATCH / DELETE |
| Auth | None, Basic, Bearer, API Key (header / query), OAuth2 (token + refresh hook), mTLS, `AuthChain` (multiple in order) |
| Content | JSON, form-urlencoded, multipart/form-data (RFC 7578), arbitrary `Content-Type` |
| Compression | gzip (transparent via dart:io HttpClient) |
| Flow | Redirects (`dart:io` default), cookie jar (RFC 6265, injected clock support), custom headers, dial and per-call timeouts |
| Subscribe | Polling (interval); an SSE path with a `text/event-stream` parser (RFC 8895) exists but `TopicOptions` has no mode field to select it |
| Retry | 408 / 429 / 5xx, idempotent methods or requests with an `idempotencyKey`, `Retry-After` honor (seconds or ISO 8601 date), exponential backoff |
| Error mapping | 4xx / 5xx → `IoError` codes (`auth.unauthorized`, `client.bad_request`, `gateway.timeout`, `server.unavailable`, ...) |
| Capabilities | `http.get` / `head` / `options` / `post` / `put` / `patch` / `delete` / `subscribe_sse` |

## Quick start

```dart
import 'package:mcp_bundle/mcp_bundle.dart';
import 'package:mcp_io_http/mcp_io_http.dart';

Future<void> main() async {
  final adapter = HttpIoAdapter(
    deviceId: 'api-1',
    baseUri: Uri.parse('https://api.example.com/v1'),
    transport: DartHttpIoTransport(),
    auth: BearerAuth(token: 'abc...'),
    cookieJar: CookieJar(),
    retryPolicy: const HttpRetryPolicy(maxAttempts: 5),
  );
  await adapter.connect();

  // One-shot read.
  final r = await adapter.read(const ReadSpec(targets: ['/sensors/42']));

  // Write with an idempotency key: it allows a retry of the POST. Put the key
  // in 'headers' as well if the server must receive it.
  await adapter.execute(const Command(
    action: 'http.post',
    target: '/orders',
    args: {
      'body': {'sku': 'a-1'},
      'idempotencyKey': 'order-1001',
      'headers': {'Idempotency-Key': 'order-1001'},
    },
  ));

  // Polling (interval in TopicOptions).
  final polled = adapter.subscribe(const TopicSpec(
    uri: '/sensors/42',
    mode: TopicMode.poll,
    options: TopicOptions(intervalMs: 5000),
  ));
}
```

An absolute target is sent with the same default headers, auth headers and cookies as a request to `baseUri`.

## Auth chain

Compose multiple auth providers (header API key + Bearer in
`Authorization`, for example):

```dart
import 'package:mcp_io_http/mcp_io_http.dart';

final auth = AuthChain([
  const ApiKeyAuth(key: 'k...'),   // header X-API-Key by default
  BearerAuth(token: 'jwt...'),
]);
```

OAuth2 with refresh on 401 / 403 (the host supplies the token request):

```dart
import 'package:mcp_io_http/mcp_io_http.dart';

OAuth2Auth buildOAuth(OAuth2TokenClient myTokenClient) => OAuth2Auth(
  tokenClient: myTokenClient,
  tokenEndpoint: Uri.parse('https://auth.example.com/token'),
  clientId: 'my-client',
  clientSecret: 'secret',
);
// HttpIoAdapter refreshes once after a 401 / 403 and replays the request.
```

mTLS: `MutualTlsAuth` only carries the certificate material. Build a
`SecurityContext` from it and pass that to the transport
(`HttpClient(context: ctx)` for `DartHttpIoTransport`, `securityContext:`
for `Http2IoTransport`).

## Learn more

- **Samples** — runnable examples: [github.com/makemind-academy](https://github.com/makemind-academy)
- **Lessons** — step-by-step courses: [academy.makemind.dev](https://academy.makemind.dev)
- **Magazine** — articles and case studies: [makemind.dev](https://makemind.dev)

## License

MIT — see [LICENSE](LICENSE).
