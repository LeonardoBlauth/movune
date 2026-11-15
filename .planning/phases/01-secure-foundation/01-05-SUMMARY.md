# Plan 01-05 summary — invitation activation and recovery

**Completed:** 2026-11-14
**API branch:** `feature/secure-foundation-api-identity`
**API commit:** `cc18c9c`

## Delivered boundary

- `POST /identity/activate` accepts only an invitation proof and password. It consumes a valid, unexpired proof in a database transaction, sets the provider password server-side and activates only the membership already bound to that invitation.
- Unknown, expired and reused proofs receive the same generic activation failure. Activation accepts no organization, unit, role, permission or responsibility input and creates no session.
- Recovery request and confirmation are separate routes with generic `202` responses. The server-only identity-provider port handles provider operations; passwords, proofs and recovery codes are never written to the database audit record or returned by the API.
- The approved in-memory abuse controls enforce 3 recovery requests per email and 10 per IP in 15 minutes, plus 5 confirmation attempts per email/IP pair in the same interval. Browser-supplied redirect URLs are not accepted.
- OpenAPI is the canonical public contract and its generated private client types were refreshed.

## Verification

- `pnpm --dir ../movune-api test` passed: 14 files, 28 tests.
- `pnpm --dir ../movune-api run db:migrate:test` passed with disposable PostgreSQL Testcontainers.
- `pnpm --dir ../movune-api run api-client:check`, `typecheck` and `build` passed.
- `git -C ../movune-api diff --check` passed before commit; only local LF→CRLF warnings were emitted.

## Follow-up constraint

The in-memory rate limiter proves the required behavior in this isolated API slice. Before a multi-instance deployment, the limiter must be backed by a shared, durable rate-limit store; that deployment concern is outside this plan.

No AWS resource, Cognito user pool, real mailbox, credential, push, pull request or release was created.
