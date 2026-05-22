# @bakissation/fastify-satim — documentation

Documentation for the Fastify SATIM plugin.

## Start here
- **[Overview & concepts](./overview.md)** — what the plugin is, when to use it vs the raw SDK, design notes.
- **[Getting started](./getting-started.md)** — install, register the plugin, first payment, environments.

## Usage
- **[Configuration](./configuration.md)** — the four config modes (multi-tenant, env, object, pre-built client).
- **[Built-in routes](./routes.md)** — `/register`, `/status`, `/confirm`, `/refund`: paths, methods, hooks, bodies.
- **[Security](./security.md)** — auth, CSRF, error mapping, best practices.

## Internals
- **[Architecture](./architecture.md)** — module map, plugin lifecycle, routes, error handling.

## SATIM itself
For the gateway API, environments, certification, and concepts, see the core SDK docs:
[overview](https://github.com/bakissation/satim-ts/blob/main/docs/overview.md) ·
[gateway reference](https://github.com/bakissation/satim-ts/blob/main/docs/satim-gateway.md) ·
[certification](https://github.com/bakissation/satim-ts/blob/main/docs/certification.md)

Found something out of date? PRs welcome — see [CONTRIBUTING](../CONTRIBUTING.md).
