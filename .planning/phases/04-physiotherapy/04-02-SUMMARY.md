---
phase: 04-physiotherapy
plan: "02"
subsystem: physiotherapy-api
tags: [agenda, attendance, replacements, postgresql, openapi, tdd]
requires:
  - phase: 04-08
    provides: Scoped Physiotherapy eligibility, append-only operational storage and the shared Agenda write boundary.
provides:
  - Guarded attendance, consumption and registered-client operational history.
  - Atomic use of a replacement in shared Agenda booking and issuance through scoped Agenda cancellation.
  - Append-only attendance correction and justified administrative consumption reversal.
affects: [04-03, 04-05, 04-06, 04-10]
actuals:
  tokens: 78681
  tasks: 3
  commits: 7
tech-stack:
  added: []
  patterns: [Scoped row locks, append-only operational history, unit-local calendar deadlines, OpenAPI-first transport]
key-files:
  created:
    - ../movune-api-phase3/drizzle/0014_physiotherapy_attendance.sql
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.controller.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.schema.ts
    - ../movune-api-phase3/test/physiotherapy-attendance.test.ts
  modified:
    - ../movune-api-phase3/openapi/openapi.yaml
    - ../movune-api-phase3/packages/api-client/src/types.ts
    - ../movune-api-phase3/src/modules/agenda/agenda.repository.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.repository.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.service.ts
    - ../movune-api-phase3/test/physiotherapy-contract.test.mjs
    - ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
key-decisions:
  - "Clinic cancellation attribution requires an effective administrator. Professional attribution requires the persisted responsible professional or effective administrator."
  - "Attendance corrections append the corrected status and leave the operational consumption and replacement facts independent. A consumption reversal is a separate administrative action."
patterns-established:
  - "A locked, scoped entitlement and its unique booking link commit with the new Agenda slot."
  - "Scoped cancellation delegates each Physiotherapy occurrence to the specialty policy before committing the selected Agenda scope."
requirements-completed: [PHYSIO-01, PHYSIO-02, PHYSIO-03]
coverage:
  - id: D1
    description: Guarded attendance, read-only absence preview and scoped registered-client history.
    requirement: PHYSIO-03
    verification:
      - kind: integration
        ref: ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
        status: pass
      - kind: unit
        ref: ../movune-api-phase3/test/physiotherapy-attendance.test.ts
        status: pass
    human_judgment: false
  - id: D2
    description: One linked Agenda booking per entitlement with scoped cancellation, offer continuity and standalone expiry.
    requirement: PHYSIO-02
    verification:
      - kind: integration
        ref: ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
        status: pass
    human_judgment: false
  - id: D3
    description: Separate administrative reversal of one applicable consumption within the local correction window.
    requirement: PHYSIO-03
    verification:
      - kind: integration
        ref: ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
        status: pass
    human_judgment: false
  - id: D4
    description: Backward-compatible shared Agenda entry points and generated operational API transport.
    requirement: PHYSIO-01
    verification:
      - kind: unit
        ref: ../movune-api-phase3/test/physiotherapy-contract.test.mjs
        status: pass
      - kind: integration
        ref: ../movune-api-phase3/test/agenda-http.integration.test.ts
        status: pass
    human_judgment: false
duration: 36min
completed: 2026-11-18
status: complete
---

# Phase 4 Plan 02: Physiotherapy Attendance and Replacement Summary

**The shared Agenda atomically books or issues a scoped Physiotherapy replacement, while guarded attendance and administrative reversal retain their own history.**

## Performance

- **Duration** 36 min across three tasks and 17 API files.
- **Execution window** 2026-11-18 14:16–14:52 UTC.
- **Worktree** `../movune-api-phase3` on `agent-phase4-physiotherapy-api`, with execution base `c671e36756e323e90f74ed8b3451fb0ac37ce327`. The recorded Phase 3 `dev` base `ee6c9a5b25c176176dac9e9e0fbf847464dd64e9` is an ancestor.

## Accomplishments

- Added private operational context for registered clients and occurrences. Confirmation records intent only. Present and explicit consumption share one applicable movement. Absence preview evaluates actual notice without writes, and the exact three-hour cutoff grants a pending replacement when the notice qualifies. Recorded reasons appear in authorized absence and No-show history.
- A responsible professional or effective administrator can grant one justified exception. Opening a linked draft leaves the entitlement pending. The Agenda create transaction rechecks entitlement scope, expiry and resource availability, then commits the use with the new occurrence. Client-origin expiry exposes an authorized remove or extend decision, with a manually chosen date for an extension.
- The existing Agenda cancellation route applies the authorized cause and specialty consequence to each affected occurrence in a single transaction. Offer-backed replacements derive expiry from immutable same-chain eligibility. Standalone replacements preserve the original cancellation instant and the cutoff calculated in the unit time zone. Both final booking paths reject a stale draft at the cutoff.
- Attendance correction records prior and resulting status, actor, time and any required reason. The separate administrative reversal preserves the original consumption and updates the effective allowance once. The time-window test crosses daylight saving time to verify the local seven-calendar-day deadline.

## Task Commits

| Task | RED | GREEN |
|---|---|---|
| 1. Guarded attendance and linked Agenda booking | `8f5e3ca`, `4653f58` | `2c21b29` |
| 2. Scoped Agenda cancellation and replacement provenance | `63e0ec0` | `2a6fab9` |
| 3. Append-only correction and administrative reversal | `7109807` | `36fa474` |

## Verification

- Observed RED before implementation for each task. Task 1 had ten new contract failures, five HTTP failures and five direct cutoff cases missing the policy. Task 2 had one contract failure and four HTTP failures. Task 3 had one contract failure and two HTTP failures.
- Task 1 passed 50 focused tests and repeated the tracer verification after commit. Task 2 passed 63 tests including existing Agenda HTTP and recurrence regressions. The final Task 3 focused suite passed 58 tests.
- The full API suite passed 179 tests in 58 files. The disposable PostgreSQL migration, OpenAPI client generation and drift check, typecheck and build all passed.
- The requirement references above describe the API delivery in this plan. The Phase 4 validation matrix still requires integrated Web and end-to-end evidence before global completion.

## Deviations from Plan

- **Rule 2** Added a database migration and its Drizzle and test-migration wiring to enforce scoped unique replacement use, stable append order and recorded deadlines in the existing tables. Task 1 commit `2c21b29`.
- The execution coordinator approved the cancellation cause mapping and clarified that an attendance correction is independent of consumption. These rules are covered at the guarded HTTP boundary.

## Self-Check: PASSED

All 17 changed API files and this summary exist. The seven task commits are reachable from the verified API execution branch, and the API worktree is clean.
