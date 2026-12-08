# Phase 4: Physiotherapy - Context

**Gathered:** 2026-11-17
**Status:** Ready for planning

<domain>
## Phase Boundary

Deliver the authoritative Physiotherapy operational cycle on the verified shared Agenda: individual appointment eligibility, attendance/absence/no-show, traceable consumption and replacement entitlement, and clinically restricted anamnesis, progress and pain records. It must keep operational, clinical and financial facts separate. It does not deliver the offers catalog, payment operations, Pilates reservations, generic clinical forms or automatic decision-making.

</domain>

<decisions>
## Implementation Decisions

### Attendance, absence and replacement
- **D-01:** An eligible absence creates a pending replacement entitlement by default. “Agendar reposição agora” opens a new linked scheduling draft; it is consumed only after the new occurrence is confirmed. — **Reversibility:** costly — changing it would alter persisted replacement/occurrence links and the operator’s recovery workflow.
- **D-17:** An offer-backed cancellation caused by the clinic or responsible professional creates a replacement entitlement with persisted offer provenance. It has no expiry while the related offer remains active per D-20. If that offer expires without renewal, the entitlement expires exactly one calendar month after offer expiry in the unit time zone. Standalone cancellations follow D-22. — **Reversibility:** costly — the provenance/effective-expiry model affects persisted eligibility and operator commitments.
- **D-22:** Product decision approved during Phase 04 plan review. When a clinic or responsible professional causes cancellation of a standalone Physiotherapy appointment, issue one replacement entitlement with the persisted standalone origin, original occurrence, cause and effective cancellation instant. It expires exactly one calendar month from that cancellation instant, calculated in the unit time zone. Deny final confirmation at or after the cutoff, including for a draft opened earlier. The entitlement uses standalone provenance and requires no offer, offer chain, payment or conversion. — **Reversibility:** costly — the cancellation instant and standalone provenance anchor the promised expiry.
- **D-02:** Reception may record an absence and the real notice time, but only the responsible professional or an administrator may grant a late-absence/no-show replacement exception; the exception requires a justification. — **Reversibility:** costly — it defines clinical-operational authority and the audit contract.
- **D-03:** The responsible professional or occurrence creator may correct attendance through its scheduled end. An administrator may correct for seven calendar days after that end with justification; every correction preserves prior value, actor, time and reason. — **Reversibility:** one-way — reducing retained correction history after records exist would lose audit evidence.
  - The separate, normative consumption reversal is administrative-only, up to seven calendar days after the scheduled end, with justification and the original consumption preserved. A late absence or no-show may be justified independently of granting a replacement. See Operational Flows §§3.4 and 6.1.
- **D-23:** Product owner approved the first-absence authority matrix during Phase 04 verification follow-up. For an individual Physiotherapy occurrence in Pending or Confirmed, authorized reception, the responsible professional, the creator and an effective administrator can preview and record a first absence through the scheduled end, inclusive. After the scheduled end, only an effective administrator in the occurrence's unit can preview and record it through seven calendar days after that end, inclusive, in the unit time zone. Saving after the end requires a nonblank justification. Record actual notice time, server recording time, actor and justification separately. Close the ordinary preview and write after that cutoff. Existing Absent, No-show or Present records follow formal correction under D-03. Preserve D-01/D-02 consequences and D-15 human review. — **Reversibility:** costly — the window and justification determine auditable operational history.
  - Phase 04 security review clarified the first-absence criterion. A formal correction that returns an occurrence to Pending or Confirmed preserves its earlier Absent, No-show or Present events. Any later change to Absent follows D-03 and does not replay a first-absence consequence.
- **D-04:** Present, saved clinical progress, saved pain record or explicit consumption may record one applicable consumption from Pending/Confirmed. None creates a second consumption, payment or automatic clinical record.

