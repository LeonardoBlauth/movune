---
phase: 04-physiotherapy
plan: '15'
subsystem: effective unit access and API client
tags: [physiotherapy, identity, authorization, audit, openapi, tdd]
requires:
  - phase: 04-11
    provides: Verified browser-to-API session transport
  - phase: 04-14
    provides: Scoped clinical actions and shared anamnesis reads
provides:
  - Effective unit display names with a one-to-one match to authorized unit IDs
  - Selected-unit client detail and document reveal with an audit in the selected unit
  - Verified local candidate for the exact generated client version
affects: [04-16, 04-17, 04-18]
actuals:
  tokens: 5884
  tasks: 3
  commits: 6
tech-stack:
  added: []
  patterns: [Single tenant-scoped unit projection, Shared clients.read scope check, Clean committed source and retained archive digests]
key-files:
  created: []
  modified:
    - ../movune-api-phase3/openapi/openapi.yaml
    - ../movune-api-phase3/packages/api-client/package.json
    - ../movune-api-phase3/packages/api-client/src/types.ts
    - ../movune-api-phase3/src/modules/access/effective-access.repository.ts
    - ../movune-api-phase3/src/modules/access/policy.ts
    - ../movune-api-phase3/src/modules/clients/clients.controller.ts
    - ../movune-api-phase3/test/ai-scheduling-client-release.test.mjs
    - ../movune-api-phase3/test/clients-http.integration.test.ts
    - ../movune-api-phase3/test/effective-access.integration.test.ts
    - ../movune-api-phase3/test/identity-context.integration.test.ts
key-decisions:
  - Derive both unit IDs and display names from one organization-scoped membership projection.
  - Use the retained 0.1.10-physiotherapy.0 archive for local Web verification and require byte-identical registry provenance for promotion.
requirements-completed: [PHYSIO-01, PHYSIO-02, PHYSIO-03, PHYSIO-04]
duration: 9min
completed: 2026-11-20
status: complete
---

# Phase 04 Plan 15 — Effective unit scope and verified API client candidate

**The guarded API exposes names for the active membership's units and validates selected-unit client detail and reveal. The generated client passes the full API gate and is available as a retained, digest-verified local archive.**

## Execution worktrees

Both topic worktrees were clean at preflight and their Phase 3 and Phase 4 ancestry checks returned zero. This plan used Node 24.20.0, pnpm 11.24.0 and Docker Engine 29.9.3. The API gate used disposable loopback PostgreSQL and synthetic fixtures.

| Repository | Absolute worktree | Repository | Branch | Phase 3 ancestor | Phase 4 ancestor | Starting HEAD |
|---|---|---|---|---|---|---|
| API | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-api-phase3` | `LeonardoBlauth/movune-api` | `agent-phase4-physiotherapy-api` | `ee6c9a5` | `55d908744669562f3bd06828492fb2b519632b2d` | `58fa6b118377d04d90427bc0a78a046dde58399a` |
| App | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-app-phase3` | `LeonardoBlauth/movune-app` | `agent-phase4-physiotherapy-app` | `f094f1e` | `97feaa7f4c5a0fe1a81f9ae6b4eead6ad45257ea` | `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e` |

## Task commits

| Task | Commits |
|---|---|
| 1. Guarded identity unit labels | RED `9c82854`, GREEN `e8ca99d` |
| 2. Selected-unit client detail and document reveal | RED `9986018`, GREEN `176bb62` |
| 3. Exact version and clean candidate | Version `c02a72a`, exact-version assertion `bddd459` |

## Verification

| Check | Observed result |
|---|---|
| `pnpm test -- identity-context effective-access physiotherapy-contract` | RED showed 2 failures and 51 passes. The real HTTP response lacked names and included an inconsistent foreign unit assignment in its IDs. GREEN and the committed tracer rerun passed 53 tests in 4 files. Tests cover two named assigned units and absent labels for unassigned, other-organization, revoked, ambiguous and unauthenticated scope. |
| `pnpm test -- clients-http physiotherapy-contract` | RED showed 1 failure and 49 passes. Invalid selected-unit requests returned 200, the detail response included an unauthorized unit link and the reveal audit used the other linked unit. GREEN passed 50 tests in 2 files. Required linkage, unassigned and other-organization units, malformed, empty and repeated parameters, legacy detail and reveal, scoped response links and exact-unit audit were exercised. Denied requests added zero reveal audit rows. |
| `pnpm run api-client:generate` and `pnpm run api-client:check` | Generation preceded both API changes. Both focused gates passed the drift check. |
| Full committed candidate chain | `pnpm run verify:frozen`, `pnpm test` (296 passed in 61 files, zero skipped), `pnpm run db:migrate:test` (disposable migrations 0000–0015), `pnpm run api-client:check`, `pnpm run typecheck`, `pnpm run build`, generated-client `build` and one generated-client `pack` passed in order. |
| Packed package and declaration checks | Verified the exact package name, version, exports, entry points, dependency and registry metadata. Each of the six compiled files matched the build byte for byte. Declarations include `accessibleUnits`, `anamnesisActions` and the D-23 `requiresJustification` flag. |

