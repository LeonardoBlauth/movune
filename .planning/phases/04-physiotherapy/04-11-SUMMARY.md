---
phase: 04-physiotherapy
plan: '11'
subsystem: protected browser transport
tags: [cors, vite, agenda, physiotherapy, regression]
requires:
  - phase: 04-07
    provides: Protected Physiotherapy clinical requests through the generated API client
provides:
  - Exact-origin credentialed bearer preflight for protected Agenda and Physiotherapy routes
  - Loopback Vite proxy for protected API subpaths with the Agenda and Clientes SPA entries preserved
affects: [04-17]
actuals:
  tokens: 3335
  tasks: 2
  commits: 4
tech-stack:
  added: []
  patterns: [Live HTTP preflight test, Isolated Vite upstream test]
key-files:
  created:
    - ../movune-app-phase3/test/support/vite-api-proxy.test.mjs
  modified:
    - ../movune-api-phase3/src/app.factory.ts
    - ../movune-api-phase3/test/session-http.integration.test.ts
    - ../movune-app-phase3/vite.config.ts
    - ../movune-app-phase3/playwright.config.ts
    - ../movune-app-phase3/README.md
key-decisions:
  - The API returns credentialed CORS headers only when the request origin exactly matches the configured Web origin.
  - The Vite development upstream override accepts HTTP origins on 127.0.0.1 or ::1 and defaults to 127.0.0.1:3000.
requirements-completed: [PHYSIO-01, PHYSIO-02, PHYSIO-03, PHYSIO-04]
duration: 7min
completed: 2026-11-20
status: complete
---

# Phase 04 Plan 11: Protected browser transport summary

**Agenda and Physiotherapy bearer requests pass exact-origin API preflight and the Vite development proxy. Direct `/agenda` and `/clientes` navigation returns the SPA shell.**

## Performance

- **Duration** 7 minutes
- **Started** 2026-11-20T21:56:22-03:00
- **Completed** 2026-11-20T22:03:21-03:00
- **Tasks** 2
- **Implementation, tests, and setup files** 6

## Execution worktrees

Both worktrees were clean at entry and have the recorded Phase 3 `dev` and Phase 4 topic ancestry. Verified Node 24.20.0, pnpm 11.24.0, loopback ports, a headless Chromium 158.0.8127.18 launch, and Docker Engine 29.9.3. Session regressions ran against a fresh migrated PostgreSQL container. The bearer preflight and Vite cases used synthetic data and ephemeral loopback ports.

| Repository | Absolute worktree | Topic branch | Phase 3 ancestor | Starting commit | Verified head |
|---|---|---|---|---|---|
| `LeonardoBlauth/movune-api` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-api-phase3` | `agent-phase4-physiotherapy-api` | `ee6c9a5` | `55d908744669562f3bd06828492fb2b519632b2d` | `0b1f7a070010d4b0583d72aa41924e540f656ed2` |
| `LeonardoBlauth/movune-app` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-app-phase3` | `agent-phase4-physiotherapy-app` | `f094f1e` | `97feaa7f4c5a0fe1a81f9ae6b4eead6ad45257ea` | `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e` |

## Task commits

| Task | RED commit | GREEN commit |
|---|---|---|
| 1. Allow the configured Web origin to send bearer requests | API `250e95d` | API `0b1f7a0` |
| 2. Forward specialty API paths while retaining SPA entry routes | App `965863a` | App `7b7bf67` |

## Verification

| Gate | RED | GREEN |
|---|---|---|
| API `pnpm test -- session-http --reporter=verbose` | Three failures and four passes. The Agenda JSON and Physiotherapy PDF preflights omitted `Authorization`. The unconfigured-origin response still included the configured origin header. | Seven passed with zero skips. Both configured-origin preflights included `Authorization`, `Content-Type`, and `x-movune-csrf`, with only `GET` and `POST` allowed. The near-match origin received no CORS grant. The missing bearer and missing CSRF checks returned 401. The committed tracer rerun also passed all seven. |
| App `pnpm exec node --test test/support/vite-api-proxy.test.mjs` | Seven failures and two passes. The Agenda API read returned SPA HTML, the PDF request returned 404, and the existing proxy entries still used the default upstream. Both SPA entries returned HTML. | Nine passed with zero skips. The loopback upstream observed unchanged path, query, method, synthetic Authorization, and PDF bytes as applicable. Four existing proxy routes worked, both SPA entries returned HTML, and a non-loopback override was rejected during config resolution. The committed rerun also passed all nine. |
| API and App `pnpm run typecheck` | | Both passed. |
| App `pnpm run build` | | Passed with the bundle size warning for a chunk over 500 kB. The build also succeeded with an invalid development override in its environment. |
| App `pnpm exec playwright test --list` | | Listed 61 cases across eight Playwright files. |

## Deviations from plan

- **Task 1, Rule 2.** Fastify CORS 11.2.0 emits the configured string origin and credentials headers even for an unmatched request. An exact-equality callback disables those headers for unmatched origins. The RED denial test captured the previous behavior.
- **Task 2, Rule 3.** Playwright's default matcher includes `.test.mjs`. The App config excludes the Node-only proxy suite by filename, and the App README documents the changed development configuration.

## Remaining gate

Plan 04-17 still requires real Chromium login and guarded navigation against the real API in CORS and proxy modes. The local transport tests cover the Phase 4 requirements referenced here. The global requirements ledger remains pending phase verification.

## Self-Check: PASSED

The focused verification commands passed, each listed file and commit was confirmed in its assigned worktree, and both topic worktrees were clean after the GREEN commits.
