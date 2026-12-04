# Architecture and data design

## Client
Flutter desktop app (Windows first). Clean Architecture per feature, Cubit state management, dependency injection, repositories that return a result or a failure. All texts come from translation files, all colors from one theme.

## Data
- Each device keeps a local database (Drift on SQLite) and works fully offline.
- Planned: a NestJS and PostgreSQL server holds the shared copy. Changes go through a local outbox with idempotency keys and are pulled by cursor.
- Company isolation: one database file per company plus a tenant id on every row. A query without the tenant filter cannot reach another company by accident.
- Branches: branch-scoped data carries a branch id. Owners and multi-branch roles see consolidated numbers.
- Money: integer piastres. VAT rate comes from company settings.

## Conflicts
Sales and documents are append-only, so they never conflict. Editable records use last write wins. The overwritten version is always kept and every conflict appears in a visible list. No silent data loss, no lost sale, no wrong stock or balance.

## Security (planned)
Sign in by phone or email. Short-lived access tokens, rotating refresh tokens with reuse detection, tokens bound to device and company, idle and absolute timeouts, server-side revoke, login rate limits and lockout, two-factor for owner and accountant, audit trail, secure token storage on the device. Permissions are checked on the server on every request.

## Engineering rules
One task per commit, a written spec before any code, no code comments, small files, an automated rules check and tests before every commit.