### Eligibility, frequency and standalone care
- **D-05:** Phase 4 owns only the minimum authoritative client-offer eligibility facts needed for Physiotherapy scheduling and consequences: modality, validity, frequency or credits, and standalone origin. Phase 6 owns catalog, assignment/renewal, price, instalments, payments and reversals. — **Reversibility:** costly — it is the module boundary that keeps finance out of clinical operations.
- **D-20:** Preserve the immutable identity of each offer eligibility and its continuity chain. Phase 4 reads and derives the effective state server-side within the same organization, unit, client and modality, including an effective active successor, so D-17 distinguishes a renewed/active offer from one that expired without renewal. Offer creation, assignment and renewal belong to Phase 6. — **Reversibility:** costly — eligibility identities anchor historical replacement provenance.
- **D-06:** When plan frequency is fully allocated or package credits are unavailable, final scheduling is blocked with a clear limit explanation. The system must not automatically create a standalone appointment, charge, plan expansion or exception.
- **D-19:** Human recovery after a frequency/credit block is deliberately deferred. The API and UI only explain the authoritative block; they expose no automatic or manual alternative in this phase. — **Reversibility:** reversible — a later approved workflow may add a separately authorized recovery path.
- **D-07:** Pending occurrences reserve a frequency opportunity; applicable present/consumed sessions occupy it; a cancellation with allowed replacement releases it. Evaluation uses the unit time zone and effective consequences, never a naïve appointment count. — **Reversibility:** costly — this determines persisted eligibility and scheduling outcomes.
- **D-08:** A standalone Physiotherapy appointment has an explicit, server-authorized origin preserved in its draft and history. It is independent of plan/package and never creates payment or later conversion automatically.

### Clinical record safeguards
- **D-09:** Initial anamnesis may be completed in Movune and remain Signature pending until a signed PDF is attached, or be recorded as an external signed PDF without transcription. Neither path claims electronic signature; absence never blocks administrative registration.
  - One initial anamnesis per client is available from the authorized clinical context after registration. Print the filled Movune form or a blank form for a handwritten signature. A Movune anamnesis may establish the pain baseline in the separate Pain area. An external signed PDF starts the pain timeline at the first registered session. Each session has at most one primary progress record, with justified addenda preserving its history. See Operational Flows §§0.2 and 6.1 and Interface Architecture §14.
- **D-18:** The signed-anamnesis PDF lifecycle is a fixed Physiotherapy-only private capability: a server-authorized clinically permitted actor uploads only a PDF of at most 10 MB; private storage and key binding use effective organization, unit, module and clinical permission; authorized reads use a non-guessable temporary access path and every upload/read is audited. It provides no public URL, generic document system, deletion/export workflow, or electronic-signature claim. — **Reversibility:** costly — health-document storage, audit and access-key semantics require migration and privacy review to change.
- **D-21:** Implement D-18 in Phase 4 with a concrete server-side AWS S3 adapter. Bind each private object key to the effective organization, unit, Physiotherapy module and clinical permission. The API authorizes each PDF upload (maximum 10 MB) and issues a non-guessable temporary read URL valid for five minutes after authorizing each read request. Audit upload and read, and inject isolated fake storage in automated tests. The capability is limited to signed-anamnesis PDFs and excludes public URLs, deletion, export, generic documents and electronic-signature claims. — **Reversibility:** costly — changing the storage and access contract affects sensitive document references and audit evidence.
- **D-10:** Clinical anamnesis, progress and pain data require explicit clinical permission inside effective organization and unit scope. Reception never has access, and administrative permission alone is insufficient. — **Reversibility:** one-way — weakening clinical access after health data is stored requires access remediation and privacy review.
- **D-11:** Anamnesis, progress and pain records are never overwritten. A correction creates an addendum with justification, actor and date while the original remains in authorized history. — **Reversibility:** one-way — overwriting would destroy clinical/audit history.
- **D-12:** Pain is recorded as dated numeric 0–10 records with anatomical-map snapshots. Every region or intensity change is a new historical record linked to the relevant session/progress; anatomy is selected clinically and never inferred from administrative gender.

### Daily care flow
- **D-13:** One contextual Physiotherapy attendance surface connects the Agenda occurrence, operational status, clinical progress, pain and applicable consumption. Agenda remains the owner of timing and Finance remains outside this flow.
  - The protected appointment drawer uses the server's allowed actions for Confirmed, ordinary Present, Absent and No-show. Confirmed records intent only; ordinary Present and explicit consumption are distinct actions with the same applicable consumption rule in D-04. Before confirming Absent, show the consequence for the editable actual notice date and time. No-show requires confirmation and accepts justification independently of any replacement. See Interface Architecture §12.1 and Operational Flows §6.1.
- **D-14:** Before start, ordinary rescheduling remains available. After start, the user follows the attendance, absence, no-show or cancellation policy; normal retroactive rescheduling is unavailable.
- **D-15:** An occurrence still Pending at its scheduled end creates an operational attention for human review; it never automatically becomes No-show.
- **D-16:** Clinical progress is a clear in-context action but is not required to leave the attendance surface. If saved, it may create the single applicable Present/consumption consequence while retaining the session date; it never creates payment automatically.

