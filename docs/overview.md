# Overview & concepts

`@bakissation/fastify-satim` is a thin [Fastify](https://fastify.dev) plugin over the [`@bakissation/satim`](https://github.com/bakissation/satim-ts) SDK. It wires a SATIM client into your Fastify app as a decorator (`fastify.satim`) and, optionally, registers ready-made payment routes.

## When to use it

- **Use the plugin** if your backend is Fastify and you want the SATIM client available everywhere (`fastify.satim`), typed, with optional built-in routes and centralized error mapping.
- **Use the SDK directly** ([`@bakissation/satim`](https://github.com/bakissation/satim-ts)) if you're not on Fastify, or you want full control over routing.

For SATIM itself — what SATIM-IPAY is, CIB & Edahabia, 3DSecure, environments, the gateway API, and certification — see the SDK's docs:
- [Overview & concepts](https://github.com/bakissation/satim-ts/blob/main/docs/overview.md)
- [Gateway reference](https://github.com/bakissation/satim-ts/blob/main/docs/satim-gateway.md)
- [Certification & merchant requirements](https://github.com/bakissation/satim-ts/blob/main/docs/certification.md)

## What the plugin gives you

- **`fastify.satim`** — the full SATIM client (`register`, `getOrderStatus`, `confirm`, `refund`), available in the root scope and all child scopes (via `fastify-plugin`).
- **Four configuration modes** — multi-tenant `getClient`, env vars, a config object, or a pre-built client. See [configuration](./configuration.md).
- **Optional routes** — `/register`, `/status`, `/confirm`, `/refund` with JSON-schema validation and per-route hooks. See [routes](./routes.md).
- **Centralized error handling** — SDK errors mapped to safe HTTP responses without leaking secrets. See [security](./security.md).

## Design notes

- Uses **`fastify-plugin`** so the decorator isn't encapsulated to the registering scope.
- The plugin holds **no business logic** — it decorates + optionally routes. Authentication, CSRF, rate limiting, and receipts are your app's responsibility (see [security](./security.md)).
- **Never logs** credentials or card data; logging is controlled by the core SDK.

Next: **[getting started](./getting-started.md)**.
