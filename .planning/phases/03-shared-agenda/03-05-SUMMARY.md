---
phase: 03-shared-agenda
plan: "05"
subsystem: agenda-api-web
tags: [postgresql, openapi, generated-api-client, react, playwright, timezone]
requires:
  - phase: 03-04
    provides: protected Agenda workspace and generated-client boundary
provides:
  - atomic scoped cancellation with per-occurrence history
  - typed Web rescheduling, finite multi-weekday recurrence and scoped cancellation
  - unit-local reschedule prefill preserving the original instant
affects: [phase-4, phase-5, agenda]
tech-stack:
  added: []
  patterns: [scope through generated contract, unit-local datetime prefill regression]
key-files:
  created: []
  modified: [../movune-api/src/modules/agenda/agenda.repository.ts, ../movune-app/src/components/agenda/booking-dialog.tsx, ../movune-app/src/agenda/time-zone.ts]
requirements-completed: [AGENDA-02, AGENDA-04, AGENDA-05]
actuals:
  tasks: 3
  commits: 7
status: complete
---

# Phase 3 Plan 05: Scoped Agenda Gap-Closure Summary

Scoped rescheduling, cancellation and finite multi-weekday recurrence now complete the authoritative Agenda flow while preserving server-owned authorization, history and the unit-local instant.

## Delivered

- Cancellation requires an explicit scope and atomically transitions only eligible future scheduled rows, preserving history per occurrence and identifier-only audit metadata.
- API client `0.1.8-agenda-scope.0` exposes the scoped contract; the Web uses only generated types for reschedule and cancellation.
- Web supports retained scoped reschedule drafts, finite date-range recurrence with selected weekdays and independent times, preview and scoped cancellation.
- Time-zone regression fixed: a `12:00Z` occurrence is presented as `09:00` in São Paulo and an unchanged confirmation remains `12:00Z`.

## Integrated Evidence

- API contract merged to `dev`: `ee6c9a5b25c176176dac9e9e0fbf847464dd64e9`; published client `0.1.8-agenda-scope.0`.
- Web scoped-flow merge: `97eee1322e01891c68d5310d49579b67ae5d6de2`.
- Web time-zone correction merge: `f094f1e9017c6453a13a2f55fccaa0c0ad2642d0`.
- API full gate: 54 files / 116 tests, disposable migration, generated-client check, typecheck and build passed.
- Web final gate: frozen install, 19 Playwright tests, typecheck and build passed locally and in PR CI.
- Final Phase 3 verifier: 5/5 roadmap must-haves verified.

## Task Commits

1. Scoped cancellation RED/GREEN — `b8dac1d`, `f6b1846`, `fc949f6`
2. Scoped Web flows — `4b5f4f4`, `a9b5720`, `8de378e`
3. Unit-local reschedule regression/fix — `134323e`, `2cc79e8`

## Deviations

Verification found two missing flows and then a unit-time-zone prefill bug. Each was addressed with RED regression coverage and reviewed PRs; none expanded into specialty consequences, reservations, waiting lists, attendance, clinical or financial functionality.

## Next Readiness

Phase 3 is complete. Phase 4 may build Physiotherapy consequences on the shared Agenda boundary; Phase 5 may add participant-level Pilates reservations without changing the shared capacity invariant.

