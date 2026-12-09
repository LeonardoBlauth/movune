---
phase: 04-physiotherapy
plan: '07'
subsystem: web
tags: [physiotherapy, clinical-records, pain-history, private-pdf, playwright, generated-client]
requires:
  - phase: 04-05
    provides: Approved immutable Physiotherapy client 0.1.9-physiotherapy.0
  - phase: 04-06
    provides: Protected occurrence and registered-client contexts
  - phase: 04-10
    provides: Agenda cancellation and retained operational history at App commit a1c228e
provides:
  - Protected post-registration anamnesis, two print modes and private signed-copy access
  - Optional session progress, dated pain snapshots and immutable addenda
affects: [phase-04-verification]
actuals:
  tokens: 25148
  tasks: 3
  commits: 8
tech-stack:
  added: []
  patterns: [Scoped generated clinical operations, Ephemeral print preview, Explicit short-lived PDF navigation]
key-files:
  created:
    - ../movune-app-phase3/src/components/physiotherapy/anamnesis-panel.tsx
    - ../movune-app-phase3/src/components/physiotherapy/clinical-record-panel.tsx
    - ../movune-app-phase3/src/components/physiotherapy/pain-panel.tsx
  modified:
    - ../movune-app-phase3/src/api/physiotherapy-client.ts
    - ../movune-app-phase3/src/components/agenda/agenda-workspace.tsx
    - ../movune-app-phase3/src/components/clients/clients-workspace.tsx
    - ../movune-app-phase3/src/components/physiotherapy/physiotherapy-workspace.tsx
    - ../movune-app-phase3/src/styles/index.css
    - ../movune-app-phase3/test/physiotherapy.spec.ts
key-decisions:
  - 'The signed-in identity informs clinical control visibility. Successful scoped API reads supply every clinical view.'
  - 'A signed PDF is opened on request after checking the API expiry and HTTPS destination. The app discards temporary access data after navigation.'
  - 'Agenda displays clinical dates in the unit time zone. The registered-client clinical view uses the browser time zone because the clinical responses carry timestamps without a unit zone.'
requirements-completed: [PHYSIO-04]
coverage:
  - id: D1
    description: Scoped post-registration anamnesis, blank and filled print, and separately attributed corrections
    requirement: PHYSIO-04
    verification:
      - kind: e2e
        ref: 'test/physiotherapy.spec.ts#registers the client independently and prints authorized blank and saved initial anamnesis'
        status: pass
    human_judgment: false
  - id: D2
    description: Optional single session evolution, separate dated pain baseline and observations, immutable corrections, and independent attendance effects
    requirement: PHYSIO-04
    verification:
      - kind: e2e
        ref: 'test/physiotherapy.spec.ts#first linked pain can consume once, retry preserves one original, and a correction is separately attributed'
        status: pass
      - kind: e2e
        ref: 'test/physiotherapy.spec.ts#saves one optional session progress and appends a reasoned correction after a recoverable denial'
        status: pass
    human_judgment: false
  - id: D3
    description: Bounded signed-PDF upload, external record without transcription, scoped denial, expiry recovery and private read
    requirement: PHYSIO-04
    verification:
      - kind: e2e
        ref: 'test/physiotherapy.spec.ts#signed copies honor API upload validation and open only a fresh authorized HTTPS document'
        status: pass
      - kind: e2e
        ref: 'test/physiotherapy.spec.ts#records a single external signed anamnesis without transcribing the form'
        status: pass
    human_judgment: false
  - id: D4
    description: Phase-level clinical, privacy and accessibility sign-off with synthetic scenarios
    requirement: PHYSIO-04
    verification:
      - kind: manual_procedural
        ref: '04-VALIDATION.md#manual-judgment-boundaries'
        status: unknown
    human_judgment: true
    rationale: 'A qualified reviewer must assess clinical terminology and workflow adequacy. Assistive-technology output and the privacy owner review require phase-level judgment.'
duration: 27min
completed: 2026-11-20
status: complete
---

# Phase 4 Plan 07 — Protected Physiotherapy Clinical Web Summary

