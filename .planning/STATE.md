---
gsd_state_version: 1.0
milestone: V1
current_phase: 4
current_phase_name: Physiotherapy
status: executing
stopped_at: Completed 04-18-PLAN.md
last_updated: "2026-11-21T14:48:52.214Z"
last_activity: 2026-11-21
state_head: 7b789e37bf0e347662823afba0dce36bba264574
progress:
  total_phases: 7
  completed_phases: 1
  total_plans: 60
  completed_plans: 48
  percent: 14
---

# Project State

## Project Reference

See: `.planning/PROJECT.md` (updated 2026-11-09)

**Core value:** Permitir o ciclo diário de atendimento com poucos passos, contexto claro e histórico preservado.
**Current focus:** Verify Phase 4 Physiotherapy against the integrated API and App evidence.

## Current Position

Phase: 4 of 7 (Physiotherapy)
Plan: 17 of 18 in current phase
Status: Ready to execute
Last activity: 2026-11-21

Progress: [█░░░░░░░░░] 14% (1 of 7 phases verified). Phase 4 has 17 of 18 plans executed.

- Observed implementation evidence covers the secure API/Web foundation and the administrative client foundation.
- Phase 2 requirements were reconciled on 2026-11-15 from observed API and Web validation.
- Phase 3 is verified complete: CLIENT-02 and AGENDA-01 through AGENDA-05 are delivered on integrated API/Web `dev` commits, with immutable generated-client releases.
- Phase 4 Plan 04-01 completed the contract slice and recorded explicit approval of the persistence boundary. A formal audit of imported plan artifacts remains pending before claiming aggregate delivery.
- Phase 4 Plan 04-08 verified the additive migration and guarded scheduling flows. PHYSIO-01 and PHYSIO-02 remain pending in the global requirements ledger for the remaining browser and operational checks.
- Phase 4 Plan 04-02 verified guarded attendance, atomic replacement booking and cancellation, and administrative reversal. The global Physiotherapy requirements still await the remaining integration and Web evidence.
- Phase 4 Plan 04-03 verified clinical access, initial anamnesis and printing, immutable progress and pain history, and atomic attendance and consumption effects with migration 0015.
- Phase 4 Plan 04-04 verified the signed-PDF contract and generated client, documented private storage configuration, and recorded approval for both exact AWS SDK releases.
- Phase 4 Plan 04-09 verified bounded S3 uploads, singleton external creation, and audited five-minute private reads with isolated storage.
- Phase 4 Plan 04-05 verified the integrated API contract and published `0.1.9-physiotherapy.0`. The exact version resolved from the Web repository's configured registry and is recorded in `04-05-RELEASE.json`.
- Phase 4 Plan 04-06 verified the Web pin, protected scheduling, attendance, scoped history and replacement decisions on `agent-phase4-physiotherapy-app`. The frozen install, typecheck, build and 30 Chromium tests passed. Aggregate requirements still await the remaining Web plans and phase verification.
- Phase 4 Plan 04-10 verified protected Agenda cancellation, API-derived offer and standalone replacement deadlines, and final linked booking on `agent-phase4-physiotherapy-app` at `a1c228e`. Typecheck, build and 37 Chromium tests passed.
- Phase 4 Plan 04-07 verified protected anamnesis, printing, immutable evolution and pain history, and private signed PDFs on `agent-phase4-physiotherapy-app` at `97feaa7`. The frozen install, typecheck, build and 50 Chromium regression cases passed. Synthetic review covered keyboard navigation, print layouts and reflow at 200% text size.
- Phase 4 Plan 04-11 verified exact-origin bearer preflight and the local Vite proxy on API `0b1f7a0` and App `7b7bf67`. Seven API session and nine Vite proxy tests passed.
- Phase 4 Plan 04-12 verified the D-23 first-absence window on API `9ab0b50`, including post-end administrator scope, justification, local cutoff, actual notice and formal correction. All 241 API tests passed.
- Phase 4 Plan 04-13 verified structural PDF admission on both private upload routes on API `156609c`, including the exact byte limit and zero upload side effects for malformed inputs. All 289 API tests passed.
- Phase 4 Plan 04-14 verified the shared anamnesis, filled print and private signed PDFs across authorized linked units on API `58fa6b1`. All 294 API tests passed.
- Phase 4 Plan 04-15 verified effective unit display names and selected-unit client detail and document reveal. All 296 API tests passed on `bddd459`, and the retained `0.1.10-physiotherapy.0` candidate and its digests are recorded in `04-15-SUMMARY.md`. Registry publication remains pending authorization.
- Phase 4 Plan 04-16 verified named unit selection, protected session and registration isolation, scoped shared anamnesis, and the attendance drawer's D-23 reason requirement. The disposable frozen install, 66 Chromium tests, typecheck and build passed. The verified client and replayable source patch are recorded in `04-16-SUMMARY.md`.
- Phase 4 Plan 04-18 verified that delayed booking, cancellation, history, replacement and clinical callbacks stay within their initiating session and unit. The disposable App passed 148 Chromium cases after 92 observed RED runs across 43 single-guard removals. The cumulative patch and exact client are recorded in `04-18-SUMMARY.md`.

## Next Action

Plan 04-17 is next. Its real browser and API gate uses the verified disposable App, cumulative source manifest and exact client recorded in `04-18-SUMMARY.md`. Registry publication, the manual judgment boundaries in `04-VALIDATION.md` and global Physiotherapy sign-off remain pending.

## Constraints to Preserve

