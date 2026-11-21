---
phase: 04-physiotherapy
plan: '14'
subsystem: physiotherapy clinical access
tags: [physiotherapy, anamnesis, authorization, audit, tdd]
requires:
  - phase: 04-13
    provides: Verified private signed PDF uploads with structural admission
provides:
  - Shared clinical anamnesis and filled print in authorized linked units
  - Server-derived anamnesis actions scoped to the selected unit and record state
  - Private PDF reads that retain original object binding and audit the viewing unit
affects: [04-15, 04-16, 04-17]
actuals:
  tokens: 7677
  tasks: 2
  commits: 4
tech-stack:
  added: []
  patterns: [Selected-unit authorization before organization and client lookup, Composite storage provenance joins, Real HTTP tests with isolated storage]
key-files:
  created: []
  modified:
    - ../movune-api-phase3/openapi/openapi.yaml
    - ../movune-api-phase3/packages/api-client/src/types.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.repository.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.service.ts
    - ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
key-decisions:
  - Authorized reads of the shared anamnesis use the selected unit for access and audit and the original unit for clinical and storage provenance.
  - The action descriptors reflect record state and configured document storage. An existing baseline removes the baseline creation action.
requirements-completed: [PHYSIO-04]
coverage:
  - id: D1
    description: A clinician in either linked unit can retrieve the same one-per-client anamnesis, addenda and filled print. Both units see the winner after concurrent creation and unit-specific mutations remain guarded.
    requirement: PHYSIO-04
    verification:
      - kind: integration
        ref: pnpm test -- physiotherapy-http physiotherapy-clinical physiotherapy-contract
        status: pass
    human_judgment: false
  - id: D2
    description: Authorized linked units receive five-minute private PDF grants for both signed modes with canonical binding, selected-unit audit and denial checks.
    requirement: PHYSIO-04
    verification:
      - kind: integration
        ref: pnpm test -- physiotherapy-http physiotherapy-clinical physiotherapy-storage
        status: pass
    human_judgment: false
duration: 10min
completed: 2026-11-20
status: complete
---

# Phase 04 Plan 14 — Shared anamnesis in authorized linked units

**An authorized clinician can view and print the shared initial Physiotherapy anamnesis and open its private signed PDF from a linked unit. Corrections, attachments and baseline creation stay in the unit that created the record.**

## Execution worktrees

Preflight verified both clean topic worktrees and their Phase 3 and Phase 4 ancestors. It also confirmed Node 24.20.0, pnpm 11.24.0, Docker Engine 29.9.3, loopback binding and Chromium 158.0.8127.18. API tests used disposable migrated PostgreSQL, synthetic accounts and isolated storage.

| Repository | Worktree | Branch | Phase 3 ancestor | Phase 4 ancestor | Starting HEAD | Verified HEAD |
|---|---|---|---|---|---|---|
| API | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-api-phase3` | `agent-phase4-physiotherapy-api` | `ee6c9a5` | `55d908744669562f3bd06828492fb2b519632b2d` | `156609c1675b4c068edfd4ec2b057483610d1892` | `58fa6b118377d04d90427bc0a78a046dde58399a` |
| App | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-app-phase3` | `agent-phase4-physiotherapy-app` | `f094f1e` | `97feaa7f4c5a0fe1a81f9ae6b4eead6ad45257ea` | `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e` | `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e` |

API tree `5da6d35299671430b17d04e8aed6d338e3c8fbe0`.

## Task commits

| Task | RED | GREEN |
|---|---|---|
| 1. Resolve the shared anamnesis and filled print | `7ee80fc` | `3d64440` |
| 2. Authorize private reads from another linked unit | `7bda246` | `58fa6b1` |

## Verification

| Check | Observed result |
|---|---|
| `pnpm test -- physiotherapy-http -t 'different linked unit'` | Task 1 RED returned `anamnesis: null` in the linked unit while the record and addendum existed. The pre-change HTTP suite also showed the missing action array. |
| `pnpm run api-client:generate && pnpm test -- physiotherapy-http physiotherapy-clinical physiotherapy-contract && pnpm run api-client:check` | Task 1 GREEN and the committed tracer rerun passed all 118 tests. |
| `pnpm test -- physiotherapy-http physiotherapy-clinical physiotherapy-storage` | Task 2 RED recorded 409 for both authorized linked-unit PDF modes and 200 for a noncanonical key, with 75 other tests passing. GREEN passed all 78 tests. |
| `pnpm test` | 294 tests across 61 files passed on the final API commit. |
| `pnpm run typecheck`, `pnpm run build`, `pnpm run api-client:check`, `git diff --check 156609c..HEAD` | Passed. Migrations, the package manifest and the lockfile matched the starting commit. |

## Clinical and storage boundaries

- The API requires active membership, effective clinical permission, the Physiotherapy capability and a client link in the requested unit. The scoped read then finds the organization and client's unique original and follows its composite relationships for addenda and signature state. The response keeps the selected unit. Progress and pain history still use that unit.
- The server supplies the additive `anamnesisActions` array. Signed actions depend on configured storage and record state. Cross-unit duplicate creation returns the existing typed conflict, and attempts to attach, add an addendum or create a pain baseline from the viewing unit are denied.
- Private access derives the canonical key from the original unit, client, record and joined upload attempt. A mismatched key prevents signing. Successful reads audit the viewing unit before access issuance. Tests observed fresh 300-second access and private no-store responses and confirmed that denied scopes never call the signer. Uploads use their original unit and recheck authorization during finalization.

## Remaining gates

Plan 04-15 versions the generated client before Web adoption in 04-16. The integrated Chromium gate in 04-17 and aggregate PHYSIO-04 sign-off remain pending. Storage verification used the existing S3 adapter tests and isolated storage without a live AWS request.

## Deviations from plan

None. The audit test projection now includes the unit, and existing denied-upload assertions verify that unit explicitly.

## Self-Check: PASSED

All five changed API paths and all four task commits were confirmed. The API worktree was clean and the committed diff passed the whitespace check.
