# @bakissation/fastify-satim

A **Fastify plugin** for the [SATIM (SATIM-IPAY)](https://github.com/bakissation/satim-ts) payment gateway — drop SATIM **CIB & Edahabia** payments into any Fastify app with a typed `fastify.satim` decorator, optional built-in routes, schema validation, and multi-tenant support. Works with **Fastify v4 and v5**.

[![npm](https://img.shields.io/npm/v/@bakissation/fastify-satim?label=npm&color=cb3837)](https://www.npmjs.com/package/@bakissation/fastify-satim)
[![CI](https://github.com/bakissation/fastify-satim/actions/workflows/ci.yml/badge.svg)](https://github.com/bakissation/fastify-satim/actions/workflows/ci.yml)
[![license](https://img.shields.io/npm/l/@bakissation/fastify-satim?color=blue)](./LICENSE)

- 🧩 **Typed decorator** — `fastify.satim` exposes the full SATIM client (`register`, `getOrderStatus`, `confirm`, `refund`) with IDE autocompletion across all scopes.
- 🏢 **Multi-tenant** — resolve different SATIM credentials per request via `getClient(request)`, or stay single-tenant with env vars / a config object / a pre-built client.
- 🛣️ **Built-in routes (opt-in)** — `/register`, `/status`, `/confirm`, `/refund` with JSON-schema validation and per-route hooks — or wire your own.
- 🔒 **Secure by default** — centralized error mapping that never leaks credentials, POST-only by default, and no secret logging.

> 📖 **[Read the case study →](https://berkati.xyz/case-studies/fastify-satim-plugin/)** — how this plugin cuts SATIM integration from hundreds of lines of boilerplate per project to a single `register()` call.

## Installation

```bash
npm install @bakissation/fastify-satim
```

Requires **Node.js ≥ 18** and **Fastify v4 or v5** (Fastify v5 needs Node 20+). The core SDK [`@bakissation/satim`](https://github.com/bakissation/satim-ts) is included as a dependency.

## Quick start

```typescript
import Fastify from 'fastify';
import fastifySatim, { interpretOrderStatus } from '@bakissation/fastify-satim';

const fastify = Fastify();
await fastify.register(fastifySatim, { fromEnv: true });

// Create an order, redirect the customer to the payment page
fastify.post('/checkout', async (request, reply) => {
  const order = await fastify.satim.register({
    orderNumber: 'ORD001',
    amount: 5000,                 // 5000 DZD
    returnUrl: 'https://yoursite.com/payment/success',
    failUrl: 'https://yoursite.com/payment/fail',
    udf1: 'INV001',
  });
  if (order.isSuccessful()) return { redirectUrl: order.formUrl };
  return reply.status(400).send({ error: 'Failed to create order' });
});

// Verify payment status server-side after the redirect
fastify.post('/payment/callback', async (request) => {
  const { orderId } = request.body as { orderId: string };
  const status = await fastify.satim.getOrderStatus(orderId);
  return status.isPaid()
    ? { status: 'paid', orderNumber: status.orderNumber }
    : { status: interpretOrderStatus(status.orderStatus) };
});

await fastify.listen({ port: 3000 });
```

## Configuration

The plugin accepts four ways to configure the SATIM client.

### Option 1 — Multi-tenant with `getClient` (recommended for multi-tenant)

```typescript
import { createSatimClient } from '@bakissation/satim';

const tenantClients = new Map();

await fastify.register(fastifySatim, {
  getClient: (request) => {
    const tenantId = request.headers['x-tenant-id'];
    if (!tenantClients.has(tenantId)) {
      const cfg = getTenantConfig(tenantId);
      tenantClients.set(tenantId, createSatimClient({
        userName: cfg.userName,
        password: cfg.password,
        terminalId: cfg.terminalId,
        apiBaseUrl: 'https://test2.satim.dz/payment/rest',
      }));
    }
    return tenantClients.get(tenantId);
  },
  routes: true,
});
```

When `getClient` is provided it takes precedence over all other configuration methods.

### Option 2 — Environment variables (recommended for single-tenant)

```bash
SATIM_USERNAME=your_merchant_username
SATIM_PASSWORD=your_merchant_password
SATIM_TERMINAL_ID=E010XXXXXX
SATIM_API_URL=https://test2.satim.dz/payment/rest
```

```typescript
await fastify.register(fastifySatim, { fromEnv: true });
```

### Option 3 — Configuration object

```typescript
await fastify.register(fastifySatim, {
  config: {
    userName: 'your_username',
    password: 'your_password',
    terminalId: 'E010XXXXXX',
    apiBaseUrl: 'https://test2.satim.dz/payment/rest',
    language: 'fr',
    currency: '012',
  },
});
```

### Option 4 — Pre-created client

```typescript
import { createSatimClient } from '@bakissation/satim';

const client = createSatimClient({ /* ... */ });
await fastify.register(fastifySatim, { client });
```

## API

After registering the plugin, the SATIM client is available as `fastify.satim`:

### `fastify.satim.register(params)`

Creates a new payment order.

```typescript
const response = await fastify.satim.register({
  orderNumber: 'ORD001',     // Required: unique order ID (max 10 chars)
  amount: 5000,               // Required: amount in DZD (min 50). Accepts number, string, or bigint
  returnUrl: 'https://...',   // Required: success redirect URL
  failUrl: 'https://...',     // Optional: failure redirect URL
  udf1: 'REF001',             // Required: your reference
});

if (response.isSuccessful()) console.log('Redirect to:', response.formUrl);
```

### `fastify.satim.getOrderStatus(orderId, language?)`

Checks the current status of an order — use this to verify payment after the customer redirect.

```typescript
import { interpretOrderStatus } from '@bakissation/fastify-satim';

const response = await fastify.satim.getOrderStatus(orderId);

if (response.isPaid()) {
  console.log('Payment successful!', response.amount);
} else {
  console.log('Status:', interpretOrderStatus(response.orderStatus));
}
```

### `fastify.satim.confirm(orderId, language?)`

Alias for `getOrderStatus()` — both call the same SATIM endpoint and return identical responses.

```typescript
const response = await fastify.satim.confirm(orderId);
if (response.isPaid()) console.log('Payment successful!');
```

### `fastify.satim.refund(orderId, amount, language?)`

Refunds a completed transaction.

```typescript
const response = await fastify.satim.refund(orderId, 5000);
if (response.isSuccessful()) console.log('Refund processed');
```

## Optional routes

For quick prototyping or simple integrations, enable built-in routes:

```typescript
// All routes, defaults (POST, default paths)
await fastify.register(fastifySatim, { fromEnv: true, routes: true });

// Custom prefix
await fastify.register(fastifySatim, { fromEnv: true, routes: { prefix: '/api/payments' } });
```

Configure each route individually with custom paths, methods, and hooks:

```typescript
await fastify.register(fastifySatim, {
  fromEnv: true,
  routes: {
    prefix: '/api/payments',
    register: {
      path: '/create-order',
      method: 'POST',
      preHandler: async (request) => {
        if (!request.headers.authorization) throw new Error('Unauthorized');
      },
    },
    getOrderStatus: { path: '/check-status' },
    // Omit a key to skip registering that route
  },
  preHandler: async (request, reply) => { /* global hook for all routes */ },
});
```

### Available routes

| Route key | Default path | Method | Description |
|-----------|--------------|--------|-------------|
| `register` | `/register` | POST | Create a new payment order |
| `getOrderStatus` | `/status` | POST | Check order payment status |
| `confirm` | `/confirm` | POST | Confirm a payment (alias of status) |
| `refund` | `/refund` | POST | Refund a transaction |

> Only routes you configure are registered. These are convenience endpoints — for production, add authentication, CSRF protection, and rate limiting (see [Security](#security)).

### Route request bodies

Amounts accept numbers, strings, or integers (large values handled via BigInt).

```jsonc
// POST /register
{ "orderNumber": "ORD001", "amount": 5000, "returnUrl": "https://example.com/success", "udf1": "REF001" }

// POST /status  (and POST /confirm)
{ "orderId": "order-id-from-register", "language": "fr" }

// POST /refund
{ "orderId": "order-id", "amount": 5000, "language": "fr" }
```

## Security

Payment routes should always be protected by authentication and CSRF tokens. The plugin warns if any route is configured to use `GET`.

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

### Centralized error handling

The plugin maps SDK errors to safe HTTP responses without leaking sensitive data:

```typescript
// ValidationError → 400, SatimApiError → 502, TimeoutError → 504
{ "error": "Bad Request", "message": "Invalid amount: must be at least 50 DZD", "statusCode": 400 }
```

Use it directly if you like:

```typescript
import { satimErrorHandler } from '@bakissation/fastify-satim';
fastify.setErrorHandler(satimErrorHandler);
```

### Best practices

- **No secret logging** — the plugin never logs credentials; logging is controlled by the core SDK.
- **Server-side verification** — always call `getOrderStatus()` / `confirm()` server-side; never trust client callbacks alone.
- **HTTPS + rate limiting** in production; validate order data; use unique `orderNumber`s.
- **Multi-tenant isolation** — when using `getClient`, keep tenant credentials/responses isolated.

Found a vulnerability? See [SECURITY.md](./SECURITY.md) — please don't open a public issue.

## Encapsulation

The plugin uses `fastify-plugin`, so `fastify.satim` is available in the root scope and all child scopes.

## TypeScript

Full type support with module augmentation for `fastify.satim`:

```typescript
import type {
  FastifySatimOptions, FastifySatimRoutesOptions, RouteConfig,
  SatimClient, SatimConfig,
  RegisterOrderParams, RegisterOrderResponse,
  ConfirmOrderResponse, RefundOrderResponse,
} from '@bakissation/fastify-satim';

// Helpers and error handler re-exported from the core SDK
import { satimErrorHandler, OrderStatus, interpretOrderStatus } from '@bakissation/fastify-satim';
```

## Contributing

Issues and PRs are welcome — please read [CONTRIBUTING.md](./CONTRIBUTING.md) and the [Code of Conduct](./CODE_OF_CONDUCT.md) first. Releases are automated from [Conventional Commits](https://www.conventionalcommits.org/) via semantic-release; **don't bump the version or edit the changelog by hand**.

## Credits

Built and maintained by **Abdelbaki Berkati** — [berkati.xyz](https://berkati.xyz) · [@bakissation](https://github.com/bakissation).
📖 [Read the case study →](https://berkati.xyz/case-studies/fastify-satim-plugin/)

## See also

- [@bakissation/satim](https://github.com/bakissation/satim-ts) — the core SDK
- [Fastify Plugins Guide](https://fastify.dev/docs/latest/Reference/Plugins/)

## License

[MIT](./LICENSE)
