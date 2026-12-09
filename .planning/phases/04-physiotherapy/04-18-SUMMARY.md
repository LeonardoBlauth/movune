---
phase: 04-physiotherapy
plan: '18'
subsystem: Protected Web callbacks
tags: [physiotherapy, agenda, session, protected-scope, tdd, playwright]
requires:
  - phase: 04-16
    provides: Live protected scope, unit selection, session cleanup and the exact local client
provides:
  - Protected booking, cancellation, replacement and clinical continuations
  - Independent checks at the receiving workspaces and across asynchronous cache refresh
  - A cumulative replayed App source patch and manifest for integrated verification
affects: [04-17]
actuals:
  tokens: 27701
  tasks: 3
  commits: 0
tech-stack:
  added: []
  patterns: [Explicit dispatch snapshots, Independently guarded callbacks, Scoped cache refresh]
key-files:
  created: []
  modified:
    - ../movune-app-phase3/src/components/agenda/booking-dialog.tsx
    - ../movune-app-phase3/src/components/agenda/agenda-workspace.tsx
    - ../movune-app-phase3/src/components/agenda/occurrence-history.tsx
    - ../movune-app-phase3/src/components/physiotherapy/physiotherapy-workspace.tsx
    - ../movune-app-phase3/src/components/physiotherapy/replacement-dialog.tsx
    - ../movune-app-phase3/src/components/physiotherapy/clinical-record-panel.tsx
    - ../movune-app-phase3/test/agenda.spec.ts
    - ../movune-app-phase3/test/physiotherapy.spec.ts
    - ../movune-app-phase3/test/support/signed-in-agenda.ts
key-decisions:
  - Pass the original protected scope and record identity through completion and refresh callbacks.
  - Recheck the live scope after query cancellation and before invalidation.
  - Bind client and clinical history transport cancellation to the query signal supported by the existing API wrappers.
requirements-completed: [PHYSIO-01, PHYSIO-02, PHYSIO-03, PHYSIO-04]
duration: 31 min
completed: 2026-11-21
status: complete
---

# Phase 04 Plan 18 — Protected asynchronous operations

**Booking, cancellation, replacement and clinical work stay in the session and unit that started them. A switch to another unit or a same-subject relogin preserves the new drawer, focus, feedback and query state.**

Booking and history reads use the provider's generation, unit revision, subject, organization and unit tuple. The eligible-client and clinical history reads pass the query signal to their existing transports. Scheduling-context and occurrence-history transports use scoped query cancellation and check the captured scope before returning data or reporting an error. Agenda independently checks incoming booking and cancellation callbacks. The cancellation drawer and Agenda each recheck before invalidating after their respective cache cancellation. Replacement and clinical completions carry the initiating record and scope through feedback, focus and refresh. The client workspace checks incoming replacement feedback and refresh requests independently.

## Observed verification

| Check | Result |
|---|---|
| Read-only preflight | The durable App and API matched both recorded Phase 3 and Phase 4 ancestors, branches, heads, trees and manifests. The 04-16 patch and original file digests, candidate lock, package version, both archive digests and all seven installed files matched. |
| Baseline Agenda and cancellation | 20 regressions failed as expected and ten existing guard controls passed. Failures included stale read delivery, missing query scope, booking success and denial, cancellation delivery and the child history continuation. |
| Baseline specialty | 28 regressions failed as expected and ten controls passed. Failures included stale draft and replacement decision delivery, linked completion, receiving feedback, clinical history and progress, and post-cancellation refresh. |
| Isolated guard removal | 43 individual removals produced 92 observed RED cases. Every removal was exercised across both transitions with the other guards and 04-16 session cleanup enabled. The named ledger includes the leaf, receiving callback, focus, query-key and cache-batch cases. |
| Restored Chromium | 148 passed, including 82 cases tagged `protected scope`, with zero skipped or failed. `pnpm exec playwright test agenda.spec.ts physiotherapy.spec.ts clients.spec.ts session-security.spec.ts --reporter=json` ran on loopback port 4348. |
| Restored transport and build | Nine Vite proxy tests, `pnpm run typecheck` and `pnpm run build` passed. The build reported the existing bundle-size warning. |
| Replay and provenance | Replayed the LF patch against the approved Git blobs with `git apply --check --whitespace=error` and `git apply --whitespace=error`. Compared every resulting file byte for byte. Both durable worktrees remained clean and the candidate lock and install matched again after the tests. |

