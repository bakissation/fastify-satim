# Architecture & internals

How the plugin is built — for contributors. Usage lives in [getting-started](./getting-started.md).

## Module map

```
src/
├── index.ts          # Plugin entry: resolve client (4 modes), decorate fastify.satim, register routes; wrapped with fastify-plugin
├── routes.ts         # satimRoutes: optional /register, /status, /confirm, /refund with schema validation + hooks
├── error-handler.ts  # handleSatimError (= satimErrorHandler): maps SDK errors → safe HTTP responses
└── types.ts          # RouteConfig, FastifySatimRoutesOptions, FastifySatimOptions + FastifyInstance augmentation
```

The package builds to ESM + CJS via tsup; `fastify`, `@bakissation/satim`, and `fastify-plugin` are externalized (not bundled). It holds no business logic — it decorates and optionally routes.

## Plugin lifecycle (`index.ts`)

```
fastify.register(fastifySatim, options)
  → fp() wrapper ensures the decorator escapes the plugin's encapsulation scope
  → fastifySatimPlugin(fastify, options):
       → if fastify.hasDecorator('satim') → throw  (double registration)
       → resolve the client from options, in precedence order:
            getClient  → multi-tenant: decorate 'satim' with null; routes resolve per request
            client     → use the pre-built client
            config     → createSatimClient(config)
            fromEnv    → createSatimClient(fromEnv())
            (none)     → throw (missing configuration)
       → fastify.decorate('satim', client)         # available in root + child scopes (via fp)
       → if options.routes → register satimRoutes(...)
```

`fastify.satim` is typed through a `FastifyInstance` module augmentation in `types.ts`.

## Routes (`routes.ts`)

`satimRoutes` is a `FastifyPluginCallback`. For each enabled route key (`register`, `getOrderStatus`, `confirm`, `refund`) it:
- resolves the path/method (defaults: the key's path, `POST`),
- attaches a JSON body **schema** for validation,
- merges global + per-route `preHandler` / `onSend` hooks,
- resolves the client for the request — **`getClient(request)` in multi-tenant mode**, otherwise the decorated `fastify.satim`,
- calls the matching client method and sends the response.

It warns if a route is configured with `GET`.

## Error handling (`error-handler.ts`)

`handleSatimError` (exported as `satimErrorHandler`) inspects the thrown SDK error and maps it to an HTTP status without leaking secrets:

| SDK error | HTTP |
|-----------|------|
| `ValidationError` | 400 |
| `SatimApiError` | 502 (carries `satimErrorCode`) |
| `TimeoutError` | 504 |
| `HttpError` / other | 502 / 500 |

Built-in routes use it automatically; you can also set it as your app's error handler via `fastify.setErrorHandler(satimErrorHandler)`.

## Tests

`vitest` with a mocked `SatimClient` and Fastify's `inject` — no credentials or network. Type-level tests (`*.test-d.ts`) are checked via `npm run typecheck:test`. Full gate (lint, typecheck, typecheck:test, build, test) in [CONTRIBUTING](../CONTRIBUTING.md).
