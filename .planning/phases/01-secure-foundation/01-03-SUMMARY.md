# Plan 01-03 summary — access foundation

**Completed:** 2026-11-10  
**API branch:** `feature/secure-foundation-api-identity`

## Delivered boundary

- D-04's authorization matrix is normalized as Role / Allowed actions / Denied
  actions without expanding the approved permission scope.
- `canPerformFoundationAction` independently requires organization, accessible
  unit, `core.identity` capability, a foundation permission, and responsibility.
- The policy allows only `foundation.invitation.manage`,
  `foundation.audit.read`, and `identity.session.self`; future-domain
  permissions are denied.
- PostgreSQL migration `0001_access_foundation` creates only the tenant and
  identity/access foundation: organizations, units, memberships, scoped access
  grants, invitations/outbox, sessions and append-only audit events.
- Organization-scoped RLS is enabled as a database backstop; server policy
  remains the authorization authority.
- The OpenAPI contract declares the server-resolved `EffectiveAccess` shape and
  the generated private client was regenerated from that canonical source.

## Privacy and security review

- Tests use synthetic identifiers only; no clinical, financial, credential or
  real personal data was introduced.
- Invitation delivery metadata intentionally excludes activation links, proofs
  and provider payloads. Audit records contain only IDs, action/outcome,
  correlation and bounded metadata.
- No external identity provider, AWS resource, telemetry payload, browser
  storage or production data path was added.

## Verification

- `pnpm --dir ../movune-api test` passed: 7 files, 13 tests.
- `pnpm --dir ../movune-api run db:migrate:test` passed with PostgreSQL
  Testcontainers.
- `pnpm --dir ../movune-api run api-client:check` passed.
- `pnpm --dir ../movune-api run typecheck` and `build` passed.
- `git diff --check` passed.

**Verification status: passed**

No branch was pushed, no pull request or release was opened, no AWS resource
was provisioned and no `master` branch changed.
