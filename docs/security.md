# Security

Payment routes must be protected. The plugin handles error mapping and avoids leaking secrets, but **authentication, CSRF, and rate limiting are your responsibility**.

## Authentication & CSRF

Use `@fastify/csrf-protection` and your auth on the built-in (or your own) routes via `preHandler` hooks:

```typescript
import csrf from '@fastify/csrf-protection';

await fastify.register(csrf);
await fastify.register(fastifySatim, {
  fromEnv: true,
  routes: {
    register: { preHandler: fastify.csrfProtection },
    getOrderStatus: {
      preHandler: [
        async (request) => { if (!request.user) throw new Error('Unauthorized'); },
        fastify.csrfProtection,
      ],
    },
  },
});
```

A global `preHandler` applies auth to all registered routes:

```typescript
await fastify.register(fastifySatim, {
  fromEnv: true,
  preHandler: async (request, reply) => {
    const token = request.headers.authorization?.replace('Bearer ', '');
    if (!token) return reply.code(401).send({ error: 'Unauthorized' });
    request.user = await verifyToken(token);
  },
  routes: true,
});
```

## Centralized error handling

SDK errors are mapped to safe HTTP responses (no credential/stack leakage):

```jsonc
// ValidationError → 400
{ "error": "Bad Request", "message": "Invalid amount: must be at least 50 DZD", "statusCode": 400 }
// SatimApiError → 502
{ "error": "Bad Gateway", "message": "Insufficient funds", "satimErrorCode": "...", "statusCode": 502 }
// TimeoutError → 504
{ "error": "Gateway Timeout", "message": "Payment gateway request timed out", "statusCode": 504 }
```

Apply the handler directly if you like:

```typescript
import { satimErrorHandler } from '@bakissation/fastify-satim';
fastify.setErrorHandler(satimErrorHandler);
```

(How it maps each error type lives in [architecture](./architecture.md).)

## Best practices

- **No secret logging** — the plugin never logs credentials; logging is the core SDK's job.
- **Server-side verification** — always call `getOrderStatus()` / `confirm()` server-side; never trust client callbacks alone.
- **HTTPS + rate limiting** in production; validate order data; use unique `orderNumber`s.
- **Multi-tenant isolation** — with `getClient`, keep each tenant's credentials/responses isolated.
- **Keep `POST`** — the plugin warns if a route is set to `GET`.

Report vulnerabilities privately — see [SECURITY.md](../SECURITY.md), never a public issue.