**Authorized clinicians can record and print the initial anamnesis after client registration, open handwritten signed copies privately, and preserve dated session evolution and pain history through addenda.**

## Worktree and client preflight

The App worktree `../movune-app-phase3` began clean on `agent-phase4-physiotherapy-app` at `a1c228ecaeffaa277f7c4b4c42f92eab2186bd78`. Its integrated Phase 3 baseline and `origin/dev` both resolved to `f094f1e9017c6453a13a2f55fccaa0c0ad2642d0`. The installed client, manifest and lockfile matched the exact `@leonardoblauth/movune-api-client@0.1.9-physiotherapy.0` approval and lockfile integrity in `04-05-RELEASE.json`. The App worktree finished at `97feaa7f4c5a0fe1a81f9ae6b4eead6ad45257ea`.

## Accomplishments

- The existing client page separates administrative registration from the clinical area. The fixed initial assessment uses authorized client prefill, makes clinical questions explicit, and offers separate blank and saved print views for a handwritten signature. The external PDF path records the signed assessment without transcription.
- The linked Agenda drawer shows optional evolution for the saved session date. Progress, anamnesis and pain corrections append justified, dated and attributed addenda while retaining the originals. Reception and administrative-only browser contexts receive no clinical actions or content.
- The pain area shows a dated 0–10 chart, a text alternative, and front and back snapshots with the selected region and extent. The authorized Movune assessment can supply a separate baseline. For an external assessment, the timeline starts with the first registered session. Existing attendance and applicable consumption feedback derive from the API response.
- Pending signature status remains visible until the API accepts the raw PDF and the refreshed record confirms attachment. Opening a signed copy requests fresh authorization, checks its expiry and navigates to the returned HTTPS URL with opener and referrer protections. Clinical view state is scoped to the authenticated session and active workspace.

## Task commits

| Task | RED | GREEN |
| --- | --- | --- |
| 1. Optional protected session progress | `8874fd5` | `6070c03` |
| 2. Registered-client anamnesis and printing | `c4bf615` | `e3a89d9` |
| 3. Pain history and private PDF access | `00dcdf2` | `c6ea9c2` |
| Enlarged-text regression found during visual review | `ee6ea45` | `97feaa7` |

## Verification

- Task 1 passed the 33-case Chromium tracer gate before expansion. Task 2 passed the 38-case Physiotherapy regression.
- `PLAYWRIGHT_PORT=4310 pnpm test -- physiotherapy.spec.ts` passed all 42 scenarios. The final combined run with `agenda.spec.ts` and `clients.spec.ts` passed all 50 Chromium cases after the reflow fix.
- `pnpm run verify:frozen`, `pnpm run typecheck`, `pnpm run build` and `git diff --check` passed. The production build emitted a nonblocking warning for the 536.75 kB minified main chunk.
- Reviewed the blank and filled print media visually with synthetic data, including the handwritten-signature area and exclusion of surrounding administrative content. Verified keyboard activation, Escape, focus return and reflow at 200% text size in a 390 px viewport. The signed-copy tests used a synthetic HTTPS destination and verified no opener or referrer.

## Deviations from plan

- [Rule 2] Added the dedicated pain panel and passed the existing Agenda occurrence state to the clinical workspace so that cancellation closes the new-entry actions while preserving authorized history.
- [Rule 1] Visual review found that the inherited `20rem` page floor expanded the layout past the mobile viewport after text enlargement. `97feaa7` keeps the equivalent 320 px floor independent of text size. The RED test checks the panel against the actual viewport.
- [Rule 3] The first sandboxed Vite startup left port 4310 occupied. The first RED run used 4311. After verifying and stopping that specific Vite process, the planned 4310 port was used for the verification gates.

## Phase verification still pending

Global Physiotherapy requirement sign-off remains pending. Phase-level review covers clinical adequacy, explicit privacy owner judgment and screen-reader output. This plan used synthetic data and local commits.

## Self-Check: PASSED

Verified the summary, all nine changed App files, all eight App commits in the execution branch ancestry, the final diff and the clean App worktree.