## Retained candidate

Both clean checkpoints returned empty `git status --porcelain=v1 --untracked-files=all`. Git index entries were tracked and had no assume-unchanged or skip-worktree flags. The manifest is the 187-entry raw LF stdout of `git -c core.quotePath=true ls-tree -r --full-tree HEAD`, containing the path, mode, object type and blob ID of every committed file. The post-pack manifest matched the saved manifest byte for byte.

| Field | Verified value |
|---|---|
| `PHASE04_API_DIR` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-api-phase3` |
| `candidateApiCommit` / `apiCommit` | `bddd459e77ed5d1a64b54aefdfbdd915e81111ad` |
| `apiTree` | `6410619b588ea223da7f7180d89275aad1decaf0` |
| `PHASE04_PACK_DIR` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-client-d568e51baa6c41608d9c6787cf1deab4` |
| Canonical API source manifest | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-client-d568e51baa6c41608d9c6787cf1deab4/api-source-manifest.txt` |
| `apiSourceManifestSha256` | `a1594244abed635309cf1a071337ca556996de4e84391f10d593ce311a574a2f` |
| Package / version | `@leonardoblauth/movune-api-client@0.1.10-physiotherapy.0` |
| Registry | `https://npm.pkg.github.com/` |
| `PHASE04_CLIENT_TGZ` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-client-d568e51baa6c41608d9c6787cf1deab4/leonardoblauth-movune-api-client-0.1.10-physiotherapy.0.tgz` |
| `packedSha256` | `3eefdc1319d1ee9ca1e96c010ccf9191768731f504d9687c15836fcdb6f6c121` |
| `packedSri` | `sha512-exoqODBDBjkSGetnoaWYIZAvC2tRsbHNykJVRA4Bh/dwXJiEP9Rp5tOZUAWvKBEt5fMCXnGPDSnlGFEiYshYqQ==` |
| Archive size | 21,662 bytes |

The pack directory also holds `api-source-checkpoint.json`, `packed-package.json` and `candidate-evidence.json`. A read-only `pnpm view` against the App's configured registry resolved the immutable `0.1.9-physiotherapy.0` with the integrity in [04-05-RELEASE.json](04-05-RELEASE.json). The same exact lookup reported no matching version for `0.1.10-physiotherapy.0` before allocation.

## Remaining gates

Registry publication is pending separate authorization. Local Web work can consume the retained archive after digest verification. Durable Web promotion and the aggregate Physiotherapy requirements await the real Chromium/API gate and published-byte verification.

Publication requires authority to push the verified API changes and open a PR into `dev`, followed by explicit merge approval after the user receives the direct PR link and final gate result. The approved `api-client-v0.1.10-physiotherapy.0` tag must bind to the verified source on `dev`. If the merge changes the commit ID, both IDs must be recorded and the full tree manifest must match. The current tag workflow rebuilds and publishes without comparing its packed digest to the candidate. Approval must cover a path that publishes the saved archive or checks archive SRI before upload and avoids a competing tag-triggered publication. Only matching downloaded bytes and registry integrity can create the immutable `04-15-RELEASE.json`.

## Deviations from plan

- The strict effective-access repository fixture gained a unit-name assertion to verify the added projection at its source.
- The first full gate passed 295 tests and stopped before packaging because the existing exact-version assertion still expected `0.1.9-physiotherapy.0`. Commit `bddd459` retained the exact-version assertion with the allocated version. The focused rerun passed all 48 tests, and the complete gate restarted on the updated clean commit.
- A sandboxed pnpm workspace refresh hit Windows symlink permissions. The reviewed frozen install and all checks succeeded with host access, with the lockfile unchanged.

## Self-Check: PASSED

Verified all ten changed API paths, all six task commits, the clean worktree and the committed diff whitespace check. Independently rehashed the source manifest and original tarball and confirmed both archive digests.
