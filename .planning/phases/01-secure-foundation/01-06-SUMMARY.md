# Plan 01-06 summary — revocable personal sessions

**Completed:** 2026-11-14
**API branch:** `feature/secure-foundation-api-identity`
**Starting API commit:** `3374043`

## Delivered boundary

- `POST /identity/login`, `/identity/refresh` and `/identity/logout` implement a 15-minute in-memory Cognito access state and a refresh session capped at 30 days.
- Refresh credentials are transmitted only in a host-only `Secure`, `HttpOnly`, `SameSite=Lax` cookie scoped to `/identity/refresh`; the database retains only SHA-256 hashes, including the immediately invalidated predecessor needed to detect replay.
- Refresh and logout require the exact server-configured Web `Origin` (development default: `http://localhost:5173`) and a separate anti-CSRF token. Credentialed CORS is limited to that exact origin.
- A replayed refresh credential receives a generic denial and revokes the active rotated session. Logout revokes its refresh session; recovery confirmation revokes all active sessions bound to the recovered identity.
- `GET /identity/sessions` exposes only current status and creation, last-use and expiry timestamps. `DELETE /identity/sessions/:sessionId` permits individual self-revocation only. No “revoke all other sessions” route was added.
- Personal-session authorization applies D-04 explicitly: a resolved active organization membership, `core.identity`, `identity.session.self`, and `self` responsibility are required; unit context is deliberately not applicable to this non-domain personal-security resource.
- Cognito access JWT validation checks signature, issuer, client, token use and expiry before the verified subject is resolved to one active Movune membership. The canonical OpenAPI contract and generated client types include the new API operations.

## Verification

- `pnpm test` passed: 15 files, 37 tests.
- `pnpm run db:migrate:test` passed with disposable PostgreSQL Testcontainers.
- `pnpm run api-client:check`, `pnpm run typecheck` and `pnpm run build` passed.
- `git diff --check` passed; Git emitted only local LF→CRLF conversion warnings.

## Focused threat and privacy review

- T-01-09 replay: mitigated with rotation, predecessor-hash replay detection, immediate revocation, exact-origin validation and CSRF validation.
- T-01-10 elevation/IDOR: mitigated with verified Cognito subject resolution, one-active-membership fail-closed behavior, D-04 personal-session policy and ownership tests.
- Session inspection intentionally omits IP address, browser/device fingerprint, location and raw credentials. Audit payloads contain only allowlisted session identifiers.

## Follow-up constraint

Login and recovery limits, and the 15-minute access-state registry, are in memory for this isolated API slice. A multi-instance deployment requires shared rate-limit and access-state infrastructure before production deployment.

No AWS resource, Cognito user pool, real personal data, push, pull request, merge or release was created.
