---
phase: 04-physiotherapy
plan: "08"
subsystem: agenda-api
tags: [physiotherapy, agenda, postgresql, eligibility, recurrence, tdd]
requires:
  - phase: 04-physiotherapy
    provides: Plan 04-01 generated Agenda contract and approved persistence boundary
provides:
  - Scoped Physiotherapy scheduling policy at the existing Agenda write boundary
  - Immutable booking origin and reservation revisions with atomic Agenda history
  - Read-only scheduling context and server-clock reschedule availability
affects: [04-02, 04-03, 04-05, 04-06, 04-10]
actuals:
  tokens: 41823
  tasks: 2
  commits: 4
tech-stack:
  added: []
  patterns: [transaction-scoped eligibility, append-only reservation revisions, unit-local recurrence]
key-files:
  created:
    - ../movune-api-phase3/drizzle/0013_physiotherapy.sql
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.module.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.repository.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.service.ts
    - ../movune-api-phase3/test/physiotherapy-eligibility.test.ts
    - ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
  modified:
    - ../movune-api-phase3/scripts/migrate-test.mjs
    - ../movune-api-phase3/src/db/schema.ts
    - ../movune-api-phase3/src/modules/access/policy.ts
    - ../movune-api-phase3/src/modules/agenda/agenda.controller.ts
    - ../movune-api-phase3/src/modules/agenda/agenda.module.ts
    - ../movune-api-phase3/src/modules/agenda/agenda.repository.ts
    - ../movune-api-phase3/src/modules/agenda/agenda.schema.ts
    - ../movune-api-phase3/src/modules/agenda/agenda.service.ts
    - ../movune-api-phase3/test/agenda-web-contract-gap.integration.test.ts
    - ../movune-api-phase3/test/effective-access.integration.test.ts
key-decisions:
  - "A successful ordinary move preserves the occurrence and booking origin and appends a reservation revision. Only the proposed evaluation excludes the selected reservations."
  - "Physiotherapy recurrence interprets weekdays and local times in the configured unit time zone. Final confirmation evaluates the batch with its cumulative allowance and resource claims."
requirements-completed: [PHYSIO-01, PHYSIO-02]
coverage:
  - id: D1
    description: Scoped Agenda scheduling, context and reschedule availability
    requirement: PHYSIO-01
    verification:
      - kind: integration
        ref: ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
        status: pass
    human_judgment: false
  - id: D2
    description: Typed offer and allowance decisions with concurrent rechecks and atomic rollback
    requirement: PHYSIO-02
    verification:
      - kind: integration
        ref: ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
        status: pass
      - kind: unit
        ref: ../movune-api-phase3/test/physiotherapy-eligibility.test.ts
        status: pass
    human_judgment: false
duration: 11min resumed execution
completed: 2026-11-18
status: complete
---

# Phase 4 Plan 08: Scoped Physiotherapy Scheduling Summary

**The shared Agenda now applies the same persisted eligibility and authority rules to individual Physiotherapy bookings, contextual registration, finite recurrence and ordinary rescheduling.**

## Accomplishments

- Migration `0013_physiotherapy.sql` adds explicit unit time zones, scoped professional membership links, immutable eligibility versions and operational history. The guarded context read resolves an authorized subject and returns the sole active offer, typed absence or typed overlap.
- Single creation and contextual registration record the booking origin, reservation and audit in the Agenda transaction. Recurrence preview reads the current state. Confirmation reevaluates every candidate against the unit time zone, resource claims and cumulative allowance, with rollback on any denial.
- The occurrence list reports ordinary rescheduling availability against the server clock. The mutation rechecks effective scope and the scheduled start independently, keeps the occurrence ID and origin, and appends a reservation revision only on success.

## Task Commits

| Task | RED | GREEN |
|---|---|---|
| 1. Scoped individual booking and context | `08996f1` | `b55a05f` |
| 2. Contextual registration, recurrence and ordinary rescheduling | `1d14c17` | `c671e36` |

The API worktree at `../movune-api-phase3` is on `agent-phase4-physiotherapy-api`, descended from the verified Phase 3 `dev` commit `ee6c9a5b25c176176dac9e9e0fbf847464dd64e9`. The recorded duration covers the resumed work. Both RED commits preceded the resumption.

## Verification

- Plan 04-01 generated-client drift check passed. The Task 1 focused suite passed with 33 tests, and the Task 2 suite passed with 46 tests.
- The disposable PostgreSQL migration, API typecheck and build passed.
- The full API suite passed with 149 tests in 57 files. The full suite covered the generic Agenda and effective-access regressions.
- PHYSIO-01 and PHYSIO-02 coverage here is the API scheduling slice. The global requirements ledger remains pending for browser validation and replacement and reversal behavior, as tracked by the Phase 4 validation matrix.

## Deviations from Plan

- **Rule 1.** The recurrence mapper now selects public occurrence fields explicitly, keeping the internal policy status out of the response. The contextual test supplies the contact required by the shared registration parser. The series test checks the four accepted audits and verifies that typed overlap leaves that count unchanged.
- **Rule 1.** Two existing regression files were updated for the approved contract and scoped grants. The generic Agenda test uses the Pilates modality to preserve its existing selector and access assertions. The effective-access test checks the new Physiotherapy grants while keeping capability enablement separate.
- **Rule 3.** Docker Desktop was started locally to restore the Linux engine. The planned integration and migration checks ran against disposable PostgreSQL containers from the locally available image.

## Self-Check: PASSED

All 16 API files and the summary exist. The four task commits are reachable from the verified API worktree, which is clean.
