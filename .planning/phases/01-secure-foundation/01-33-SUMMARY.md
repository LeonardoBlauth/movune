# Plan 01-33 summary — authenticated invitation management

**Completed:** 2026-11-14
**API branch:** `feature/secure-foundation-api-identity`

## Delivered boundary

- `POST /invitations` creates a pending membership and invitation only through the caller's immutable effective access context. The request accepts only recipient email and target unit; organization, role, capability, permission and responsibility are never browser authority.
- The invitation target must be an accessible unit in the caller's resolved organization and must satisfy `core.identity`, `foundation.invitation.manage`, and `organization-administrator`.
- `POST /invitations/:invitationId/resend` and `/reissue` supersede the current usable invitation and its outstanding delivery row, then issue one fresh proof. The raw proof exists only in the post-commit delivery invocation.
- Explicit reissue is capped at three reissues per pending membership in a rolling 24-hour interval. A fourth request is denied with no new delivery.
- Invitation/outbox creation and supersession are transactional; delivery happens exactly once after commit and a failed delivery records its recoverable failure state without automatic retry.
- Canonical OpenAPI and generated client types include invitation creation, resend and reissue operations.

## Verification

- `pnpm test` passed: 16 files, 46 tests.
- `pnpm run db:migrate:test` passed with disposable PostgreSQL Testcontainers.
- `pnpm run api-client:check`, `pnpm run typecheck` and `pnpm run build` passed.
- `git diff --check` passed; only local LF→CRLF warnings were emitted.

## Focused threat and privacy review

- Server-resolved access prevents tenant/unit, capability, permission and responsibility escalation from client input.
- Reissued proofs are hashed at rest, supersede their predecessor, and never appear in API responses or audit metadata.
- The synthetic delivery inbox is test-only; no AWS, Cognito, SES, real mailbox or personal data was used.

No push, pull request, merge, tag, release or AWS resource was created.
