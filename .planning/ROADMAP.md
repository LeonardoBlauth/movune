# Roadmap: Movune V1

## Overview

| Phase | Goal | Requirements |
| --- | --- | --- |
| 1 | Establish the secure operational foundation | FOUND-01, AUTH-01–02, ACCESS-01–02 |
| 2 | Create the authorized client context | CLIENT-01, CLIENT-03 |
| 3 | Deliver an authoritative shared Agenda | AGENDA-01–05 |
| 4 | Deliver the full Physiotherapy operational cycle | PHYSIO-01–04 |
| 5 | Deliver collective Pilates without losing individual accountability | PILATES-01–03 |
| 6 | Deliver traceable offers and basic finance | OFFER-01–02, FIN-01–04 |
| 7 | Make the pilot dependable, clear and ready to operate | AUDIT-01, DOC-01, UX-01–03, QUALITY-01 |

### Phase 1: Secure foundation

**Goal:** The product has an agreed technical stack and safe identity, organization, unit and access boundaries.
**Mode:** mvp

**Success Criteria:**

1. A user is created and activated only through an organization-bound flow.
2. API operations enforce organization, unit, module and permission context.
3. Session and recovery behavior do not disclose account existence or store credentials unsafely.
4. The chosen stack, data boundaries and deployment assumptions are documented and testable.

### Phase 2: Clients and context

**Goal:** Authorized users can build one trusted client identity and preserve context across their work.
**Mode:** mvp
**Status:** Complete — full deterministic API and Web validation passed on 2026-11-15

**Success Criteria:**

1. Quick registration detects definite and possible duplicates without creating a record prematurely.
2. The client workspace exposes only the authorized administrative context available at this stage; it does not simulate Agenda, Clinical or Finance workflows.

**Sequencing note:** CLIENT-02, contextual registration coupled to a final Agenda confirmation, belongs to Phase 3. It must preserve the booking draft and create the client and occurrence only together.

### Phase 3: Shared Agenda

**Goal:** As an authorized clinic user, I want to plan work against authoritative availability and resource constraints, so that appointments are scheduled without overbooking or relying on browser authority.
**Mode:** mvp
**Status:** Complete — final verification passed 5/5 on 2026-11-17

**Success Criteria:**

1. Week and day Agenda views show authorized occurrences, professionals, rooms and resource context.
2. Creation and remarcação preserve entered data and explain affected resource conflicts.
3. Concurrent creation cannot overbook a professional, room, resource or collective capacity.
4. Finite recurrence supports preview, different weekday times and explicit edit/cancel scope.
5. Cancellation removes the active slot while retaining history and separating session consequence.

### Phase 4: Physiotherapy

**Goal:** As a clinic user with authorization, I want to schedule, record attendance and preserve Physiotherapy care, so that operational and clinical facts remain traceable without implicit financial effects.
**Mode:** mvp
**Requirements:** PHYSIO-01, PHYSIO-02, PHYSIO-03, PHYSIO-04

**Plans:** 23/23 plans executed

Plans:
**Wave 1**

- [x] 04-01-PLAN.md — Verify the shared Agenda eligibility and rescheduling contract before implementation.

**Wave 2** *(blocked on Wave 1 completion)*

- [x] 04-08-PLAN.md — Enforce eligibility in shared Agenda creation, recurrence and ordinary rescheduling.

**Wave 3** *(blocked on Wave 2 completion)*

- [x] 04-02-PLAN.md — Deliver attendance confirmation, administrative consumption reversal and traceable replacements from absence or Agenda cancellation.

**Wave 4** *(blocked on Wave 3 completion)*

- [x] 04-03-PLAN.md — Establish scoped post-registration clinical authority, additive history and immutable anamnesis, progress and pain records.

**Wave 5** *(blocked on Wave 4 completion)*

- [x] 04-04-PLAN.md — Verify the signed-PDF contract and exact AWS SDK provenance and document the private storage configuration.

**Wave 6** *(blocked on Wave 5 completion)*

- [x] 04-09-PLAN.md — Implement private S3 upload and five-minute read for signed-anamnesis PDFs.

**Wave 7** *(blocked on Wave 6 completion)*

- [x] 04-05-PLAN.md — Validate the integrated API contract and record the approved immutable client release.

**Wave 8** *(blocked on Wave 7 completion)*

- [x] 04-06-PLAN.md — Pin the approved client and wire protected Agenda, attendance history, and authorized late replacement exceptions.

**Wave 9** *(blocked on Wave 8 completion)*

- [x] 04-10-PLAN.md — Display offer-backed and standalone replacement outcomes from the existing Agenda cancellation dialog.

**Wave 10** *(blocked on Wave 9 completion)*

- [x] 04-07-PLAN.md — Deliver protected client-context anamnesis, printing, PDF and session clinical workflows.

**Wave 11**

- [x] 04-11-PLAN.md — Repair exact-origin CORS and the development API proxy for protected requests.
- [x] 04-12-PLAN.md — Implement the approved first-absence window, including justified administrator-only recording after end.

