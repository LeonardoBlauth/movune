---
phase: 04-physiotherapy
plan: '10'
subsystem: web
tags: [agenda, physiotherapy, cancellation, replacements, playwright, generated-client]
requires:
  - phase: 04-06
    provides: Protected Agenda drawer, exact API client and scoped replacement cards and drafts
provides:
  - Agenda cancellation with explicit cause, reason and scope for Physiotherapy
  - Standalone and offer-backed replacement history with API-provided deadlines in the unit time zone
  - Linked booking feedback that preserves the draft on expiry, conflict or permission denial
affects: [04-07, phase-04-verification]
actuals:
  tokens: 10632
  tasks: 2
  commits: 6
tech-stack:
  added: []
  patterns: [Generated cancellation request and result, Scoped query refresh after writes, Shared replacement card]
key-files:
  created: []
  modified:
    - ../movune-app-phase3/src/api/agenda-client.ts
    - ../movune-app-phase3/src/components/agenda/agenda-workspace.tsx
    - ../movune-app-phase3/src/components/agenda/occurrence-history.tsx
    - ../movune-app-phase3/src/components/physiotherapy/replacement-dialog.tsx
    - ../movune-app-phase3/test/physiotherapy.spec.ts
key-decisions:
  - 'The cancellation result identifies affected appointments for refresh. The refreshed operational context supplies the effective replacement and canonical time zone.'
requirements-completed: [PHYSIO-01, PHYSIO-02, PHYSIO-03]
coverage:
  - id: D1
    description: Scoped cancellation, slot release, cancellation history and generic Agenda compatibility
    requirement: PHYSIO-01
    verification:
      - kind: e2e
        ref: 'test/physiotherapy.spec.ts and test/agenda.spec.ts'
        status: pass
    human_judgment: false
  - id: D2
    description: Pending replacement draft, final confirmation, and retained draft on conflict, permission denial or expiry
    requirement: PHYSIO-02
    verification:
      - kind: e2e
        ref: 'test/physiotherapy.spec.ts#lapsed offer cancellation shows its grace deadline and preserves the draft on final denials'
        status: pass
      - kind: e2e
        ref: 'test/physiotherapy.spec.ts#the confirmed linked Agenda write is what marks the offer replacement used'
        status: pass
    human_judgment: false
  - id: D3
    description: D-17, D-20 and D-22 cancellation cause, provenance, effective deadline and continued access from registered-client context
    requirement: PHYSIO-03
    verification:
      - kind: e2e
        ref: 'test/physiotherapy.spec.ts'
        status: pass
    human_judgment: false
duration: 14min
completed: 2026-11-20
status: complete
---

# Phase 4 Plan 10 — Physiotherapy Cancellation Summary

**The protected Agenda drawer records cancellation, releases the slot and shows the API-authorized replacement in the drawer and registered-client context.**

## Worktree and client preflight

The App worktree `../movune-app-phase3` was clean on `agent-phase4-physiotherapy-app` at `fd671083b4bf5b88b7f5e5efbd78e0b9833e40cf`, with `f094f1e9017c6453a13a2f55fccaa0c0ad2642d0` verified as both the integrated Phase 3 ancestor and `origin/dev`. The installed generated client and App manifest matched the approved `@leonardoblauth/movune-api-client@0.1.9-physiotherapy.0` pin. The App worktree finished at `a1c228ecaeffaa277f7c4b4c42f92eab2186bd78`.

## Accomplishments

- The protected cancellation dialog sends the explicitly selected scope and attributed cause with the entered reason. It preserves the input and scheduled slot when the API denies the write. Closing the dialog sends no cancellation.
- The drawer keeps the selected Physiotherapy history available after the active Agenda refresh. The shared card renders the server-provided standalone origin, effective cancellation instant and deadline in the unit time zone. Offer-backed provenance remains visible with an open deadline during active continuity and a dated grace period after an unrenewed lapse. The generated contract exposes the origin category and effective deadline. The offer and renewal identifiers remain on the server.
- The existing linked draft opens on explicit request. The final Agenda write alone confirms the replacement. A denied write preserves the selected time, room and pending entitlement. Tests cover a qualifying clinic cancellation, responsible-professional attribution, a client-attributed cancellation without an entitlement, and refresh while older reads are in flight.

## Task commits

| Task | RED | GREEN |
| --- | --- | --- |
| 1. Standalone cancellation and linked replacement | `792f96e` | `15978c5` |
| 2. Offer-backed cancellation and final booking outcomes | `ce7bae9` | `279dab3` |
| Scoped refresh regression | `c56ca29` | `a1c228e` |

## Verification

- The standalone tracer gate passed all 29 Chromium tests in `physiotherapy.spec.ts` and `agenda.spec.ts` before offer-backed implementation.
- `PLAYWRIGHT_PORT=4310 pnpm test -- physiotherapy.spec.ts agenda.spec.ts clients.spec.ts` passed all 37 Chromium tests against synthetic API responses. Exact generated request bodies exclude offer, chain, expiry and authority fields. Tests cover keyboard dismissal and focus, unit time-zone rendering, the pending entitlement and final confirmation outcomes.
- `pnpm run typecheck`, `pnpm run build` and `git diff --check` passed.

## Deviations from plan

- [Rule 2] Extended the existing shared replacement card in `replacement-dialog.tsx` so one presentation covers the drawer and registered-client context. The existing `BookingDialog` already retained drafts and presented typed errors. The Agenda adapter now classifies the generated cancellation HTTP denials and the linked write's bare permission denial.
- [Rule 1] A RED test reproduced a stale operational read when cancellation completed before the initial drawer requests. Cancelling the affected scoped queries before invalidation ensures fresh reads after the write. Fixed in `a1c228e`.
- [Rule 3] Playwright's sandboxed loopback startup left Vite listening on port 4310. The RED run used port 4311. After confirming the original process identity and stopping it, the verification gates ran on port 4310.

## Follow-through

Plan 04-07 is the remaining Web plan. Aggregate Physiotherapy requirements await that plan and phase verification. App commits are local on the execution branch.

## Self-Check: PASSED

Verified the summary, all five changed App files, all six App commits in the execution branch ancestry and a clean App worktree.
