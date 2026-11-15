# Phase 3: Shared Agenda - Research

**Researched:** 2026-11-15
**Domain:** Authoritative appointment scheduling, PostgreSQL resource exclusion and React Agenda interaction
**Confidence:** MEDIUM

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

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

### Deferred Ideas (OUT OF SCOPE)
- Attendance, absence, no-show, session consumption, replacement entitlement and clinical consequences — Phase 4 and the applicable specialty flows.
- Pilates participant reservation, waiting-list operations and manual vacancy decisions — Phase 5, except for the shared capacity constraint required by Phase 3.
- Persisting a personal Day/Week preference — documented behavior, but not required unless needed by a later validated implementation objective.
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research support |
|----|-------------|------------------|
| CLIENT-02 | Contextual Agenda registration preserves the draft and creates client plus occurrence only at final confirmation. | One API transaction must re-run duplicate review and create the identity/unit link and occurrence together; the Web retains the draft after a conflict. |
| AGENDA-01 | Authorized Week/Day Agenda filtered by professional, room/resource and modality in the current unit. | API range query is unit-scoped and access-checked; Web maps the returned occurrences to Week/Day and local filters without granting access. |
| AGENDA-02 | Create or reschedule while preserving draft and explaining professional, room or resource conflict. | Use an atomic API write that returns structured resource-conflict facts; do not replace the original occurrence until target validation succeeds. |
| AGENDA-03 | API prevents concurrent confirmation that overbooks a limited resource or capacity. | PostgreSQL constraints/transactions are the final concurrency boundary; integration tests need simultaneous conflicting writes. |
| AGENDA-04 | Finite recurrence has preview, dates, explicit scope and weekday-specific times. | Generate a server-side proposed series, validate the whole affected set, then atomically persist or reject it. |
| AGENDA-05 | Cancellation releases availability, retains history and separates session consequence. | Model cancellation as an auditable state transition, not deletion; active availability predicates exclude cancelled occurrences. |
</phase_requirements>

## Summary

The phase needs one authoritative scheduling core in `movune-api` and one protected interaction surface in `movune-app`. The browser may render a current availability preview, but final booking, remarcação, recurrence scope changes, cancellation, client creation and tenant/unit checks must all execute in an API-owned transaction. [VERIFIED: `docs/architecture/technical-foundations.md` §§System boundary, Multi-tenancy and authorization; `docs/product/operational-flows.md` §§1.2, 1.4, 2.1–2.2]

There is a useful but unmerged Agenda implementation reference on `feature/shared-agenda-foundation-api` and `feature/shared-agenda-web`. It demonstrates unit-scoped professional/room resources, API-side conflict mapping and Web draft retention, but its occurrence model is constrained to individual Physiotherapy and does not implement finite recurrence, generic reservable resources, collective capacity, occurrence history detail or the CLIENT-02 joint confirmation. Treat it as a pattern source, not as a merge-ready completion of this phase. [VERIFIED: `../movune-api` branch `feature/shared-agenda-foundation-api`, `drizzle/0008_shared_agenda_foundation.sql`; `src/modules/agenda/agenda.service.ts`; `../movune-app` branch `feature/shared-agenda-web`, `src/api/agenda-client.ts`, `test/agenda.spec.ts]

**Primary recommendation:** plan API-first vertical slices that establish an auditable, unit-scoped occurrence/series/resource model and PostgreSQL-enforced write conflicts before the Web Week/Day and scheduling flow consume the regenerated, pinned client contract. [CITED: https://www.postgresql.org/docs/current/sql-createtable.html; VERIFIED: `docs/architecture/technical-foundations.md` §Repository and API-contract boundary]

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|--------------|----------------|-----------|
| Effective organization, unit, capability and permission | API / Backend | Database / Storage | The verified identity resolves access server-side; the browser cannot author it. [VERIFIED: `../movune-api/src/modules/access/effective-access.service.ts`; `docs/architecture/technical-foundations.md` §Multi-tenancy and authorization] |
| Resource/capacity conflict acceptance under concurrency | Database / Storage | API / Backend | A database constraint and one transaction decide competing writes; API maps the result to a safe domain response. [CITED: https://www.postgresql.org/docs/current/rangetypes.html; VERIFIED: `../movune-api` branch `feature/shared-agenda-foundation-api`, `drizzle/0008_shared_agenda_foundation.sql`] |
| Recurrence expansion, scope edit and all-or-nothing validation | API / Backend | Database / Storage | The server owns the proposed set and either persists it as one operation or leaves no partial series. [VERIFIED: `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-03–D-04] |
| Draft retention, Week/Day navigation and accessible feedback | Browser / Client | API / Backend | The Web owns local interaction state, while the API is final authority. [VERIFIED: `docs/architecture/technical-foundations.md` §System boundary; `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-01–D-02] |
| Operation/audit history | API / Backend | Database / Storage | Cancellation and rescheduling facts must be stored and authorized rather than inferred from a client-side timeline. [VERIFIED: `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-05–D-06] |

