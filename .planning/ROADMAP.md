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
**Goal:** Individual care is scheduled, documented and reconciled with plan and replacement rules without implicit side effects.
**Mode:** mvp

**Success Criteria:**
1. Eligible individual appointments can be scheduled under the appropriate offer context.
2. Frequency and credits consider effective consequences and block final confirmation when fully allocated.
3. Attendance, absence, no-show, consumption and replacement preserve policy, justification and history.
4. Authorized clinical users can maintain fixed anamnesis, progress and pain history through addenda.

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
