---
phase: 04-physiotherapy
plan: "01"
subsystem: agenda-api
tags: [physiotherapy, agenda, openapi, generated-client, timezone, tdd]
requires:
  - phase: 03-shared-agenda
    provides: Integrated guarded Agenda routes and the generated API client
provides:
  - Verified Agenda scheduling, eligibility and rescheduling transport contract
  - Explicit approval of scoped Physiotherapy persistence and immutable provenance
affects: [04-08, 04-02, 04-03, 04-05, 04-06, 04-10]
actuals:
  tokens: 15964
  tasks: 2
  commits: 3
tech-stack:
  added: []
  patterns: [OpenAPI-first validation, server-derived eligibility, expiring availability snapshot]
key-files:
  created:
    - ../movune-api-phase3/test/physiotherapy-contract.test.mjs
  modified:
    - ../movune-api-phase3/openapi/openapi.yaml
    - ../movune-api-phase3/packages/api-client/src/types.ts
    - docs/product/product-overview.md
    - docs/product/core-flows.md
    - docs/product/operational-flows.md
    - docs/product/interface-architecture.md
key-decisions:
  - "Approved unit-scoped Physiotherapy eligibility, immutable offer and standalone provenance, and separate append-only operational and clinical facts."
patterns-established:
  - "Agenda owns timing and delegates Physiotherapy eligibility to the server within the same final decision."
  - "The typed booking context uses an exploded form subject serialized as flat query keys."
requirements-completed: [PHYSIO-01, PHYSIO-02]
coverage:
  - id: D1
    description: Scoped Agenda eligibility and pre-start rescheduling contract with matching generated operations
    requirement: PHYSIO-01
    verification:
      - kind: unit
        ref: ../movune-api-phase3/test/physiotherapy-contract.test.mjs
        status: pass
    human_judgment: false
  - id: D2
    description: Typed frequency and credit outcomes through existing Agenda entry points
    requirement: PHYSIO-02
    verification:
      - kind: unit
        ref: ../movune-api-phase3/test/physiotherapy-contract.test.mjs
        status: pass
    human_judgment: false
  - id: D3
    description: Approved unit-scoped eligibility persistence and clinical boundaries
    verification:
      - kind: manual_procedural
        ref: "Explicit user approval recorded in Checkpoint Decision"
        status: pass
    human_judgment: false
duration: 18min
completed: 2026-11-18
status: complete
---

# Phase 4 Plan 01: Physiotherapy Agenda Contract Summary

**The shared Agenda contract now describes scoped eligibility, unit-local scheduling context and pre-start rescheduling, with explicit approval of the persistence boundary.**

## Worktree Preflight

| Repository | Worktree | Verified Phase 3 `dev` base | Execution branch |
|---|---|---|---|
| `LeonardoBlauth/movune-api` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-api-phase3` | `ee6c9a5b25c176176dac9e9e0fbf847464dd64e9` | `agent-phase4-physiotherapy-api` |
| `LeonardoBlauth/movune-app` | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-app-phase3` | `f094f1e9017c6453a13a2f55fccaa0c0ad2642d0` | `dev` |

Both ancestry checks exited zero before implementation. The API worktree was clean before execution and after Task 2 verification.

## Accomplishments

- Defined the private, bearer-protected `GET /agenda/physiotherapy-context` read for a persisted occurrence, a booking for an existing client or a new-client draft. It specifies a canonical IANA unit zone, a sole active offer summary or typed absence, and typed overlap with a safe explanation.
- Extended single create, contextual confirmation, recurrence preview and confirmation, ordinary rescheduling and the occurrence list. The contract preserves generic Agenda shapes, requires explicit specialty intent when booking, and exposes typed eligibility blocks and pre-start availability. An allowed snapshot expires at the occurrence start. Ordinary rescheduling has a typed denial at or after that instant.
- Aligned D-17, D-20 and D-22 across [Product Overview](../../../docs/product/product-overview.md), [Core Flows](../../../docs/product/core-flows.md), [Operational Flows](../../../docs/product/operational-flows.md) and [Interface Architecture](../../../docs/product/interface-architecture.md). Client-origin absence and no-show policies and Finance rules retain their existing scope.

## Checkpoint Decision

The user explicitly approved the Task 2 checkpoint with “Approve persisted Physiotherapy eligibility and clinical boundaries.” The approval covers D-03, D-05, D-07, D-08, D-10–D-12, D-17, D-20 and D-22.

- Eligibility is scoped to effective organization, unit, client and canonical modality. The immutable eligibility version retains its modality, validity and frequency or credits. The immutable offer-chain identity supports the server's same-scope effective-successor read. Standalone origin is authorized explicitly, persisted on the occurrence link and retained by its replacement entitlement.
- A clinic or responsible-professional cancellation of an offer-backed occurrence grants D-17 replacement provenance. Its deadline is absent while the original offer or an effective same-chain renewal is active. For an unrenewed lapse, the deadline is one calendar month after offer expiry in the unit time zone. A qualifying standalone cancellation grants a separate D-22 entitlement whose deadline is exactly one calendar month after the effective cancellation in that zone. Final confirmation denies at or after the applicable cutoff, including an already open draft.
- Final decisions use effective consequence facts and the unit clock. Booking allocation, attendance, consumption, replacement and corrections retain separate history and audit evidence. Administrative consumption reversal appends a justified fact through seven calendar days after the scheduled end and keeps the original consumption. The responsible professional or creator has the separate attendance-correction window through the scheduled end. Administrative attendance correction has its own seven-calendar-day window and retains actor, time, prior value and justification.
- Plan 04-03 owns the separate clinical migration. Clinical reads and writes require explicit effective clinical permission and organization, unit and client scope. Anamnesis, progress and dated 0–10 pain records preserve their original values through append-only addenda and historical snapshots. Phase 6 owns catalog, assignment, renewal, pricing, instalments, payments and payment reversals. D-19 defers recovery after an allocation or credit block.

## Task Commits

| Task | Repository | Commit | Verification |
|---|---|---|---|
| 1 RED | API | `c7dc745` | 15 expected failures on the missing contract |
| 1 GREEN | API | `3a7e6e8` | Client generation, 15 focused tests, drift check and repeat tracer verification passed |
| 2 | Planning and product documentation | `4e5ced8` | All four sources reviewed against the approval, API worktree status clean |

## Verification

- The prescribed `api-client:generate`, `test -- physiotherapy-contract` and `api-client:check` sequence passed twice, including after the GREEN commit. Nine existing Agenda, Foundation and Clients contract tests and the API `typecheck` also passed.
- The Windows TypeScript fixture path was normalized during RED so the observed failure came from the missing generated operation and availability types.
- PHYSIO-01 and PHYSIO-02 evidence here covers the transport slice. Both remain pending in the global requirements ledger until the later waves deliver the end-to-end behavior. Plan 04-08 owns guarded HTTP, persistence, transaction and clock-boundary verification.

## Deviations from Plan

The plan was executed within its two-task scope. The four normative sources already distinguished the expiry origins. Task 2 clarified effective same-chain renewal and confirmation at the cutoff in the relevant passages.

The existing state file lacked the labeled plan and progress fields required by the GSD state handlers. The fields were restored so the position and progress could be recorded through the SDK.

## Self-Check: PASSED

All seven deliverable files and this summary exist. The two API task commits and the product documentation commit are reachable from their execution branches. The API worktree is clean.