**Wave 12** *(after Wave 11)*

- [x] 04-13-PLAN.md — Enforce structural admission and size limits for private signed PDFs.

**Wave 13** *(after Wave 12)*

- [x] 04-14-PLAN.md — Resolve the singleton anamnesis in authorized linked units.

**Wave 14** *(after Wave 13)*

- [x] 04-15-PLAN.md — Expose effective unit labels and assemble the versioned generated-client candidate.

**Wave 15** *(after Wave 14)*

- [x] 04-16-PLAN.md — Carry explicit active-unit context across the protected Web workflows.

**Wave 16** *(after Wave 15)*

- [x] 04-18-PLAN.md — Guard delayed booking, cancellation, history, replacement and clinical callbacks across session and unit changes.

**Wave 17** *(after Wave 16)*

- [x] 04-17-PLAN.md — Retained observed local integration and completed durable App promotion after 04-23 and authorized publication.
- [x] 04-19-PLAN.md — Validate PDF token types, filter parameters and predictors on both signed upload routes.
- [x] 04-21-PLAN.md — Recheck and lock effective selected-unit authority in audited client-document reveal.

**Wave 18** *(after 04-19)*

- [x] 04-20-PLAN.md — Keep prior finalized attendance on the formal correction path after reopening.

**Wave 19** *(after 04-20)*

- [x] 04-22-PLAN.md — Admit supported linearized PDFs through bounded Annex F xref validation.

**Wave 20** *(after 04-21 and 04-22)*

- [x] 04-23-PLAN.md — Validate signed PDF bytes before write locks, reauthorize reservation and rerun integration against the corrected API.

**Success Criteria:**

1. Shared Agenda creates, repeats and moves eligible individual offer-backed or authorized standalone appointments. The Web makes ordinary remarcação unavailable starting at the scheduled start using the API decision. A rejected confirmation or move preserves the original state.
2. The API derives the sole applicable offer, rejects inconsistent overlap with a typed result, and blocks final confirmation when effective consequences fully allocate the frequency or credits.
3. Explicit attendance confirmation records Pending to Confirmed without consumption, clinical or financial consequences. Attendance, absence, no-show, consumption reversal and Agenda-triggered replacement preserve justification and history, including the one-month cutoff for clinic- or professional-cancelled standalone visits. A justified No-show appears in both authorized histories without an entitlement when no grant was made. Only the responsible professional or an authorized administrator can grant a late-absence or No-show exception, which requires a justification and yields a pending entitlement with a linked-draft action.
4. After registration, an authorized clinician can maintain one initial anamnesis with filled or blank printing and private signed-PDF upload/read; one primary progress per session and pain baseline/history remain traceable through addenda and snapshots.
5. After the scheduled end, an effective administrator can preview and record the first Physiotherapy absence with justification through the inclusive unit-local seven-calendar-day cutoff. The consequence uses the actual notice time. Prior Absent, No-show or Present history keeps later changes to Absent on the formal correction path even after reopening.

### Phase 5: Pilates

**Goal:** Collective Pilates preserves one class occurrence and individual accountability for every participant.
**Mode:** mvp

**Success Criteria:**

1. A class retains a maximum capacity of four and no duplicate participant reservation.
2. Adding a client favors an applicable existing class with available capacity.
3. A full class accepts chronological waiting interest but never promotes automatically.
4. An authorized user can decide manually to reserve, keep or remove an interest with history.

### Phase 6: Offers and finance

**Goal:** The clinic can manage offers, payments and financial pending items without conflating them with care events.
**Mode:** mvp

**Success Criteria:**

1. Catalog offers are modality-scoped, version-safe for existing assignments and archived rather than deleted.
2. Client offers support assignment, renewal and reactivation with preserved conditions and dates.
3. Payments, pending amounts, reversals and recurring expenses are traceable and permission-bound.
4. Client Finance and centralized Finance expose the appropriate context, actions and history.

### Phase 7: Pilot quality and readiness

**Goal:** The V1 is safe to pilot with the initial clinic and remains simple in its day-to-day operation.
**Mode:** mvp

**Success Criteria:**

1. Sensitive changes and clinical documents are auditable, access-controlled and recoverable.
2. Desktop and mobile primary flows satisfy responsive, keyboard, text-enlargement and status-clarity checks.
3. Main workspaces have consistent operational headers, one clear primary action and progressive disclosure.
4. Dashboard uses one prioritized attention queue that routes to the owner workflow.
5. Automated verification covers domain rules, API authorization, critical interface flows and release checks.

## Dependencies

```text
Phase 1 -> Phase 2 -> Phase 3 -> Phase 4
                                  -> Phase 5
Phase 4 + Phase 5 -> Phase 6 -> Phase 7
```

## Coverage

All 32 active V1 requirements map to exactly one phase in `.planning/REQUIREMENTS.md`.

---
*Roadmap created: 2026-11-09*