### the agent's Discretion
- Choose the smallest accessible attendance and clinical-detail composition that retains occurrence/client context, has semantic feedback and does not force progress entry.
- Choose the smallest schema and API surface that establishes the Phase 4 eligibility boundary without prebuilding Phase 6 offer catalog or payment operations.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Phase scope and carried decisions
- `.planning/PROJECT.md` — V1 value, pilot constraints and separation of clinical, operational and financial facts.
- `.planning/REQUIREMENTS.md` — PHYSIO-01 through PHYSIO-04 and phase mapping.
- `.planning/ROADMAP.md` §Phase 4 — approved goal and success criteria.
- `.planning/phases/03-shared-agenda/03-CONTEXT.md` — Agenda authority, recurrence/cancellation scope and the boundary excluding Physiotherapy consequences.
- `.planning/phases/03-shared-agenda/03-VERIFICATION.md` — verified API/Web Agenda boundary on which this phase depends.

### Product and clinical rules
- `docs/product/core-flows.md` §§Physiotherapy V1 flow, Plan frequency and scheduling eligibility, Validated V1 cancellation and replacement policy — canonical attendance, clinical and replacement rules.
- `docs/product/operational-flows.md` §§0.2, 3.3–3.4, 6–6.1 — initial anamnesis, eligibility, rescheduling, cancellation, attendance, replacement, correction and operational-history detail.
- `docs/product/interface-architecture.md` — contextual workspace composition, progressive disclosure and Agenda/client transitions.
- `docs/product/product-overview.md` — V1 specialty scope, non-goals and clinic/professional replacement deadlines by offer-backed or standalone origin per D-17/D-20/D-22.

### Architecture, privacy and quality
- `docs/architecture/technical-foundations.md` — API authority, effective access, audit and private clinical-document boundary.
- `docs/privacy/privacy-decisions.md` — health-data and document privacy constraints.
- `docs/design/design-principles.md` — accessible responsive interaction requirements.
- `AGENTS.md` — product invariants, clinical access, authorization, accessibility and scope restrictions.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `../movune-api/src/modules/agenda` — authoritative occurrence, server-derived access, history/audit and generated-client patterns to extend without making Agenda decide Physiotherapy consequences.
- `../movune-app/src/components/agenda` and `../movune-app/src/agenda/time-zone.ts` — protected contextual occurrence UI and unit-local time handling.
- `movune-dashboard/app/attendance-flow.mjs`, `physiotherapy-clinical.mjs` and adjacent tests — prototype-only behavioral references; not an authority or production persistence model.

### Established Patterns
- API owns canonical OpenAPI, authorization, persistence, transactions and audit; Web consumes one exact generated-client release and holds only recoverable local interaction state.
- Domain transitions receive deterministic RED/GREEN coverage before Web flows.
- Portuguese semantic controls, keyboard support, visible focus and text-plus-color state feedback are mandatory.

### Integration Points
- The actual Agenda create, contextual confirmation, finite recurrence confirmation, pre-start reschedule and cancel transactions invoke the Physiotherapy policy for scoped individual appointments. Agenda owns timing and availability. Physiotherapy owns eligibility, consequence, provenance and entitlement.
- The Web needs protected client/occurrence contextual navigation and must never submit organization, unit, role, permission or clinical authority.
- The signed-anamnesis PDF goes through the API to private AWS S3 storage, with server-authorized, audited upload and five-minute temporary reads.

</code_context>

<specifics>
## Specific Ideas

- The first operator needs a small, recoverable daily workflow: record what happened, preserve the original event and avoid inventing financial or clinical consequences.
- A pending replacement is a recoverable operational entitlement, not an automatically scheduled appointment.
- Late exceptions are deliberately human decisions with a traceable reason.

</specifics>

<deferred>
## Deferred Ideas

- Offer catalog configuration, assignment/renewal, payment, instalments and reversals — Phase 6.
- Pilates participant reservations, waiting list and individual class consequences — Phase 5.
- Generic clinical form builder, automatic clinical inference and electronic-signature claims — outside this phase and V1 scope.

</deferred>

---

*Phase: 04-physiotherapy*
*Context gathered: 2026-11-17*

