# Configuration

The plugin accepts four ways to configure the SATIM client. After registration, the client is available as `fastify.satim` (in the root scope and all child scopes).

## Option 1 — Multi-tenant with `getClient` (recommended for multi-tenant)

Resolve a different SATIM client per request — for apps serving multiple merchants. Takes precedence over all other modes.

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

> Keep tenant credentials and responses isolated — never let one tenant's client serve another's request.

## Option 2 — Environment variables (recommended for single-tenant)

```bash
SATIM_USERNAME=your_merchant_username
SATIM_PASSWORD=your_merchant_password
SATIM_TERMINAL_ID=E010XXXXXX
SATIM_API_URL=https://test2.satim.dz/payment/rest
```

```typescript
await fastify.register(fastifySatim, { fromEnv: true });
```

## Option 3 — Configuration object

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

## Option 4 — Pre-created client

```typescript
import { createSatimClient } from '@bakissation/satim';

const client = createSatimClient({ /* ... */ });
await fastify.register(fastifySatim, { client });
```

A client you build yourself, here or in `getClient`, reads amounts by the rules of the `@bakissation/satim` it comes from. Use version 3: version 2 still guesses a text such as `"12da34"`.

## Errors at registration

The plugin throws if no configuration is provided (none of `client` / `config` / `fromEnv` / `getClient`), or if it's registered twice on the same instance.

Full client config options (language, currency, HTTP, logging) are documented in the [SDK getting-started](https://github.com/bakissation/satim-ts/blob/main/docs/getting-started.md).
