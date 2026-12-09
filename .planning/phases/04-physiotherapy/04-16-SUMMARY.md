---
phase: 04-physiotherapy
plan: '16'
subsystem: Web unit and session isolation
tags: [physiotherapy, agenda, clients, session, authorization, tdd, playwright]
requires:
  - phase: 04-11
    provides: Verified protected Vite transport and HTTP behavior
  - phase: 04-12
    provides: Server-owned D-23 absence window and justification rule
  - phase: 04-15
    provides: Named effective units, guarded client operations and verified API client archive
provides:
  - A shared, named active unit with session- and revision-scoped Agenda and Clients workspaces
  - Scoped client registration, administrative detail, document reveal and shared-anamnesis controls
  - D-23 preview, justification and allowed-action revalidation in the attendance drawer
  - A replayable source patch and digest-verified candidate for the remaining local browser work
affects: [04-18, 04-17]
actuals:
  tokens: 34078
  tasks: 3
  commits: 0
tech-stack:
  added: []
  patterns: [Immutable dispatch scope, Serialized session-cookie writes, Unit-scoped query keys, Replayable disposable source patch]
key-files:
  created: []
  modified:
    - ../movune-app-phase3/src/session/session-provider.tsx
    - ../movune-app-phase3/src/app-router.tsx
    - ../movune-app-phase3/src/components/agenda/agenda-workspace.tsx
    - ../movune-app-phase3/src/api/clients-client.ts
    - ../movune-app-phase3/src/components/clients/clients-workspace.tsx
    - ../movune-app-phase3/src/components/physiotherapy/anamnesis-panel.tsx
    - ../movune-app-phase3/src/components/physiotherapy/attendance-panel.tsx
    - ../movune-app-phase3/src/components/physiotherapy/physiotherapy-workspace.tsx
    - ../movune-app-phase3/test/agenda.spec.ts
    - ../movune-app-phase3/test/clients.spec.ts
    - ../movune-app-phase3/test/physiotherapy.spec.ts
    - ../movune-app-phase3/test/support/signed-in-agenda.ts
    - ../movune-app-phase3/package.json
    - ../movune-app-phase3/pnpm-lock.yaml
key-decisions:
  - Scope protected query keys by session generation, unit revision, subject, organization and active unit. Keep credentials out of the key.
  - Clear local authority and cached protected results at session invalidation. Serialize request paths whose responses can change session cookies.
  - Treat the server's anamnesis and attendance action descriptors as the source of action availability.
requirements-completed: [PHYSIO-01, PHYSIO-02, PHYSIO-03, PHYSIO-04]
duration: approximately 25min resumed
completed: 2026-11-21
status: complete
---

# Phase 04 Plan 16 — Effective unit scope in the Web App

**Agenda and Clients use the named authorized unit. Unit changes and same-subject relogin isolate pending operations and cached data. Linked-unit anamnesis respects server actions, and the absence drawer requires a reason when the server says it is required.**

All implementation and test changes ran in the disposable App copy. Local package and lockfile overrides stayed there. The approved source patch contains twelve files. The durable App and API worktrees were clean at both the preflight and final checkpoint.

## Verification

| Check | Observed result |
|---|---|
| Candidate preflight | Both worktrees matched the recorded repository names, topic branches, exact heads and trees. Both Phase 3 and Phase 4 ancestor checks returned zero. The retained API source manifest, archive SHA-256, SHA-512 integrity, lock resolution and package bytes matched 04-15. The initial Vite build passed before the first Playwright or TypeScript check. |
| Task 1 RED | The first Agenda run showed missing selection and named unit states and a missing unavailable state. After correcting a test locator that matched a hidden option, the independent relogin RED showed an occurrence from the previous session while the new session's response was pending. |
| Task 1 GREEN and tracer | `pnpm run build`, `pnpm test -- agenda.spec.ts session-security.spec.ts` and `pnpm run typecheck` passed with 10 tests. The tracer rerun passed all eight Agenda tests, the build and typecheck. Final coverage also delayed a prior Agenda read through revocation, new login and new Agenda settlement, and exercised keyboard selection and narrow viewport positioning. |
| Task 2 RED | Six focused cases exposed use of the first unit after switching, unscoped client detail, and a late prior-session create disturbing the new Clients route. One scenario timed out when deferred initial dialog focus interfered with form entry. |
| Task 2 GREEN | The final combined run covered delayed A list/detail, review and create success and error through a unit change, same-subject relogin, a new B review, denied detail, scoped document reveal and shared B-linked anamnesis print. A concurrent-record response offered a refresh of the initiating unit. |
| Task 3 RED | Three tests reproduced post-end confirmation with a blank reason and missing allowed-action revalidation after preview or confirmation denial. The ordinary pre-end absence without a reason passed as a baseline. |
| Final frozen gate | `pnpm run verify:frozen`, then `pnpm test -- physiotherapy.spec.ts clients.spec.ts agenda.spec.ts session-security.spec.ts`, `pnpm run typecheck` and `pnpm run build` all passed. Chromium reported **66 passed**, zero skipped. The preview sent actual notice only, a confirmed post-end write included the trimmed reason, and typed denials refreshed the initiating occurrence's actions and removed the stale preview. |
| Handoff replay | Replayed the LF patch against independent copies of the twelve tracked base files using `git -c core.autocrlf=false apply --check --whitespace=error` and `git -c core.autocrlf=false apply --whitespace=error`. Every patched result matched the disposable source. Rehashed the exact archive after the frozen install and compared the installed manifest and six compiled files byte for byte. |