- The current repository remains a prototype reference, not a production implementation.
- Do not add integrations, CRM, reports, native application, AI or future specialties to V1.
- Do not infer a workaround when plan frequency or credits are exhausted.
- Do not turn UI visibility into authorization.

---
*Last updated 2026-11-21 after Plan 04-18 completion.*

## Session

**Last session:** 2026-11-21T14:48:52.079Z
**Stopped at:** Completed 04-18-PLAN.md
**Resume file:** None

## Performance Metrics

| Plan | Duration | Tasks | Files |
|------|----------|-------|-------|
| Phase 04 P01 | 18min | 2 tasks | 7 files |
| Phase 04 P08 | 11min resumed | 2 tasks | 16 files |
| Phase 04 P02 | 36min | 3 tasks | 17 files |
| Phase 04 P03 | 19min | 3 tasks | 13 files |
| Phase 04 P04 | 74min elapsed | 3 tasks | 5 files |
| Phase 04 P09 | 19min | 2 tasks | 15 files |
| Phase 04 P05 | 64min elapsed | 2 tasks | 10 files |
| Phase 04 P06 | 29min | 3 tasks | 17 files |
| Phase 04 P10 | 14min | 2 tasks | 5 files |
| Phase 04 P07 | 27min | 3 tasks | 9 files |
| Phase 04 P11 | 7min | 2 tasks | 6 files |
| Phase 04 P12 | 10min | 2 tasks | 5 files |
| Phase 04 P13 | 15min | 2 tasks | 6 files |
| Phase 04 P14 | 10min | 2 tasks | 5 files |
| Phase 04 P15 | 9min | 3 tasks | 10 files |
| Phase 04 P16 | 25min resumed (approx.) | 3 tasks | 14 files |
| Phase 04 P18 | 31 min | 3 tasks | 9 files |

## Decisions

- [Phase 04]: Approved unit-scoped Physiotherapy eligibility, immutable offer and standalone provenance, and separate append-only operational and clinical facts.
- [Phase 04]: An ordinary reschedule preserves the occurrence and origin and appends a reservation revision. Only the proposed calculation excludes the selected reservations.
- [Phase 04]: Physiotherapy recurrence uses the configured unit time zone and final confirmation evaluates the cumulative allowance and resource claims for the batch.
- [Phase 04]: Clinic cancellation attribution requires an effective administrator. Professional attribution requires the persisted responsible professional or effective administrator.
- [Phase 04]: Attendance corrections append the corrected status independently of consumption and replacement facts. Consumption reversal is a separate administrative action.
- [Phase 04]: Approved one persisted initial Physiotherapy anamnesis per organization and client, with private unit scope and justified append-only corrections.
- [Phase 04]: Clinical access requires an effective physiotherapy.clinical grant, enabled Physiotherapy and registered-client unit scope. Reception is denied.
- [Phase 04]: The first linked session pain save can apply D-04 once. Later observations require existing progress and preserve corrected attendance.
- [Phase 04]: The user approved the two verified AWS SDK 3.1165.0 releases for the Plan 04-09 install.
- [Phase 04]: Private signed-PDF configuration uses MOVUNE_PHYSIOTHERAPY_PDF_BUCKET and the existing MOVUNE_AWS_REGION.
- [Phase 04]: The reserved external upload-attempt ID is the future anamnesis ID. The external record and signed association commit together.
- [Phase 04]: Signed-PDF expiration uses the same whole-second precision as the S3 SigV4 timestamp.
- [Phase 04]: The approved Physiotherapy API client is 0.1.9-physiotherapy.0 from merged API commit 43437fca2b11011e0fc4db81175deb9d4036115c.
- [Phase 04]: The Web anchors server-issued reschedule expiry at request dispatch and honors typed start and eligibility denials from the final write.
- [Phase 04]: A replacement draft opens the existing Agenda dialog with the scoped identifier returned by the generated draft operation.
- [Phase 04]: The cancellation result identifies affected appointments for refresh. The refreshed operational context supplies the effective replacement and canonical time zone.
- [Phase 04]: Clinical views require scoped API results. A signed PDF is opened after fresh authorization and an HTTPS/expiry check, then the app discards its access data.
- [Phase 04]: Credentialed CORS requires an exact configured Web origin. The Vite development upstream override accepts HTTP loopback origins.
- [Phase 04]: First absence from Pending or Confirmed uses the D-23 operation that applies the actual-notice consequence.
- [Phase 04]: The absence descriptor requires justification only inside the post-end administrative window.
- [Phase 04]: PDF admission verifies indexed object frames and decodes only the cross-reference streams and required object streams within cumulative budgets.
- [Phase 04]: Authorized reads of the shared anamnesis use the selected unit for access and audit and the original unit for clinical and storage provenance.
- [Phase 04]: The action descriptors reflect record state and configured document storage. An existing baseline removes the baseline creation action.
- [Phase 04]: Derive both unit IDs and display names from one organization-scoped membership projection.
- [Phase 04]: Use the retained 0.1.10-physiotherapy.0 archive for local Web verification and require byte-identical registry provenance for promotion.
- [Phase 04]: Scope protected query keys by session generation, unit revision, subject, organization and active unit. Keep credentials out of the key.
- [Phase 04]: Clear local authority and cached protected results at session invalidation. Serialize request paths whose responses can change session cookies.
- [Phase 04]: Treat the server's anamnesis and attendance action descriptors as the source of action availability.
- [Phase 4]: Pass the original protected scope and record identity through completion and refresh callbacks.
- [Phase 4]: Recheck the live scope after query cancellation and before invalidation.
- [Phase 4]: Bind client and clinical history transport cancellation to the query signal supported by the existing API wrappers.
