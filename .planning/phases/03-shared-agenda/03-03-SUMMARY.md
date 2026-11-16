---
phase: 03-shared-agenda
plan: "03"
subsystem: agenda-api
tags: [agenda, clients, postgresql, transactions, authorization, audit]
requires:
  - 03-02 finite recurrence and scoped rescheduling
provides:
  - atomic contextual client, unit-link, and occurrence confirmation
  - authorized cancellation with released active availability and retained operational history
affects: [03-04, agenda-web]
tech-stack:
  added: []
  patterns: [in-transaction duplicate recheck, identifier-only audit metadata, historical availability release]
key-files:
  created: [../movune-api/drizzle/0011_agenda_cancellation.sql, ../movune-api/test/agenda-joint-confirmation.integration.test.ts]
  modified: [../movune-api/src/modules/agenda/agenda.repository.ts, ../movune-api/openapi/openapi.yaml]
decisions:
  - Contextual confirmation rechecks duplicates and capacity in the same PostgreSQL transaction that creates the client, unit link, and occurrence.
  - Cancellation changes only Agenda availability state; reason belongs to authorized occurrence history while audit metadata remains identifier-only.
patterns-established:
  - Final client creation that depends on an Agenda slot must be a single database transaction.
  - Cancelled occurrences are historical records excluded from active Agenda range queries and capacity allocation.
requirements-completed: [CLIENT-02, AGENDA-02, AGENDA-05]
actuals:
  tokens: 17422
  tasks: 3
  commits: 6
coverage:
  - id: D1
    description: Atomic contextual client and occurrence confirmation with duplicate recheck and rollback.
    requirement: CLIENT-02
    verification:
      - kind: integration
        ref: test/agenda-joint-confirmation.integration.test.ts#agenda contextual client confirmation
        status: pass
    human_judgment: false
  - id: D2
    description: Authorized cancellation releases active Agenda availability while retaining operational history.
    requirement: AGENDA-05
    verification:
      - kind: integration
        ref: test/agenda-http.integration.test.ts#cancels an authorized occurrence as historical availability release without specialty consequences
        status: pass
    human_judgment: false
  - id: D3
    description: Cancellation and history wording remains operational and does not imply specialty consequences.
    requirement: AGENDA-05
    verification: []
    human_judgment: true
    rationale: Clinic operators must review the operational wording in the Web surface introduced by Plan 03-04.
metrics:
  duration: 22m
  completed: 2026-11-16
status: complete
---

# Phase 3 Plan 03: Contextual Confirmation and Historical Cancellation Summary

Contextual registration now commits the masked client record, current-unit link, and constrained Agenda occurrence together; authorized cancellation preserves an auditable history while releasing only active Agenda availability.

## Delivered

- Added `POST /agenda/occurrences/confirm-client`, which parses untrusted identifiers only, resolves access on the server, rechecks duplicate state and acknowledgement inside one PostgreSQL transaction, and rolls back client, link, and occurrence on a duplicate, conflict, resource, or validation failure.
- Added generated OpenAPI/client types for contextual confirmation, cancellation, and occurrence history. Successful and correction responses contain masked client fields only; no raw document, phone, or email is returned or placed in audit metadata.
- Added `POST /agenda/occurrences/{occurrenceId}/cancel` and authorized `GET .../history`. Cancellation retains the occurrence and records actor, time, and reason, but excludes the row from active range/capacity queries. It neither creates nor implies session, credit, replacement, clinical, or payment effects.
- Added cancellation migration/history action support and explicit creation history for direct Agenda occurrences.
- Added integration coverage for final capacity conflict rollback, definitive and acknowledged possible duplicates, concurrent final confirmation, availability release, retained history, and generated contract privacy boundaries.
- Enforced the strict contextual input allowlist so browser-supplied organization or permission claims are rejected rather than silently ignored.

## Task Commits

1. **Task 1 RED: joint confirmation contract** — `2560f17` (`test`)
2. **Task 1 GREEN: atomic contextual confirmation** — `385a024` (`feat`)
3. **Task 2 RED: cancellation/history contract** — `a83c045` (`test`)
4. **Task 2 GREEN: historical cancellation** — `4263b60` (`feat`)
5. **Security RED: contextual authority claims** — `bbfe80a` (`test`)
6. **Security GREEN: strict contextual allowlist** — `4549df9` (`fix`)

## Verification

- `pnpm test -- agenda-contract agenda-joint-confirmation agenda-http` — passed (3 files, 10 tests).
- `pnpm test` — passed (53 files, 112 tests).
- `pnpm run db:migrate:test` — passed.
- `pnpm run api-client:check` — passed.
- `pnpm run typecheck` — passed.
- `pnpm run build` — passed.

## Decisions Made

- Final duplicate and capacity checks happen at the write boundary, not in a browser review step, so retries and concurrent confirmations cannot leave an orphan client or booking.
- Cancellation is a state transition with history, not a deletion; only `scheduled` occurrences consume capacity or appear in active Agenda ranges.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] Repaired direct occurrence slot allocation placeholder binding.**
- **Found during:** Task 2 RED execution.
- **Issue:** The direct occurrence slot query supplied an untyped, unused PostgreSQL parameter and returned HTTP 500 before cancellation could be exercised.
- **Fix:** Aligned the capacity-slot SQL placeholders with the supplied parameters and added creation history/audit in the same transaction.
- **Files modified:** `src/modules/agenda/agenda.repository.ts`
- **Verification:** Direct create, cancellation, replacement allocation, focused tests, and the full suite passed.
- **Commit:** `4263b60`

**2. [Rule 2 - Missing persistence] Added the smallest cancellation-history migration.**
- **Found during:** Task 2 implementation.
- **Issue:** The existing history action constraint could not store a cancellation action required for retained authorized history.
- **Fix:** Added migration `0011_agenda_cancellation`, schema alignment, and disposable-migration coverage.
- **Files modified:** `drizzle/0011_agenda_cancellation.sql`, `scripts/migrate-test.mjs`, `src/db/schema.ts`
- **Verification:** `pnpm run db:migrate:test` passed.
- **Commit:** `4263b60`

**3. [Rule 2 - Input validation] Rejected untrusted contextual authority fields.**
- **Found during:** Post-task threat-surface scan.
- **Issue:** The generated contract prohibited extra fields, but the server parser selected recognized fields and silently accepted browser-supplied organization or permission claims.
- **Fix:** Added a server-side allowlist plus RED integration evidence; effective organization, unit permission, and role remain resolved only from server access.
- **Files modified:** `src/modules/agenda/agenda.schema.ts`, `test/agenda-joint-confirmation.integration.test.ts`
- **Verification:** focused Docker integration test and `pnpm run typecheck` passed.
- **Commit:** `4549df9`

## Known Stubs

None.

## Next Phase Readiness

Plan 03-04 can consume the generated client operations for protected Week/Day surfaces, preserve contextual drafts after typed conflict correction, and present operational cancellation/history language for human review. No push, PR, merge, publication, or deployment occurred.

## Self-Check: PASSED

- Confirmed API commits `2560f17`, `385a024`, `a83c045`, and `4263b60` exist.
- Confirmed `drizzle/0011_agenda_cancellation.sql` and `test/agenda-joint-confirmation.integration.test.ts` exist.