Execution used Node 24.20.0, pnpm 11.24.0 and a fresh Playwright Web server on loopback port 4346. Intercepted requests and fixtures used synthetic data. The Vite build reported its bundle-size warning. Several legacy tests made an unhandled initial Agenda request to the loopback proxy before installing their fixtures. Their assertions passed after the intended routes were in place.

## Retained execution inputs

| Field | Verified value |
|---|---|
| `PHASE04_API_DIR` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-api-phase3` |
| API branch, commit and tree | `agent-phase4-physiotherapy-api`, `bddd459e77ed5d1a64b54aefdfbdd915e81111ad`, `6410619b588ea223da7f7180d89275aad1decaf0` |
| API source manifest | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-client-d568e51baa6c41608d9c6787cf1deab4/api-source-manifest.txt` |
| API source manifest SHA-256 | `a1594244abed635309cf1a071337ca556996de4e84391f10d593ce311a574a2f` |
| Durable App path | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-app-phase3` |
| Durable App branch, commit and tree | `agent-phase4-physiotherapy-app`, `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e`, `cc03d58c353c001e1f599f1d810bb5f3367b3c0f` |
| `PHASE04_APP_DIR` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-app-0416` |
| App base source manifest | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-app-0416-evidence/app-base-source-manifest.txt` |
| App base source manifest SHA-256 | `f1f91299b9c211e88764d2d136fb1bbd681d2b0e5690394ac9e39a593bbcead2` |
| Approved App source diff | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-app-0416-evidence/04-16-approved-app-source.patch` |
| Approved App source diff SHA-256 | `4a47d5ff2f451b695a8c2b802b50bfa68867b14baa89295fb42b28fdb118a10b` |
| Execution manifest | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-app-0416-evidence/04-16-execution-manifest.json` |
| Execution manifest SHA-256 | `0f610e1517838f5914fa948d7342384eddce4f4cfdce30bd20291078f1f17d35` |
| `PHASE04_CLIENT_TGZ` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-client-d568e51baa6c41608d9c6787cf1deab4/leonardoblauth-movune-api-client-0.1.10-physiotherapy.0.tgz` |
| `PHASE04_CLIENT_SHA256` | `3eefdc1319d1ee9ca1e96c010ccf9191768731f504d9687c15836fcdb6f6c121` |
| Client SHA-512 integrity | `sha512-exoqODBDBjkSGetnoaWYIZAvC2tRsbHNykJVRA4Bh/dwXJiEP9Rp5tOZUAWvKBEt5fMCXnGPDSnlGFEiYshYqQ==` |
| Installed package | `@leonardoblauth/movune-api-client@0.1.10-physiotherapy.0` |

The disposable source derives from App `7b7bf67`, which includes the approved 04-11 proxy changes. The execution manifest lists all approved source paths, base and executed file hashes, the two local dependency override hashes, and per-file installed client hashes. The approved patch leaves out both local dependency overrides. The disposable copy excludes dotenv and registry configuration files.

## Execution adjustments

- **Rule 1, replacement refresh.** After the Agenda query key changed, the existing replacement completion refreshed the operational record but missed the new Agenda key. The scoped workspace refresh now updates the matching Agenda list when called by that existing replacement path. The end-to-end replacement browser regression passed.
- **Rule 1, registration focus.** Initial dialog focus moved during form entry in a Chromium run. It now applies on mount before interaction. Browser runs also account for development Strict Mode's cancelled and reissued list reads, and check that the settled prior write adds zero reads to the current list.
- **Rule 3, Windows pnpm store.** The sandboxed pnpm automatic dependency check could not create a project symlink. The checks used the reviewed host execution path, the existing Chromium installation and the verified frozen lockfile.
- The source tasks used the disposable patch and manifest as their durable replay record. No source or dependency commit was created on the durable App branch.

## Remaining gates

04-18 uses these exact disposable paths and records cumulative leaf and callback regressions. 04-17 owns the integrated Chromium and API gate and later durable source and registry pin promotion. Registry publication and phase sign-off remain pending.

## Self-Check: PASSED

Verified all twelve approved source paths, both disposable dependency files, patch replay, package evidence and clean durable worktrees. Scanned changed source for implementation stubs and the focused tests for skipped cases. No plan-blocking stub or unrun verification command remains.