The controlled tests released the prior response or callback only after the successor UI settled. The receiver cases delayed a valid delivery beyond the leaf check. React Query cancellation was exercised both in the child exact history request and in the parent's concurrent cancellation batch. Fresh controls verified successor booking, pending-history cancellation, replacement and clinical writes. The test observer kept synthetic query keys and named effects in the intercepted Chromium runs.

## Retained execution inputs

| Field | Verified value |
|---|---|
| `PHASE04_APP_DIR` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-app-0416` |
| Durable App path | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-app-phase3` |
| Durable App branch, commit and tree | `agent-phase4-physiotherapy-app`, `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e`, `cc03d58c353c001e1f599f1d810bb5f3367b3c0f` |
| `PHASE04_API_DIR` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-api-phase3` |
| API branch, commit and tree | `agent-phase4-physiotherapy-api`, `bddd459e77ed5d1a64b54aefdfbdd915e81111ad`, `6410619b588ea223da7f7180d89275aad1decaf0` |
| API source manifest | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-client-d568e51baa6c41608d9c6787cf1deab4/api-source-manifest.txt` |
| API source manifest SHA-256 | `a1594244abed635309cf1a071337ca556996de4e84391f10d593ce311a574a2f` |
| App base source manifest | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-app-0416-evidence/app-base-source-manifest.txt` |
| App base source manifest SHA-256 | `f1f91299b9c211e88764d2d136fb1bbd681d2b0e5690394ac9e39a593bbcead2` |
| Cumulative App release manifest | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-app-0416-evidence/04-18-execution-manifest.json` |
| Cumulative App release manifest SHA-256 | `1451421e1c31dc4f058de410ed4de1cc8578e527c2aaa92a3449f361508fd3bc` |
| Cumulative App source diff | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-app-0416-evidence/04-18-approved-app-source.patch` |
| Cumulative App source diff SHA-256 | `d979cdb74cb26b6482f0daa6362b838374f7461a65b4a1bd02a02018832b4a7f` |
| `PHASE04_CLIENT_TGZ` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-client-d568e51baa6c41608d9c6787cf1deab4/leonardoblauth-movune-api-client-0.1.10-physiotherapy.0.tgz` |
| `PHASE04_CLIENT_SHA256` | `3eefdc1319d1ee9ca1e96c010ccf9191768731f504d9687c15836fcdb6f6c121` |
| Client SHA-512 integrity | `sha512-exoqODBDBjkSGetnoaWYIZAvC2tRsbHNykJVRA4Bh/dwXJiEP9Rp5tOZUAWvKBEt5fMCXnGPDSnlGFEiYshYqQ==` |
| Installed package | `@leonardoblauth/movune-api-client@0.1.10-physiotherapy.0` |

The manifest records sorted paths, status and per-path SHA-256 for 16 modified files plus four 04-11 files verified equal to the App base. The two candidate-only dependency files and installed archive members have their own provenance fields. The source patch contains neither dependency overrides nor runtime artifacts. The 04-16 source patch and manifest remain available as recorded in [04-16-SUMMARY.md](./04-16-SUMMARY.md).

| Evidence in `.tmp-phase04-app-0416-evidence` | SHA-256 |
|---|---|
| `04-18-single-guard-red.tsv`, mapping each removed guard to each named RED and the restored component hash | `af7605178b96ee78c9060433b2ce120295c2c6a1f64c7bf4860680308fc775ba` |
| `04-18-final-browser.json`, mapping the same scenario names to restored GREEN and reporting the existing suite results | `7b67f04e8f2f4e7112a27ab3d00dbb7df67c6e342d3e44f7706a1afc7af1b94a` |

## Execution adjustments

- **Rule 3, localhost and Vite observer.** The managed sandbox blocked local sockets. The approved host runs used dedicated loopback ports and fresh Vite servers for each mutation. URL-path matching kept the probes attached to the served modules. Four targeted cases were rerun after correcting effect coverage and the parser's classification of the observed assertion failures.
- The disposable App source work is recorded by the replayable patch. The planning repository records execution separately. The replay normalizes the approved source to LF. The mutation ledger hashes were verified to match the same component source with the pre-replay line endings.

## Remaining gates

04-17 owns real Chromium and API integration over CORS and the proxy, then durable App promotion after the separately authorized immutable client release. Global Physiotherapy sign-off remains pending.

## Self-Check: PASSED

Verified all approved paths and digests, restored the source after each mutation, replayed the cumulative patch and confirmed the candidate package bytes. The completed suite has no skipped tests and the changed code has no blocking stubs.
