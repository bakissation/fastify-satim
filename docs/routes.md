# Built-in routes

Opt-in convenience endpoints for quick prototyping. For production, prefer your own routes with auth, CSRF, and business logic (see [security](./security.md)).

## Enable

```typescript
// All routes, defaults (POST, default paths)
await fastify.register(fastifySatim, { fromEnv: true, routes: true });

// Custom prefix
await fastify.register(fastifySatim, { fromEnv: true, routes: { prefix: '/api/payments' } });
```

## Available routes

| Route key | Default path | Method | Description |
|-----------|--------------|--------|-------------|
| `register` | `/register` | POST | Create a new payment order |
| `getOrderStatus` | `/status` | POST | Check order payment status |
| `confirm` | `/confirm` | POST | Confirm a payment (alias of status) |
| `refund` | `/refund` | POST | Refund a transaction |

Only routes you configure are registered. Provide a routes object with just the keys you want.

## Per-route configuration

Each route takes a custom `path`, `method`, and `preHandler` / `onSend` hooks. Global hooks apply to all routes and can be overridden per route.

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
    // Omit a key to skip that route
  },
  preHandler: async (request, reply) => { /* global hook for all routes */ },
});
```

## Request bodies

Amounts accept a number or string in DZD and are passed straight to the SDK, where `@bakissation/dinar` handles precision (including decimals like `806.5`). A string has to hold one amount: `"5 000,50 DA"` is read, `"5000 DA."` or `"12da34"` answers 400. Minimum 50 DZD.

```jsonc
// POST /register
{ "orderNumber": "ORD001", "amount": 5000, "returnUrl": "https://example.com/success", "udf1": "REF001",
  "failUrl": "https://example.com/fail", "description": "Order description" }

// POST /status  (and POST /confirm)
{ "orderId": "order-id-from-register", "language": "fr" }

// POST /refund
{ "orderId": "order-id", "amount": 5000, "language": "fr" }
```

> The plugin warns if you configure any route to use `GET` — keep payment routes on `POST`.