## Project Constraints (from AGENTS.md)

- The `movune` repository remains documentation/prototype reference; production changes belong to the independent API and Web repositories. [VERIFIED: `AGENTS.md` §§Project status, Sources of truth]
- Product and operational behavior must follow the normative product, interface, design, privacy and architecture documents; unresolved questions are not permission to invent behavior. [VERIFIED: `AGENTS.md` §§Sources of truth, Conflict resolution]
- Agenda must preserve availability of professionals, rooms and resources; limited-resource conflict detection; explicit/contextual creation; finite recurrence; cancellation history; and separation of availability from session consequence. [VERIFIED: `AGENTS.md` §Agenda invariants]
- Server-side effective organization/unit/module/permission enforcement, auditability, sensitive-data boundaries and accessible responsive interaction are mandatory. [VERIFIED: `AGENTS.md` §§Security and authorization, Accessibility, Responsive behavior]
- Do not add external integrations, CRM, native application, AI, unsupported specialties, automatic waitlist promotion or unapproved scheduling/financial exceptions. [VERIFIED: `AGENTS.md` §§External integrations, Implementation restraint; `.planning/REQUIREMENTS.md` §Out of Scope]

## Standard Stack

### Core

| Component | Existing version | Purpose | Why standard here |
|-----------|------------------|---------|-------------------|
| PostgreSQL + `pg` | Existing API dependency; no new package | Transactional persistence, range/exclusion constraints and integration fixtures. | It is the accepted V1 database and supports exclusion constraints for non-overlapping resource intervals. [VERIFIED: `../movune-api/package.json`; CITED: https://www.postgresql.org/docs/current/rangetypes.html] |
| NestJS/Fastify + Zod | Existing API dependencies; no new package | Guarded HTTP controllers and strict untrusted-request parsing. | Matches the production API boundary already established by Phases 1–2. [VERIFIED: `../movune-api/package.json`; `docs/architecture/technical-foundations.md` §§Purpose and status, Repository and API-contract boundary] |
| Drizzle migrations + canonical OpenAPI generated client | Existing repository tooling; no new package | Schema evolution and single transport contract. | The architecture explicitly forbids a browser-local DTO authority. [VERIFIED: `docs/architecture/technical-foundations.md` §Repository and API-contract boundary] |
| React/Vite + React Query + Playwright | Existing Web dependencies; no new package | Protected UI, transient draft state and browser behavior evidence. | These are the established Web stack and test boundary. [VERIFIED: `../movune-app/package.json`; `../movune-app` branch `feature/shared-agenda-web`, `test/agenda.spec.ts] |

### Supporting

| Component | Use | Constraint |
|-----------|-----|------------|
| PostgreSQL `btree_gist` extension | Combine equality of tenant/unit/resource keys with time-range overlap rejection. | Migration must prove extension/constraint behavior in disposable PostgreSQL, not only TypeScript types. [CITED: https://www.postgresql.org/docs/current/rangetypes.html] |
| API audit events | Persist allowlisted actor/action/outcome/time/object metadata for creation, reschedule, cancellation and series scope edits. | Never store client document/contact values or raw access credentials in Agenda audit metadata. [VERIFIED: `docs/privacy/privacy-decisions.md` §Client CPF/RG protection boundary; `../movune-api/src/db/schema.ts`] |

**Installation:** No new third-party package is recommended. Reuse the committed dependencies and update the generated API client only through the established API release path. [VERIFIED: `docs/architecture/technical-foundations.md` §Repository and API-contract boundary]

## Package Legitimacy Audit

No package installation is proposed; package-legitimacy verification is therefore not applicable. [VERIFIED: `.planning/phases/03-shared-agenda/03-CONTEXT.md` §Code Context]

## Architecture Patterns

### System Architecture Diagram

```text
Authorized browser
  │ local Week/Day filters + scheduling draft
  ▼
Generated API client (pinned package)
  │ access token only; no organization/role/permission authority
  ▼
NestJS Agenda controller + effective-access resolution
  │ validate shape, unit scope, permissions, timing and recurrence request
  ▼
Agenda application service
  │ expand preview/scope; construct all affected writes
  ▼
PostgreSQL transaction
  ├─ organization/unit/client/resource checks
  ├─ active resource and capacity constraints
  ├─ occurrence/series/history writes
  └─ allowlisted audit event writes
  │
  ├─ commit → occurrence(s), history, stable contract response
  └─ conflict/duplicate → structured non-authoritative correction response
```

### Recommended Project Structure

```text
movune-api/
├── drizzle/                         # ordered Agenda migration(s)
├── openapi/openapi.yaml              # canonical Agenda operations/schemas
├── src/modules/agenda/               # controller, strict schemas, service, repository, token/module
└── test/agenda-*.{test.ts,test.mjs}  # migration, contract, HTTP/concurrency tests

movune-app/
├── src/api/agenda-client.ts          # generated-client adapter only
├── src/agenda/                       # pure date/range/draft helpers with unit tests
├── src/components/agenda/            # protected Week/Day, form/drawer/history components
└── test/agenda.spec.ts               # Playwright evidence using synthetic API routes
```

### Pattern 1: Constraint-backed conflict prevention

**What:** Represent an active reservation as a half-open time interval and put the non-overlap rule in PostgreSQL, scoped by organization, unit and constrained resource. The API catches the known database conflict and returns a domain conflict response without committing a partial write. [CITED: https://www.postgresql.org/docs/current/rangetypes.html]

**When to use:** Every limited professional, room or named resource reservation. A collective occurrence also needs a server-owned capacity reservation strategy; do not attempt to count browser-visible rows and then insert separately. [VERIFIED: `docs/product/operational-flows.md` §§2.1–2.2; `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-01–D-03]

```sql
-- Source: PostgreSQL CREATE TABLE / range-type documentation
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE agenda_resource_reservations
  ADD CONSTRAINT agenda_resource_reservations_no_overlap
  EXCLUDE USING gist (
    organization_id WITH =,
    unit_id WITH =,
    resource_id WITH =,
    tstzrange(starts_at, ends_at, '[)') WITH &&
  )
  WHERE (released_at IS NULL);
```

### Pattern 2: Immutable original on reschedule failure

**What:** A reschedule targets the same occurrence and validates the replacement interval while treating the original reservation as temporarily excluded only within the server transaction. The original remains intact on any target conflict. [VERIFIED: `docs/product/operational-flows.md` §3.3.1]

**When to use:** Only before the scheduled start; the post-start operation is outside this phase's reschedule path. [VERIFIED: `docs/product/operational-flows.md` §3.3.1]

### Pattern 3: Preview-then-commit finite recurrence

**What:** The API deterministically expands weekday/time input into candidate future occurrences, validates every affected record, returns a preview/conflict set, and creates/edits/cancels the selected scope only when the whole required set remains valid. [VERIFIED: `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-03–D-04]

**When to use:** Initial finite series and “this and future”/“entire series” edits. Preserve past occurrences and identify future populated collective classes for an explicit cancellation flow rather than silently removing them. [VERIFIED: `docs/product/operational-flows.md` §7; `docs/product/interface-architecture.md` §11]

### Anti-Patterns to Avoid

- **Client-side availability authority:** A visible empty slot is stale immediately after render; final acceptance belongs to the API/database. [VERIFIED: `docs/product/operational-flows.md` §2.2]
- **Delete-and-recreate reschedule:** It loses the original identity/history and can free the original before the replacement succeeds. [VERIFIED: `docs/product/operational-flows.md` §3.3.1]
- **Partial recurring confirmation:** It violates the locked all-or-nothing decision. [VERIFIED: `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-03]
- **One appointment per Pilates participant:** It contradicts the approved collective occurrence and participant-level model. [VERIFIED: `docs/product/core-flows.md` §§135–144]
- **Cancellation as deletion or session consumption:** It loses history or creates a forbidden cross-domain consequence. [VERIFIED: `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-05–D-06]

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Concurrent overlap prevention | A read-then-insert availability check in JavaScript | PostgreSQL transaction plus exclusion/other database-enforced constraint appropriate to the invariant | Separate reads cannot prevent a competing committed write. [CITED: https://www.postgresql.org/docs/current/sql-createtable.html] |
| API contract types | Manually copied Web DTOs | API-owned OpenAPI generation and pinned client package | The documented transport boundary has one canonical source. [VERIFIED: `docs/architecture/technical-foundations.md` §Repository and API-contract boundary] |
| Authorization | Route visibility, selected unit in browser state or request-supplied organization | Effective-access resolution plus agenda-specific policy in the API | Browser values are not authority. [VERIFIED: `docs/architecture/technical-foundations.md` §Multi-tenancy and authorization] |
| CPF/RG duplicate semantics | A second client-registration rule in Agenda UI | Existing server-side quick-registration validation/review inside the joint confirmation transaction | Phase 2 already owns the approved identity semantics. [VERIFIED: `.planning/phases/02-clients-and-context/02-CONTEXT.md` D-03–D-04; `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-08] |

## Existing-Code Findings

- The current API schema already establishes organization/unit-scoped clients, memberships and audit events, but no Agenda table exists on the checked-out API branch. [VERIFIED: `../movune-api/src/db/schema.ts`]
- The unmerged Agenda API reference uses a transaction, resource existence checks, an `EXCLUDE USING gist` rule for professional/room overlap and maps PostgreSQL SQLSTATE `23P01` to a conflict response. It is a sound starting pattern, but its `service_type` constraint makes it insufficient as the Phase 3 end state. [VERIFIED: `../movune-api` branch `feature/shared-agenda-foundation-api`, `src/modules/agenda/agenda.repository.ts`, `drizzle/0008_shared_agenda_foundation.sql`]
- The unmerged Web reference uses the generated client, maps HTTP 409 to an in-form conflict, and keeps the dialog open in the Playwright test. Reuse that interaction pattern while replacing its individual-only form with the approved shared Agenda flow. [VERIFIED: `../movune-app` branch `feature/shared-agenda-web`, `src/api/agenda-client.ts`, `test/agenda.spec.ts`]
- The checked-out Web code includes pure timezone helpers that reject ambiguous local wall times rather than silently choosing one; Agenda planning should retain this boundary for Week/Day ranges and input conversion. [VERIFIED: `../movune-app/src/agenda/time-zone.ts`; `../movune-app/src/agenda/time-zone.test.ts`]

## Common Pitfalls

### Pitfall 1: resource constraints cover only professional and room
**What goes wrong:** A design copied from the existing branch prevents two bookings for one professional/room but leaves additional reservable resources and collective capacity unenforced. [VERIFIED: `../movune-api` branch `feature/shared-agenda-foundation-api`, `drizzle/0008_shared_agenda_foundation.sql`]

**How to avoid:** Identify every Phase 3 resource/capacity invariant in the schema before writing endpoints, then add migration and simultaneous-write tests for each enforced invariant. [VERIFIED: `.planning/REQUIREMENTS.md` AGENDA-03; `docs/product/operational-flows.md` §2.1]

### Pitfall 2: transactional client registration is split from booking
**What goes wrong:** Creating a client after a preflight booking check leaves an orphan client if the final booking conflicts, violating CLIENT-02. [VERIFIED: `docs/product/operational-flows.md` §1.4; `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-07]

**How to avoid:** Reuse Phase 2 duplicate review semantics inside the final Agenda confirmation transaction; create neither record if final availability or duplicate acknowledgement is invalid. [VERIFIED: `.planning/phases/02-clients-and-context/02-CONTEXT.md` D-03–D-04; `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-07–D-08]

### Pitfall 3: recurrence validation is only a preview
**What goes wrong:** A preview can become stale before commit and partial insertion violates the explicit all-or-nothing decision. [VERIFIED: `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-03]

**How to avoid:** Re-expand/revalidate in the final API transaction and return a structured conflict payload while preserving the draft. [VERIFIED: `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-02–D-03]

### Pitfall 4: audit history contains sensitive client data
**What goes wrong:** Reusing entire request payloads in audit metadata would expose document/contact data. [VERIFIED: `docs/privacy/privacy-decisions.md` §Client CPF/RG protection boundary]

**How to avoid:** Store allowlisted occurrence/resource/series identifiers and decision metadata only; test serialized API/audit outputs for absent document fields. [VERIFIED: `../movune-api` branch `feature/shared-agenda-foundation-api`, `test/agenda-contract.test.mjs`]

### Pitfall 5: child research sandbox cannot itself use Docker
**What goes wrong:** This research session received an OS permission denial for the Docker named pipe even though Docker was restored for the parent workflow.

**How to avoid:** Run disposable migration/concurrency gates from the parent execution environment; do not interpret the child-agent limitation as unavailable project infrastructure. [VERIFIED: observed command result in this research session]

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | The exact relational representation for shared resources and collective capacity is not yet selected by normative documentation. | Architecture Patterns | Planner must keep it as an explicit schema/design task and not assert an unapproved capacity model. |
| A2 | The client+occurrence transaction can reuse the existing clients service without an interface change. | Existing-Code Findings | The API may require a narrower transactional application service/repository boundary. |

## Open Questions

1. **Capacity storage mechanism for Phase 3 shared collective availability**
   - What we know: AGENDA-03 requires preventing capacity overbooking, and Phase 5 owns participant-level reservation behavior. [VERIFIED: `.planning/REQUIREMENTS.md`; `.planning/phases/03-shared-agenda/03-CONTEXT.md` §Deferred Ideas]
   - What's unclear: The normative documents do not select the exact Phase 3 persistence representation that proves capacity safely without prematurely implementing Pilates reservations.
   - Recommendation: Plan an explicit design/checkpoint task that documents the minimal shared capacity reservation abstraction and its concurrency invariant before migration implementation.

2. **Detailed recurrence policy beyond the locked atomic scope**
   - What we know: Finite preview, weekday-specific times, preserved past, explicit scopes and all-or-nothing confirmation are locked. [VERIFIED: `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-03–D-04]
   - What's unclear: The detailed operational documentation says recurrence remains subject to pilot validation.
   - Recommendation: Implement only the locked Phase 3 inputs and scopes; make any unapproved exception an explicit validation error rather than adding inferred behavior. [VERIFIED: `docs/product/core-flows.md` §Finite recurrence direction]

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|-------------|-----------|---------|----------|
| Node.js | API/Web build and test scripts | ✓ | `v24.20.0` observed | — |
| pnpm | Frozen install and project commands | ✓ | `11.24.0` observed | — |
| Docker daemon | Disposable PostgreSQL migration/concurrency tests | Parent workflow observed it available; child research session lacks named-pipe permission | — | Run from parent execution environment |
| PostgreSQL Testcontainers image | API integration tests | Not probed in child due Docker permission boundary | — | Parent executes `pnpm run db:migrate:test` and Agenda HTTP/concurrency tests |

## Validation Architecture

### Test Framework

| Property | Value |
|----------|-------|
| API framework | Vitest with Testcontainers/PostgreSQL integration tests. [VERIFIED: `../movune-api/package.json`; `../movune-api` branch `feature/shared-agenda-foundation-api`, `test/agenda-http.integration.test.ts`] |
| Web framework | Playwright browser tests plus TypeScript build/typecheck. [VERIFIED: `../movune-app/package.json`; `../movune-app` branch `feature/shared-agenda-web`, `test/agenda.spec.ts`] |
| API full suite | `pnpm --dir ../movune-api test` [VERIFIED: `../movune-api/package.json`] |
| API disposable migration | `pnpm --dir ../movune-api run db:migrate:test` [VERIFIED: `../movune-api/package.json`] |
| API contract gate | `pnpm --dir ../movune-api run api-client:check` [VERIFIED: `../movune-api/package.json`] |
| Web full suite | `pnpm --dir ../movune-app test` [VERIFIED: `../movune-app/package.json`] |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| CLIENT-02 | Final client+occurrence creation is atomic; conflict/duplicate leaves neither persisted. | API integration + Playwright | `pnpm --dir ../movune-api test -- agenda` and `pnpm --dir ../movune-app test -- agenda` | ❌ Wave 0 extension |
| AGENDA-01 | Authorized unit range/filter returns no cross-scope occurrence/resource. | API HTTP + Playwright | `pnpm --dir ../movune-api test -- agenda` and `pnpm --dir ../movune-app test -- agenda` | ⚠ Existing unmerged reference only |
| AGENDA-02 | Failed create/reschedule preserves draft/original and names conflicting resource. | API HTTP + Playwright | `pnpm --dir ../movune-api test -- agenda` and `pnpm --dir ../movune-app test -- agenda` | ⚠ Existing unmerged reference only |
| AGENDA-03 | Concurrent writes cannot overbook each constrained resource/capacity. | PostgreSQL integration | `pnpm --dir ../movune-api test -- agenda` | ❌ Wave 0 simultaneous-write cases |
| AGENDA-04 | Preview and finite recurrence scopes are atomic and preserve past records. | API integration + Web browser | `pnpm --dir ../movune-api test -- agenda` and `pnpm --dir ../movune-app test -- agenda` | ❌ Wave 0 |
| AGENDA-05 | Cancellation removes active availability but retains authorized history without specialty consequence. | API HTTP + Playwright | `pnpm --dir ../movune-api test -- agenda` and `pnpm --dir ../movune-app test -- agenda` | ⚠ Existing unmerged reference only |

### Sampling Rate

- **Per API task:** focused deterministic Agenda test command; non-zero exit or zero matching tests is a failure.
- **Per Web task:** focused Playwright Agenda test command; non-zero exit or missing expected visible state is a failure.
- **Per migration wave:** disposable migration test, API contract generation/check, typecheck and full API suite.
- **Phase gate:** frozen install, all API and Web tests, migration test, generated-client check, typecheck and build all pass.

### Wave 0 Gaps

- [ ] API tests for concurrent resource/capacity writes, recurrence preview/commit/scope edits, rescheduling identity preservation, atomic contextual client confirmation and history detail.
- [ ] OpenAPI contract/types for recurrence, structured conflicts, history and contextual client confirmation before Web implementation.
- [ ] Playwright tests for Week/Day filters, preserved scheduling/client draft, conflict correction, recurrence scope and authorized history.

## Security Domain

### Applicable ASVS Categories

| ASVS Category | Applies | Standard control |
|---------------|---------|------------------|
| V2 Authentication | Yes | Existing access-token guard verifies identity before Agenda controllers. [VERIFIED: `../movune-api` branch `feature/shared-agenda-foundation-api`, `src/modules/agenda/agenda.controller.ts`] |
| V3 Session Management | Yes | Web keeps access token in memory and uses established refresh/session boundary; Agenda must not introduce credential persistence. [VERIFIED: `docs/architecture/technical-foundations.md` §Sessions and tokens] |
| V4 Access Control | Yes | Resolve effective organization/unit/capability/permission from verified subject for every list and mutation. [VERIFIED: `docs/architecture/technical-foundations.md` §Multi-tenancy and authorization] |
| V5 Input Validation | Yes | Strict API schemas reject unknown/unusable temporal/resource input and enforce interval ordering. [VERIFIED: `../movune-api` branch `feature/shared-agenda-foundation-api`, `src/modules/agenda/agenda.schema.ts`] |
| V6 Cryptography | Yes | Reuse existing client-document protection; do not expose raw document/contact values in Agenda responses, client drafts or audit events. [VERIFIED: `docs/privacy/privacy-decisions.md` §Client CPF/RG protection boundary] |

### Known Threat Patterns

| Pattern | STRIDE | Standard mitigation |
|---------|--------|---------------------|
| Browser supplies foreign unit/organization or claims permission | Elevation of privilege | Ignore browser authority; resolve verified subject to effective access and verify the requested unit. [VERIFIED: `docs/architecture/technical-foundations.md` §Multi-tenancy and authorization] |
| Two confirmations race for a limited resource/capacity | Tampering / denial of service | Database-enforced invariant plus transaction; map expected conflict safely and retain the draft. [CITED: https://www.postgresql.org/docs/current/sql-createtable.html] |
| Cancelled occurrence disappears from traceability | Repudiation | Authorized state transition and allowlisted audit/history entries; no hard delete. [VERIFIED: `.planning/phases/03-shared-agenda/03-CONTEXT.md` D-05] |
| Agenda result/audit exposes CPF/RG or contact data | Information disclosure | Return IDs/masked administrative context only and test serialized contracts. [VERIFIED: `docs/privacy/privacy-decisions.md` §Client CPF/RG protection boundary] |

## Sources

### Primary
- [PostgreSQL CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html) — exclusion-constraint semantics and partial predicate behavior, retrieved through Context7.
- [PostgreSQL range types](https://www.postgresql.org/docs/current/rangetypes.html) — GiST/`btree_gist` overlap-constraint example, retrieved through Context7.
- `docs/product/operational-flows.md`, `docs/product/core-flows.md`, `docs/product/interface-architecture.md`, `docs/architecture/technical-foundations.md`, `docs/privacy/privacy-decisions.md` — approved Movune product and architecture constraints.
- `../movune-api` and `../movune-app` source/feature branches — existing implementation patterns and current integration seams.

### Secondary
- None.

### Tertiary
- None.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — existing repositories and approved architecture already select it.
- Architecture: MEDIUM — the concurrency primitive is documented and the existing branch validates its limited version, but collective-capacity representation is deliberately unresolved.
- Pitfalls: HIGH — derived from locked Phase 3 decisions and current/unmerged source gaps.

**Research date:** 2026-11-15
**Valid until:** 2026-12-15 for stack/documentation; revalidate repository branch state before implementation.
