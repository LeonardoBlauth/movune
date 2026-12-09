# Plan 01-07 summary — server-resolved effective access

**Completed:** 2026-11-14
**API branch:** `feature/secure-foundation-api-identity`

## Delivered boundary

- `GET /me/access` now returns only the authenticated subject's server-resolved organization, accessible units, enabled capabilities, permissions and responsibilities.
- The `EffectiveAccessGuard` verifies the Cognito access token before the protected handler, resolves exactly one active Movune membership, and attaches a frozen effective context to the request.
- `GET /access/proof` is the narrow non-domain authorization proof route. It requires organization, an accessible unit, `core.identity`, `foundation.invitation.manage` and `organization-administrator` independently.
- Browser headers, query parameters and bodies do not choose organization, unit, capability, permission or responsibility. A subject with no active membership or memberships in multiple organizations fails closed.
- Allow/deny proof events are appended to the audit trail using resolved organization and membership context; transport responses disclose no protected data after denial.
- The canonical OpenAPI contract and generated client types include both access operations.

## Verification

- `pnpm test -- access` passed: 3 files, 15 tests.
- `pnpm run db:migrate:test` passed with disposable PostgreSQL Testcontainers.
- `pnpm run api-client:check`, `pnpm run typecheck` and `pnpm run build` passed.

## Focused threat and privacy review

- T-01-11 elevation/disclosure: mitigated by server-only membership/grant resolution, immutable request context, five independent denial tests and ignored browser scope input.
- T-01-12 repudiation: proof decisions write allowlisted audit events under the resolved organization and actor membership.
- Bootstrap context is minimized to organization/unit/access grants only; it returns no domain records, raw tokens, credentials, IP addresses or device data.

No AWS resource, real personal data, push, pull request, merge or release was created.
