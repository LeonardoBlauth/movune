---
phase: 04-physiotherapy
plan: '06'
subsystem: web
tags: [physiotherapy, agenda, attendance, replacements, playwright, generated-client]
requires:
  - phase: 04-05
    provides: Exact immutable Physiotherapy API client, generated contracts and release evidence
provides:
  - Protected Physiotherapy booking, contextual registration, finite recurrence and ordinary rescheduling in Agenda
  - API-authorized attendance, absence preview, No-show justification, correction, consumption and reversal
  - Scoped occurrence and client attendance history and pending replacement decisions
affects: [04-10, 04-07]
actuals:
  tokens: 38354
  tasks: 3
  commits: 9
tech-stack:
  added: []
  patterns: [Generated client operations, Scoped React Query invalidation, Monotonic availability expiry, Accessible confirmation dialogs]
key-files:
  created:
    - ../movune-app-phase3/src/api/physiotherapy-client.ts
    - ../movune-app-phase3/src/components/physiotherapy/attendance-panel.tsx
    - ../movune-app-phase3/src/components/physiotherapy/eligibility-panel.tsx
    - ../movune-app-phase3/src/components/physiotherapy/physiotherapy-workspace.tsx
    - ../movune-app-phase3/src/components/physiotherapy/replacement-dialog.tsx
    - ../movune-app-phase3/src/physiotherapy/time-zone.ts
    - ../movune-app-phase3/test/physiotherapy.spec.ts
  modified:
    - ../movune-app-phase3/package.json
    - ../movune-app-phase3/pnpm-lock.yaml
    - ../movune-app-phase3/pnpm-workspace.yaml
    - ../movune-app-phase3/src/api/agenda-client.ts
    - ../movune-app-phase3/src/app-router.tsx
    - ../movune-app-phase3/src/components/agenda/agenda-workspace.tsx
    - ../movune-app-phase3/src/components/agenda/booking-dialog.tsx
    - ../movune-app-phase3/src/components/agenda/occurrence-history.tsx
    - ../movune-app-phase3/src/components/clients/clients-workspace.tsx
    - ../movune-app-phase3/test/support/signed-in-agenda.ts
key-decisions:
  - 'The Web anchors server-issued reschedule expiry at request dispatch and honors typed start and eligibility denials from the final write.'
  - 'A replacement draft opens the existing Agenda dialog with the scoped identifier returned by the generated draft operation.'
requirements-completed: [PHYSIO-01, PHYSIO-02, PHYSIO-03]
coverage:
  - id: D1
    description: Generated booking flows, eligibility blocks and ordinary reschedule cutoff
    requirement: PHYSIO-01
    verification:
      - kind: e2e
        ref: 'pnpm test -- physiotherapy.spec.ts agenda.spec.ts clients.spec.ts'
        status: pass
    human_judgment: false
  - id: D2
    description: Authorized replacement grant, linked booking, extension and removal
    requirement: PHYSIO-02
    verification:
      - kind: e2e
        ref: 'test/physiotherapy.spec.ts'
        status: pass
    human_judgment: false
  - id: D3
    description: Attendance, notice preview, shared No-show history, correction, explicit consumption and reversal
    requirement: PHYSIO-03
    verification:
      - kind: e2e
        ref: 'test/physiotherapy.spec.ts'
        status: pass
    human_judgment: false
duration: 29min
completed: 2026-11-20
status: complete
---

# Phase 4 Plan 06 — Physiotherapy Web Operations

**Agenda and registered-client workflows use the published Physiotherapy client for booking, attendance, replacement decisions and scoped histories.**

## Worktree and release preflight

- The clean App worktree was `../movune-app-phase3`. App `origin/dev` and the local Phase 3 baseline both pointed to `f094f1e9017c6453a13a2f55fccaa0c0ad2642d0`. The local execution branch `agent-phase4-physiotherapy-app` was created from that base and finished at `fd671083b4bf5b88b7f5e5efbd78e0b9833e40cf`.
- The API tag `api-client-v0.1.9-physiotherapy.0` and remote `dev` both resolved to `43437fca2b11011e0fc4db81175deb9d4036115c`. Ancestry was checked against `origin/dev` because the local API `dev` ref predates the release. The configured GitHub Packages registry returned `@leonardoblauth/movune-api-client@0.1.9-physiotherapy.0` and the SHA-512 integrity recorded in `04-05-RELEASE.json`.

## Accomplishments

- Agenda shows the API-resolved active offer, preserves booking drafts under typed denials and uses the generated single, joint and finite recurrence paths. Ordinary Physiotherapy remarcação expires with the API allowance even inside an open dialog.
- The occurrence drawer exposes the API's attendance actions, including confirmation intent, ordinary presence, absence with a preview of the actual notice, No-show with independent justification, correction, explicit consumption and authorized reversal. The registered-client detail shows the same scoped attendance history, including a justified No-show without a replacement.
- The replacement card shows API-returned cause, provenance, deadline and available actions. An authorized exception requires justification, and a separate explicit action opens its linked Agenda draft. Pending entitlement decisions support a confirmed removal and a manually selected extension.

## Task commits

| Task | RED | GREEN |
| --- | --- | --- |
| 1. Protected Agenda tracer | `4648a47` | `a5094ce` |
| 2. Replacement exceptions, linked drafts and reversal | `544760d` | `f1d87b5` |
| 3. Attendance, correction, consumption and pending replacement decisions | `b9b117b` | `bf8990c` |
| Agenda booking and cutoff follow-up | `7e80106` | `1a58366` |
| Confirmation contrast regression | Observed before correction | `fd67108` |

## Verification

- `pnpm run verify:frozen` passed with the exact package pin.
- `PLAYWRIGHT_PORT=4310 pnpm test -- physiotherapy.spec.ts agenda.spec.ts clients.spec.ts` passed all 30 Chromium tests using synthetic API responses. The checks cover scoped request payloads, failure recovery, canonical time-zone conversion, API denial races, role-derived controls, keyboard focus and Escape, and contrast on confirmation.
- `pnpm run typecheck` and `pnpm run build` passed.

## Deviations from plan

- [Rule 3] The exact published prerelease was added to the App's existing package-specific release-age exception so pnpm can reproduce the frozen install. The configured policy remains scoped to this package and version.
- [Rules 1 and 2] The implementation uses the protected route in `app-router.tsx`, reuses the Agenda history drawer, and extends the shared test session fixture for synthetic authorities. Additional checks closed a final-write overlap race and an API-denied reschedule race. The contrast regression exposed competing background styles, which were resolved using the established theme tokens.
- [Rule 3] The initial sandboxed browser run could start Vite but loopback access was blocked. The focused RED checks ran on available local ports outside that restriction, and the final checks used the planned port 4310.

## Follow-through

The completion metadata covers the 04-06 deliverables. Aggregate Physiotherapy requirements remain pending for the cancellation and clinical Web plans and phase verification. App commits are local on the execution branch.

## Self-Check: PASSED

Verified the summary, all 17 changed App files, all nine App commit objects and the clean execution worktree.
