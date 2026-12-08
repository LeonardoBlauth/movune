---
phase: 04-physiotherapy
plan: '20'
subsystem: Physiotherapy attendance
tags: [physiotherapy, attendance, correction, audit, postgresql, tdd]
requires:
  - phase: 04-12
    provides: Approved first-absence time and actor policy
  - phase: 04-19
    provides: Phase 04 security-gap closure baseline
provides:
  - History-aware first-absence eligibility after formal attendance correction
  - Correction-only handling for reopened Absent, No-show and Present histories
  - PostgreSQL regressions covering unchanged durable consequences on denied replays
affects: [04-22, 04-23]
actuals:
  tasks: 2
  commits: 1
  commits_sha: [c5b3522]
completed: 2026-11-22
status: complete
---

# Phase 04 Plan 20 — Historical attendance remains correction-only

`firstAbsenceAccess` now treats any prior finalized attendance event (`absent`, `no-show` or `present`) as historical finalization. When its current status is later formally corrected to Pending or Confirmed, descriptors, absence preview and ordinary absence recording all return the established invalid-transition outcome. The formal correction route remains append-only and can correct that reopened historical record to Absent with valid authority, time, notice and justification.

## TDD evidence

The focused RED was observed with the historical guard temporarily removed: after an eligible absence was corrected open, `absence-preview` incorrectly reappeared among allowed actions. Restoring the shared guard produces the typed denial. The integration coverage exercises prior Absent, No-show and Present records, both Pending and Confirmed reopen states, and a formal correction back to Absent.

For an eligible original absence, the test retains the original replacement identifier and asserts no additional attendance, consumption, replacement, release history or allowed-action audit is created by denied preview/write retries. Present and No-show reopen flows retain their original consumption/replacement counts while the authorized correction appends exactly one event.

## Observed verification

| Check | Result |
| --- | --- |
| Focused corrected-attendance regression | Passed: 4 tests. |
| `pnpm test -- physiotherapy-http physiotherapy-attendance physiotherapy-contract` | Passed: 153 tests. |
| `pnpm run typecheck` | Passed. |
| `pnpm run build` | Passed. |
| `git diff --check` | Passed. |

No migration, external contract, generated-client or financial behavior changed. The pre-existing untracked browser harness files were not staged or changed.
