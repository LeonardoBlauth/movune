# Phase 3: Shared Agenda - Context

**Gathered:** 2026-11-15
**Status:** Ready for planning

<domain>
## Phase Boundary

Deliver the authoritative shared Agenda needed to plan real clinic work inside the effective organization and unit: authorized Week and Day views, constrained creation and rescheduling, finite recurrence, cancellation and preserved operational history. It includes contextual quick client registration only as part of a final, joint client-and-occurrence confirmation. It does not decide attendance, session consumption, replacement entitlement, clinical progress, payment or automatic availability overrides.

</domain>

<decisions>
## Implementation Decisions

### Authoritative scheduling and conflicts
- **D-01:** Agenda creation, rescheduling and recurrence confirmation are accepted only by the authoritative API, using the authenticated effective organization, unit and permissions. The browser may preview conflicts, but it never supplies authority or overrides a real professional, room, resource or capacity conflict. This carries forward Phase 1 D-04 and Phase 2 D-06.
- **D-02:** A failed conflict check preserves the entered booking draft and identifies the affected professional, room, resource or collective capacity close to the relevant scheduling context. The user corrects the draft; the interface must not invent an alternative slot or offer a permission-based override.

### Finite recurrence
- **D-03:** A finite recurring series is confirmed only when every affected future occurrence passes availability, resource, capacity and eligibility validation. The product must reject the proposed series as a whole and preserve the draft if any affected occurrence conflicts; it must not silently create a partial, irregular series. — **Reversibility:** costly — changing to partial confirmation later alters creation outcomes, conflict expectations and the persisted series model.
- **D-04:** Recurrence supports a preview, selected weekdays, dates and distinct times per weekday. Edits and cancellations request an explicit scope of this occurrence, this and future occurrences, or the entire series; past occurrences remain unchanged.

### Cancellation and authorized history
- **D-05:** Cancelling an occurrence removes it from the active Agenda and releases applicable availability, but leaves the occurrence and its essential operational timeline visible in its authorized detail. That detail exposes relevant creation, rescheduling and cancellation facts; the complete technical audit trail remains a separately authorized system record. — **Reversibility:** costly — changing the default operational history surface after staff relies on it would alter traceability and access expectations.
- **D-06:** Releasing Agenda availability remains separate from the applicable specialty's session, credit, replacement, attendance, clinical and financial consequences. Phase 3 must not infer or automate those consequences.

### Contextual client registration
- **D-07:** When Agenda search finds no suitable client, quick registration happens in the same contextual scheduling flow. It preserves the booking draft and returns to it after duplicate review; the client and occurrence are created together only at final confirmation. — **Reversibility:** one-way — changing this coupled confirmation after use would alter the client/occurrence transaction boundary and retry semantics.
- **D-08:** The contextual quick registration continues Phase 2 rules: it uses full name, one document field and at least one contact channel; unequivocal duplicate identity blocks creation, possible contact matches require human review, and no automatic merge or inferred identity is allowed.

### the agent's Discretion
- Choose the smallest accessible Week/Day layout, drawer/modal composition and local draft-state mechanics consistent with the current Web shell and documented Agenda hierarchy, provided all locked operational decisions remain explicit.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Phase scope and carried decisions
- `.planning/PROJECT.md` — V1 operational value, pilot constraints and vertical-slice direction.
- `.planning/REQUIREMENTS.md` — CLIENT-02 and AGENDA-01 through AGENDA-05, all mapped to Phase 3.
- `.planning/ROADMAP.md` §Phase 3 — approved goal and success criteria.
- `.planning/phases/01-secure-foundation/01-CONTEXT.md` — server authority, effective access context and repository boundary decisions.
- `.planning/phases/02-clients-and-context/02-CONTEXT.md` — duplicate-review rules and the deferred joint client-and-occurrence confirmation requirement.

### Product and interface rules
- `docs/product/core-flows.md` — shared Agenda invariants and separation of operational consequences.
- `docs/product/operational-flows.md` §§3.3.1, 4–8 — rescheduling, collective occurrences, cancellation, recurrence and the explicit Agenda boundary.
- `docs/product/interface-architecture.md` §§7–12 — Agenda views, small filter set, conflict feedback, contextual registration, recurrence scope and cancellation interaction.
- `docs/product/product-overview.md` — approved V1 scope and specialty boundaries.
- `docs/design/design-principles.md` — accessible, low-friction responsive interaction constraints.

### Architecture, privacy and repository constraints
- `docs/architecture/technical-foundations.md` — API authority, multi-tenancy, authorization, persistence and audit requirements.
- `docs/privacy/privacy-decisions.md` — privacy boundary for administrative client identity and document display.
- `AGENTS.md` — repository-wide Agenda invariants, authorization, accessibility and scope restraints.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `movune-dashboard/app/booking-flow.mjs`, `agenda-policy.mjs`, `appointment-context.mjs` and adjacent tests — prototype-only behavioral references for Agenda states, never server authority.
- `movune-app/src/session/session-provider.tsx` and the protected-route shell — authenticated Web integration boundary for Agenda surfaces.
- `movune-api/src/modules/access` and identity context — server-derived organization, unit and permission context to reuse rather than accept from the browser.

### Established Patterns
- The API owns canonical OpenAPI, generated typed-client publication, persistence, authorization and auditability; the Web consumes its pinned generated client and owns local interaction state.
- Deterministic state-transition rules are extracted and tested before Web integration.
- Portuguese labels, semantic controls, visible focus and state communication beyond color are required throughout the Web.

### Integration Points
- The API needs an Agenda module, migration-backed authoritative occurrence/resource model, conflict-safe writes, audit events and canonical OpenAPI operations before the Web can persist or display Agenda data.
- The Web needs protected Agenda Week/Day routes, filters, booking draft, contextual registration, conflict presentation and authorized occurrence detail wired exclusively to the generated client.
- Physiotherapy and Pilates consequences remain later modules even when Agenda reserves their shared temporal and resource constraints.

</code_context>

<specifics>
## Specific Ideas

- The initial clinic operator needs a small number of clear steps: retain entered work, explain a conflict close to its cause, and never lose the original occurrence when a reschedule cannot be confirmed.
- A recurring routine must be dependable rather than partially created without an explicit decision; its preview shows what will be confirmed.
- The operational history visible to authorized staff is concise, while technical auditability remains complete and separately controlled.

</specifics>

<deferred>
## Deferred Ideas

- Attendance, absence, no-show, session consumption, replacement entitlement and clinical consequences — Phase 4 and the applicable specialty flows.
- Pilates participant reservation, waiting-list operations and manual vacancy decisions — Phase 5, except for the shared capacity constraint required by Phase 3.
- Persisting a personal Day/Week preference — documented behavior, but not required unless needed by a later validated implementation objective.

</deferred>

---

*Phase: 03-shared-agenda*
*Context gathered: 2026-11-15*
