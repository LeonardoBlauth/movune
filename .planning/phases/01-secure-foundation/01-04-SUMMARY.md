# Plan 01-04 summary — restricted bootstrap invitation

**Completed:** 2026-11-14
**API branch:** `feature/secure-foundation-api-identity`

## Delivered boundary

- The server-only first-organization bootstrap persists the organization, first unit, pending `Administradora` membership, initial invitation and delivery-outbox record in one transaction.
- Invitation proofs are random, one-way hashed before persistence and expire after 24 hours. Proof-bearing URLs exist only in the dispatch invocation and synthetic test inbox.
- Dispatch occurs after commit through the injected `InvitationDelivery` port. Its one terminal outcome is persisted as `delivered` or `delivery-failed`; failed delivery never activates access or retries automatically.
- The bootstrap command requires its server-held capability and activation base URL. Without a configured delivery adapter it records a recoverable failed delivery rather than sending a message or exposing a secret.
- Bootstrap audit metadata is allowlisted and excludes recipient addresses, activation URLs, proofs, tokens and credentials.

## Verification

- `pnpm --dir ../movune-api test` passed: 13 files, 25 tests.
- `pnpm --dir ../movune-api run db:migrate:test` passed with disposable PostgreSQL Testcontainers.
- `pnpm --dir ../movune-api run api-client:check` and `typecheck` passed.
- `git -C ../movune-api diff --check` passed; Git reported only local LF→CRLF warnings.

No AWS resource, Cognito user pool, SES identity, real mailbox, credential, push, pull request or release was created.
