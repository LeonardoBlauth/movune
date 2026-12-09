---
phase: 04-physiotherapy
plan: '19'
subsystem: Signed-anamnesis PDF structural admission
tags: [physiotherapy, pdf, private-storage, structural-validation, tdd]
requires:
  - phase: 04-13
    provides: Bounded xref/object-stream structural reader and private-upload side-effect controls
provides:
  - Typed PDF values retained through structural parsing
  - Strict Filter, DecodeParms and predictor validation before private-upload side effects
  - Parser and guarded HTTP regression coverage for both signed-PDF modes
affects: [04-20, 04-22, 04-23]
actuals:
  tasks: 2
  commits: 3
  commits_sha: [efb510a, 565ebea, 1712a7b]
completed: 2026-11-22
status: complete
---

# Phase 04 Plan 19 — Typed PDF stream metadata

The structural reader now preserves literal-string, hex-string, boolean and real token kinds instead of treating them as PDF null. Structural stream metadata accepts only the supported Filter and DecodeParms shapes. Predictor parameters are type- and range-checked even when `Predictor` is explicitly `1`, so malformed values cannot become ignored defaults.

## TDD evidence

1. Commit `efb510a` introduced RED coverage for malformed Filter and DecodeParms token shapes on both guarded signed-PDF routes.
2. Commit `565ebea` made the parser retain token kinds and share strict structural metadata validation.
3. The recovered Task 2 added RED cases for invalid predictor, Colors, Columns and BitsPerComponent values. Before the final change, the three invalid fields paired with `Predictor 1` were accepted; after commit `1712a7b`, all reject as typed `422 invalid-pdf`.

## Observed verification

| Check | Result |
| --- | --- |
| `pnpm test -- physiotherapy-pdf-structure` | Passed: 138 tests. |
| `pnpm test -- physiotherapy-pdf-structure physiotherapy-http physiotherapy-storage physiotherapy-contract` | Passed: 285 tests using disposable PostgreSQL and fake private storage. |
| `pnpm run typecheck` | Passed. |
| `pnpm run build` | Passed. |
| `git diff --check` | Passed before the final commit. |

The initial HTTP attempt could not reach the Docker Desktop pipe, so Testcontainers did not start. Docker was then confirmed accessible (`29.9.3`, Linux engine) and the complete focused gate passed. No migration, API contract, generated-client package, storage provider or persistent schema changed.

## Remaining handoff

Plan 04-20 can consume the typed parser regression baseline. Plan 04-22 extends the same bounded parser to Annex F layouts, and 04-23 must re-run the corrected API provenance and integration gates. The two pre-existing untracked browser harness files in the API worktree were intentionally not staged or changed.
