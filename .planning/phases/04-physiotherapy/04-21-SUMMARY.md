---
phase: 04-physiotherapy
plan: '21'
subsystem: Audited client-document reveal
tags: [clients, authorization, tenant-isolation, audit, postgresql, tdd]
requires:
  - phase: 04-15
    provides: Explicit selected-unit client context
  - phase: 04-18
    provides: Protected callback and current-context safeguards
provides:
  - Transaction-scoped effective selected-unit authorization for document reveal
  - Locked membership, capability, permission and client-unit facts through allowed audit commit
  - Deterministic HTTP/PostgreSQL revocation and lock-order regressions
affects: [04-23]
actuals:
  tasks: 2
  commits: 1
  commits_sha: [9dfd583]
completed: 2026-11-22
status: complete
---

# Phase 04 Plan 21 — Audited selected-unit document reveal

The client-document repository now reestablishes the exact effective authority in the same transaction that retrieves ciphertext and writes the allowed audit. It requires the active membership, selected-unit assignment, `core.clients`, a `clients.read` role grant and the client-to-unit link, locking those positive rows until commit. The controller remains an entry gate; it is no longer the last authorization decision before decryption.

## TDD evidence

The RED barrier ran after `requireReadableClient` and before the real repository reveal. Independently deleting the selected-unit assignment, organization Clients capability or last role produced an incorrect `200` before the fix. With the transaction-scoped recheck, all three return the existing generic `403`, expose no document value and create no allowed reveal audit.

The real PostgreSQL overlap test holds `audit_events` long enough to observe the authorized reveal blocked at its audit insert, then observes concurrent selected-unit revocation blocked by the reveal's positive-fact locks. Once audit commits, that reveal returns the synthetic document, revocation commits, and the next reveal returns `403`.

## Observed verification

| Check | Result |
| --- | --- |
| `pnpm test -- clients-http` | Passed: 7 tests. |
| `pnpm test -- clients-http effective-access physiotherapy-contract` | Passed: 57 tests. |
| `pnpm test -- physiotherapy-pdf-structure clients-http` | Passed: 145 tests. |
| `pnpm run typecheck` | Passed. |
| `pnpm run build` | Passed. |

No API contract, migration, generated client or document response expansion occurred. The only audit metadata remains the client ID, selected unit and actor already required by the existing audit schema. The pre-existing untracked browser harness files were not staged or changed.

## Remaining handoff

The corrected API head for subsequent provenance and integration gates includes `9dfd583` after the completed 04-19 commits. Plan 04-23 must independently prove corrected-source provenance before its real browser gate.
