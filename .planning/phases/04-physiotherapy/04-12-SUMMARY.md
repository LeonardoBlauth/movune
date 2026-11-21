---
phase: 04-physiotherapy
plan: '12'
subsystem: physiotherapy attendance
tags: [physiotherapy, attendance, postgresql, openapi, tdd]
requires:
  - phase: 04-07
    provides: Protected Physiotherapy workflows and the existing scoped attendance API
provides:
  - Guarded first-absence preview and recording through the inclusive D-23 window
  - Generated action descriptor that signals when recording requires justification
  - Append-only notice and correction evidence in both authorized histories
affects: [04-15, 04-16, 04-17]
actuals:
  tokens: 8079
  tasks: 2
  commits: 4
tech-stack:
  added: []
  patterns: [Server-derived allowed actions, Occurrence row locking, Clock-controlled HTTP tests]
key-files:
  created: []
  modified:
    - ../movune-api-phase3/openapi/openapi.yaml
    - ../movune-api-phase3/packages/api-client/src/types.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.service.ts
    - ../movune-api-phase3/test/physiotherapy-contract.test.mjs
    - ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
key-decisions:
  - First absence from Pending or Confirmed uses the D-23 operation that applies the actual-notice consequence.
  - The absence descriptor requires justification only inside the post-end administrative window.
requirements-completed: [PHYSIO-03]
duration: 10min
completed: 2026-11-20
status: complete
---

# Phase 04 Plan 12 — Guarded first-absence window

**Effective administrators can preview and record the first Physiotherapy absence through the inclusive unit-local seven-day cutoff. The API requires justification after the scheduled end and derives the consequence from actual notice.**

## Execution worktrees

Preflight observed clean worktrees, both recorded Phase 3 and Phase 4 ancestors, Node 24.20.0, pnpm 11.24.0, Docker Engine 29.9.3, loopback binding and headless Chromium 158.0.8127.18. Integration tests used disposable migrated PostgreSQL and synthetic identities.

| Repository | Absolute worktree | Topic branch | Phase 3 ancestor | Phase 4 ancestor | Starting commit | Verified head |
|---|---|---|---|---|---|---|
| API | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-api-phase3` | `agent-phase4-physiotherapy-api` | `ee6c9a5` | `55d908744669562f3bd06828492fb2b519632b2d` | `0b1f7a070010d4b0583d72aa41924e540f656ed2` | `9ab0b505a64b7c31b1807f7a12286e1d3b583117` |
| App | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-app-phase3` | `agent-phase4-physiotherapy-app` | `f094f1e` | `97feaa7f4c5a0fe1a81f9ae6b4eead6ad45257ea` | `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e` | `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e` |

## Task commits

| Task | RED | GREEN |
|---|---|---|
| 1. Close post-end first absence on the guarded HTTP path | `9379bd1` | `61bb7d3` |
| 2. Protect closing boundaries and recorded attendance | `5ebfb5e` | `9ab0b50` |

## Verification

| API command | Observed result |
|---|---|
| `pnpm test -- physiotherapy-http physiotherapy-attendance physiotherapy-contract` | Task 1 RED had 3 expected failures and 94 passes. The contract lacked the conditional reason description, and neither open status exposed first-absence actions after end. Task 1 GREEN and its committed tracer rerun each passed all 97 tests. |
| `pnpm test -- physiotherapy-http physiotherapy-attendance physiotherapy-contract` | Task 2 RED had 2 expected failures and 110 passes. Formal correction accepted Pending or Confirmed to Absent with consequence `none`. Task 2 GREEN passed all 112 tests. |
| `pnpm test -- physiotherapy-eligibility physiotherapy-http physiotherapy-attendance physiotherapy-clinical physiotherapy-storage physiotherapy-contract` | 121 passed across 6 files. |
| `pnpm test -- agenda-http agenda-recurrence agenda-joint-confirmation agenda-web-contract-gap` | 15 passed across 4 files. |
| `pnpm test` | 241 passed across 60 files. |
| `pnpm run api-client:generate`, `pnpm run api-client:check`, `pnpm run verify:frozen`, `pnpm run db:migrate:test`, `pnpm run typecheck`, `pnpm run build` | Each exited successfully. Generated types matched canonical OpenAPI. |

The real HTTP cases covered each eligible role through scheduled end, the administrator-only window and its DST-adjusted cutoff, and unit, tenant and cancellation denials. Clock and permission changes between preview and recording were rechecked, and parallel recording created one attendance fact and one applicable consumption. Notice at the three-hour threshold produced a pending replacement. Actual notice during or after the appointment produced the applicable consumption. Both private histories showed the actual notice, recording time, actor and justification. Finalized Present, Absent and No-show required formal correction, with their original facts retained. The still-pending occurrence raised attention at end.

## Deviations from plan

- **Task 1, Rule 1.** The first GREEN run exposed an incorrect test expectation for the input error code. The test now checks the existing contract code `invalid-operation`.
- **Task 2, Rule 2.** The formal correction route could submit an absence from an open attendance state without applying the session consequence. The agreed D-23 guard rejects that transition with `invalid-transition` and retains formal corrections of finalized facts.

## Remaining gate

Plans 04-16 and 04-17 cover the protected drawer and the integrated Chromium path. The global Physiotherapy requirements remain pending phase sign-off.

## Self-Check: PASSED

All five touched API paths and all four task commits were confirmed. The API worktree was clean and the committed diff passed the whitespace check.
