---
phase: 04-physiotherapy
plan: "03"
subsystem: clinical-api
tags: [physiotherapy, clinical-records, authorization, postgresql, openapi]
requires:
  - phase: 04-02
    provides: Scoped attendance transactions and single applicable consumption
provides:
  - Registered-client clinical context, fixed initial anamnesis, protected print data and attributed corrections
  - Session-dated primary progress, pain baseline and observations, immutable addenda and atomic attendance effects
  - Scoped signed-copy and private upload-attempt persistence for the later PDF implementation
affects: [04-04, 04-09, 04-05, 04-07]
actuals:
  tokens: 47080
  tasks: 3
  commits: 5
tech-stack:
  added: []
  patterns: [scoped append-only records, transactionally audited reads and writes, OpenAPI-generated client]
key-files:
  created:
    - ../movune-api-phase3/drizzle/0015_physiotherapy_clinical.sql
    - ../movune-api-phase3/test/physiotherapy-clinical.test.ts
  modified:
    - ../movune-api-phase3/openapi/openapi.yaml
    - ../movune-api-phase3/packages/api-client/src/types.ts
    - ../movune-api-phase3/scripts/migrate-test.mjs
    - ../movune-api-phase3/src/db/schema.ts
    - ../movune-api-phase3/src/modules/access/policy.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.controller.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.repository.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.schema.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.service.ts
    - ../movune-api-phase3/test/physiotherapy-contract.test.mjs
    - ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
key-decisions:
  - "Approved one persisted initial Physiotherapy anamnesis per organization and client, with private unit scope and justified append-only corrections."
  - "Clinical access requires an effective physiotherapy.clinical grant, enabled Physiotherapy and registered-client unit scope. Reception is denied."
  - "The first linked session pain save can apply D-04 once. Later observations require existing progress and preserve corrected attendance."
requirements-completed: [PHYSIO-03, PHYSIO-04]
coverage:
  - id: D1
    description: Private registered-client anamnesis, original print data and attributed addenda
    requirement: PHYSIO-04
    verification:
      - kind: integration
        ref: ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
        status: pass
      - kind: integration
        ref: ../movune-api-phase3/test/physiotherapy-clinical.test.ts
        status: pass
    human_judgment: false
  - id: D2
    description: One dated primary session progress, optional separate pain baseline, and original-linked pain addenda
    requirement: PHYSIO-04
    verification:
      - kind: integration
        ref: ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
        status: pass
      - kind: unit
        ref: ../movune-api-phase3/test/physiotherapy-contract.test.mjs
        status: pass
    human_judgment: false
  - id: D3
    description: Locked status checks, single consumption and rollback across clinical and operational writes
    requirement: PHYSIO-03
    verification:
      - kind: integration
        ref: ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
        status: pass
      - kind: unit
        ref: ../movune-api-phase3/test/physiotherapy-attendance.test.ts
        status: pass
    human_judgment: false
duration: 19min
completed: 2026-11-19
status: complete
---

# Phase 4 Plan 03: Physiotherapy Clinical Records Summary

**An authorized clinician can save and print the initial anamnesis after registration and record dated progress and pain with immutable originals, justified corrections and a single applicable session consumption.**

## Performance

- The observed execution window ran for 19 minutes from the first recorded contract run through the full regression suite on November 19 in São Paulo.
- The API worktree was `../movune-api-phase3` on `agent-phase4-physiotherapy-api`. Execution started at `36fa474e942f2028aae6df00de2691158576414f`, descended from the verified Phase 3 `dev` baseline `ee6c9a5b25c176176dac9e9e0fbf847464dd64e9`.
- Three tasks were completed, including the approval checkpoint. Five API commits changed 13 files. Actual token estimate uses realized diff characters divided by four.

## Accomplishments

- Clinical context and both print modes work from an existing registered client independently of Agenda. The initial Movune form starts at Signature pending. It persists the original fixed fields and prefill, and authorized corrections append actor, server time and justification.
- Clinical reads, prints and writes enforce effective organization, unit, client, capability and permission scope. Reception and administrative-only actors receive a generic denial. Protected responses use private no-store caching. Audit metadata contains opaque references.
- Primary progress preserves the Agenda occurrence date and is unique per session. A Movune anamnesis may have one separate pain baseline. External signed classification begins with the first eligible registered session. Pain snapshots store explicit front and back region and extent selections on a 0–10 scale.
- A first session observation can save and apply the scoped Present and consumption consequence without creating progress. Equivalent immediate submissions return the existing observation. Later observations link to existing progress, and justified corrections append to their original records. Clinical writes and any attendance or consumption they create commit together.

## Decisions Made

- The user approved the checkpoint with “Approve persisted Physiotherapy clinical record boundary”.
- Registered-client prefill uses stored name and telephone. Date of birth remains blank because the registered-client API has no persisted source. The form supports a handwritten date on the printed copy.
- The scoped signed-copy association and private upload-attempt metadata are present in the migration. The signed-PDF contract belongs to Plan 04-04 and the storage and read handlers belong to Plan 04-09.

## Task Commits

| Task | RED | GREEN |
|---|---|---|
| 1. Approve the clinical persistence boundary | User approval recorded above | Approval gate satisfied |
| 2. Registered-client anamnesis, print and addenda | `7b11c78` | `befed1e` |
| 3. Primary progress, dated pain and atomic attendance effects | `80b9d82`, `71f7134` | `7d1695e` |

## Verification

- Task 2 showed five expected RED failures for the missing clinical routes and migration. The GREEN tracer passed 63 focused tests and passed again after commit.
- Task 3 verified 39 OpenAPI assertions and generated-client drift before implementation. Six HTTP cases failed at the missing routes and the follow-up regression failed at the missing service behavior. The final focused suite passed 83 tests across clinical, HTTP, attendance and contract coverage.
- The full API suite passed 204 tests in 59 files. The disposable PostgreSQL migration, generated-client drift check, typecheck, build and Git whitespace check also passed.
- The coverage entries describe the Plan 04-03 API delivery. Global PHYSIO-03 and PHYSIO-04 await the remaining Phase 4 verification evidence.

## Deviations from Plan

- The clinical migration uses `0015_physiotherapy_clinical.sql`. Migration 0014 was already assigned to scoped attendance in Plan 04-02. The additive migration and its runner were verified in disposable PostgreSQL.
- A second RED regression verified that saving another observation preserves a corrected attendance status. Only the first pain observation for the occurrence can apply the attendance transition. Commit `71f7134` captures the regression and `7d1695e` implements it.

## Self-Check: PASSED

All 13 changed API files and this summary exist. All five API commits are reachable from the verified execution branch. The API worktree is clean, and the GSD phase index recognizes Plan 04-03 as complete.
