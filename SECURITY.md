# Security Policy

## Supported versions

This project follows semantic versioning. Security fixes are applied to the **latest released minor version** only. Please upgrade before reporting.

## Reporting a vulnerability

**Do not open a public issue or pull request for security vulnerabilities.**

Report privately via GitHub's **Private Vulnerability Reporting**:

1. Go to the [Security tab](https://github.com/bakissation/fastify-satim/security) of this repository.
2. Click **Report a vulnerability**.
3. Describe the issue, affected version, and reproduction steps.

You'll get an acknowledgement and can track the fix in the private advisory. Once a fix ships, the advisory is published with credit (unless you prefer to remain anonymous).

## Why this matters here

This plugin exposes the [`@bakissation/satim`](https://github.com/bakissation/satim-ts) SDK — and optionally HTTP routes — inside Fastify apps that process **real SATIM payments**. Of particular interest:

- **Credential & card-data handling** — the plugin must never log merchant credentials, terminal IDs, PANs, or CVV/CVC; sensitive data must not leak into logs or error responses (errors are mapped to safe HTTP responses by `src/error-handler.ts`).
- **Multi-tenant credential isolation** — the per-request `getClient(request)` resolver must not leak one tenant's credentials/responses to another.
- **Route input validation** — the built-in routes validate bodies via JSON schema; bypasses or injection through route params/bodies are in scope.
- **Error mapping** — anything that surfaces internal/SDK error detail (stack traces, credentials) to HTTP clients.

## Out of scope

- Vulnerabilities requiring an already-compromised machine or a maliciously modified `.env`.
- Issues in SATIM's own gateway/API (report those to SATIM) or in Fastify itself.

## Good hygiene for everyone

Never paste merchant credentials, terminal IDs, card numbers, or `.env` contents into issues, PRs, or logs.
