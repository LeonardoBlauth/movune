---
phase: 04-physiotherapy
plan: '23'
status: complete
completed: 2026-12-08
commits: [bbcc440, b6b1691, 7b5fe50]
---

# Phase 04 Plan 23 — Corrected upload and integration gate

Signed-PDF admission and hashing now finish on an owned buffer before the reservation write transaction. Reservation and finalization independently reauthorize clinical access, the selected unit and the current target state.

## Verified controls

- Revoking clinical authority or removing the client-unit link after parsing returns `403`, with no attempt or private write.
- Creating an external upload conflict after parsing returns `409`, with no attempt or private write.
- Mutating the caller buffer after parsing does not change the stored bytes.
- Rejection audits use the clinically resolved membership without reusing it as reservation authority.

## Observed gates

| Check | Result |
| --- | --- |
| Focused HTTP/storage/PDF/contracts | Passed: 303 tests. |
| Full API gate | Passed: 436 tests, migration, generated-client check, typecheck and build. |
| Corrected-source preflight | Passed for `7b5fe50`. |
| Browser gate | Passed: 8 Playwright cases across CORS and proxy, with teardown. |

The 04-23 browser harness is disposable and leaves the reviewed 04-17 harness unchanged. No push, PR, merge or durable App promotion was performed.
