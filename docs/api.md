# API overview

- REST with JSON, versioned under `/v1`.
- Every operation is a POST with a JSON body. Nothing sensitive goes in URLs or logs.
- Swagger UI at `/docs` and OpenAPI JSON at `/docs-json` once deployed.
- HTTPS only, authentication on every route except sign-in and health, tenant isolation, input validation and rate limiting.

## Today
| Route | Purpose |
|---|---|
| POST /v1/health | Server status, name and version |

## Planned groups
Auth and sessions, users and roles, sync push and pull, items, partners, documents, stock, accounts and journal, reports.

The server is not deployed yet. This page will link the live docs when it is.
