---
gsd_state_version: 1.0
milestone: V1
current_phase: 4
current_phase_name: Physiotherapy
status: executing
stopped_at: Completed 04-04-PLAN.md
last_updated: "2026-11-20T01:57:31.999Z"
last_activity: 2026-11-19
last_activity_desc: Verified the private signed-PDF contract and exact AWS SDK provenance.
state_head: 8c26d8a5bdd0ee8c0168fcf4c9860930095e6858
progress:
  total_phases: 7
  completed_phases: 1
  total_plans: 52
  completed_plans: 36
  percent: 14
---

# Project State

## Project Reference

See: `.planning/PROJECT.md` (updated 2026-11-09)

**Core value:** Permitir o ciclo diário de atendimento com poucos passos, contexto claro e histórico preservado.
**Current focus:** Execute Phase 4 Physiotherapy on the verified shared Agenda boundary.

## Current Position

Phase: 4 of 7 (Physiotherapy)
Plan: 6 of 10 in current phase
Status: Ready to execute
Last activity: 2026-11-19 — Verified the private signed-PDF contract and exact AWS SDK provenance.

Progress: [█░░░░░░░░░] 14% (1 of 7 phases verified). Phase 4 has 5 of 10 plans completed.

- Observed implementation evidence covers the secure API/Web foundation and the administrative client foundation.
- Phase 2 requirements were reconciled on 2026-11-15 from observed API and Web validation.
- Phase 3 is verified complete: CLIENT-02 and AGENDA-01 through AGENDA-05 are delivered on integrated API/Web `dev` commits, with immutable generated-client releases.
- Phase 4 Plan 04-01 completed the contract slice and recorded explicit approval of the persistence boundary. A formal audit of imported plan artifacts remains pending before claiming aggregate delivery.
- Phase 4 Plan 04-08 verified the additive migration and guarded scheduling flows. PHYSIO-01 and PHYSIO-02 remain pending in the global requirements ledger for the remaining browser and operational checks.
- Phase 4 Plan 04-02 verified guarded attendance, atomic replacement booking and cancellation, and administrative reversal. The global Physiotherapy requirements still await the remaining integration and Web evidence.
- Phase 4 Plan 04-03 verified clinical access, initial anamnesis and printing, immutable progress and pain history, and atomic attendance and consumption effects with migration 0015.
- Phase 4 Plan 04-04 verified the signed-PDF contract and generated client, documented private storage configuration, and recorded approval for both exact AWS SDK releases.

## Next Action

Plan 04-09 is next in Wave 6. It implements private signed-anamnesis PDF upload and five-minute read access.

## Constraints to Preserve

- The current repository remains a prototype reference, not a production implementation.
- Do not add integrations, CRM, reports, native application, AI or future specialties to V1.
- Do not infer a workaround when plan frequency or credits are exhausted.
- Do not turn UI visibility into authorization.

---
*Last updated 2026-11-19 after Plan 04-04 completion.*

## Session

**Last session:** 2026-11-20T01:57:31.797Z
**Stopped at:** Completed 04-04-PLAN.md
**Resume file:** .planning/phases/04-physiotherapy/04-09-PLAN.md

## Performance Metrics

| Plan | Duration | Tasks | Files |
|------|----------|-------|-------|
| Phase 04 P01 | 18min | 2 tasks | 7 files |
| Phase 04 P08 | 11min resumed | 2 tasks | 16 files |
| Phase 04 P02 | 36min | 3 tasks | 17 files |
| Phase 04 P03 | 19min | 3 tasks | 13 files |
| Phase 04 P04 | 74min elapsed | 3 tasks | 5 files |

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
