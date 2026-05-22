# Getting started

## Install

```bash
npm install @bakissation/fastify-satim
```

Requires **Node.js ≥ 18** and **Fastify v4 or v5** (Fastify v5 needs Node 20+). The core SDK [`@bakissation/satim`](https://github.com/bakissation/satim-ts) is included as a dependency.

## Register the plugin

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

`fromEnv: true` reads `SATIM_USERNAME`, `SATIM_PASSWORD`, `SATIM_TERMINAL_ID`, `SATIM_API_URL`. There are four ways to configure the client — see **[configuration](./configuration.md)**.

## Environments

Set `SATIM_API_URL` (or `apiBaseUrl`) per environment: certification `https://test2.satim.dz/payment/rest`, staging `https://test.satim.dz/payment/rest`, production `https://satim.dz/payment/rest`. Details in the [SDK gateway reference](https://github.com/bakissation/satim-ts/blob/main/docs/satim-gateway.md#environments).

Next: **[configuration](./configuration.md)** · **[routes](./routes.md)** · **[security](./security.md)**.
