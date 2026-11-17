# Phase 4: Physiotherapy - Research

**Researched:** 2026-11-17
**Domain:** authoritative Physiotherapy scheduling consequences, restricted clinical records, and integrated API/Web contract delivery
**Confidence:** HIGH

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

### Attendance, absence and replacement
- **D-01:** An eligible absence creates a pending replacement entitlement by default. “Agendar reposição agora” opens a new linked scheduling draft; it is consumed only after the new occurrence is confirmed. — **Reversibility:** costly — changing it would alter persisted replacement/occurrence links and the operator’s recovery workflow.
- **D-02:** Reception may record an absence and the real notice time, but only the responsible professional or an administrator may grant a late-absence/no-show replacement exception; the exception requires a justification. — **Reversibility:** costly — it defines clinical-operational authority and the audit contract.
- **D-03:** The responsible professional or occurrence creator may correct attendance through its scheduled end. An administrator may correct for seven calendar days after that end with justification; every correction preserves prior value, actor, time and reason. — **Reversibility:** one-way — reducing retained correction history after records exist would lose audit evidence.
- **D-04:** Present, saved clinical progress, saved pain record or explicit consumption may record one applicable consumption from Pending/Confirmed. None creates a second consumption, payment or automatic clinical record.

### Eligibility, frequency and standalone care
- **D-05:** Phase 4 owns only the minimum authoritative client-offer eligibility facts needed for Physiotherapy scheduling and consequences: modality, validity, frequency or credits, and standalone origin. Phase 6 owns catalog, assignment/renewal, price, instalments, payments and reversals. — **Reversibility:** costly — it is the module boundary that keeps finance out of clinical operations.
- **D-06:** When plan frequency is fully allocated or package credits are unavailable, final scheduling is blocked with a clear limit explanation. The system must not automatically create a standalone appointment, charge, plan expansion or exception.
- **D-07:** Pending occurrences reserve a frequency opportunity; applicable present/consumed sessions occupy it; a cancellation with allowed replacement releases it. Evaluation uses the unit time zone and effective consequences, never a naïve appointment count. — **Reversibility:** costly — this determines persisted eligibility and scheduling outcomes.
- **D-08:** A standalone Physiotherapy appointment has an explicit, server-authorized origin preserved in its draft and history. It is independent of plan/package and never creates payment or later conversion automatically.

### Clinical record safeguards
- **D-09:** Initial anamnesis may be completed in Movune and remain Signature pending until a signed PDF is attached, or be recorded as an external signed PDF without transcription. Neither path claims electronic signature; absence never blocks administrative registration.
- **D-10:** Clinical anamnesis, progress and pain data require explicit clinical permission inside effective organization and unit scope. Reception never has access, and administrative permission alone is insufficient. — **Reversibility:** one-way — weakening clinical access after health data is stored requires access remediation and privacy review.
- **D-11:** Anamnesis, progress and pain records are never overwritten. A correction creates an addendum with justification, actor and date while the original remains in authorized history. — **Reversibility:** one-way — overwriting would destroy clinical/audit history.
- **D-12:** Pain is recorded as dated numeric 0–10 records with anatomical-map snapshots. Every region or intensity change is a new historical record linked to the relevant session/progress; anatomy is selected clinically and never inferred from administrative gender.

### Daily care flow
- **D-13:** One contextual Physiotherapy attendance surface connects the Agenda occurrence, operational status, clinical progress, pain and applicable consumption. Agenda remains the owner of timing and Finance remains outside this flow.
- **D-14:** Before start, ordinary rescheduling remains available. After start, the user follows the attendance, absence, no-show or cancellation policy; normal retroactive rescheduling is unavailable.
- **D-15:** An occurrence still Pending at its scheduled end creates an operational attention for human review; it never automatically becomes No-show.
- **D-16:** Clinical progress is a clear in-context action but is not required to leave the attendance surface. If saved, it may create the single applicable Present/consumption consequence while retaining the session date; it never creates payment automatically.

### the agent's Discretion
- Choose the smallest accessible attendance and clinical-detail composition that retains occurrence/client context, has semantic feedback and does not force progress entry.
- Choose the smallest schema and API surface that establishes the Phase 4 eligibility boundary without prebuilding Phase 6 offer catalog or payment operations.

### Deferred Ideas (OUT OF SCOPE)
- Offer catalog configuration, assignment/renewal, payment, instalments and reversals — Phase 6.
- Pilates participant reservations, waiting list and individual class consequences — Phase 5.
- Generic clinical form builder, automatic clinical inference and electronic-signature claims — outside this phase and V1 scope.
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|---|---|---|
| PHYSIO-01 | Schedule individual Physiotherapy under an authorized plan, package, or standalone origin without inferred finance/consumption. | Eligibility boundary, transactional confirmation, standalone provenance, exact generated-client release order. |
| PHYSIO-02 | Evaluate frequency/credits by applicable consequences and block a fully allocated/consumed offer. | Unit-local consequence ledger, final API eligibility check, conflict response and focused concurrency tests. |
| PHYSIO-03 | Record attendance, absence, no-show, consumption and replacement with policy/justification. | Independent facts, transition authority, replacement-entitlement lifecycle and immutable correction history. |
| PHYSIO-04 | Restrict and preserve anamnesis, progress and pain with addenda/history. | Clinical access policy, append-only records, PDF boundary, fixed Physiotherapy surfaces and tests. |
</phase_requirements>

## Summary

Phase 4 should be a vertical Physiotherapy module attached to, but not embedded in, the shared Agenda occurrence. The API must create a minimal eligibility association and a consequence ledger in the same transaction that confirms a Physiotherapy occurrence; it must derive organization, unit, module, permissions, and responsibility from effective access. The browser supplies only user-entered operational input and presents API outcomes. This honors the established principle that the API owns domain rules, authorization, persistence, auditability, and final validation. [CITED: docs/architecture/technical-foundations.md#L33-L47]

Model the cycle as independent, linked facts: occurrence/origin, attendance transition, one applicable consumption, replacement entitlement, clinical record, and audit history. The product rules explicitly forbid inferring payment from any of these facts; a pending replacement is an entitlement, not a dated Agenda event. [CITED: docs/product/operational-flows.md#L164-L175] [CITED: docs/product/operational-flows.md#L334-L358]

The clinical slice is deliberately specialty-specific and restricted. Build one fixed Physiotherapy anamnesis and append-only progress/pain records, plus a metadata-only signed-PDF boundary; do not introduce persistent object storage, electronic signature, generic forms, Finance operations, or a Phase 6 offer catalog. [CITED: docs/product/interface-architecture.md#L294-L305] [CITED: docs/privacy/privacy-decisions.md#L13-L21]

**Primary recommendation:** Deliver API-owned eligibility/consequences and clinical history in small vertical slices, release a new immutable generated client, then implement one protected contextual attendance surface that consumes only that release.

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|---|---|---|---|
| Final eligibility, frequency/credit reservation and standalone provenance | API / Backend | Database / Storage | The API is final authority; concurrent confirmation and unit-local consequence evaluation require one transactional persistence boundary. [CITED: docs/architecture/technical-foundations.md#L33-L47] |
| Attendance, consumption and replacement transitions | API / Backend | Database / Storage | They are separate audited facts with authorization/time-window rules, not browser state. [CITED: docs/product/operational-flows.md#L344-L362] |
| Anamnesis, progress, pain and addenda | API / Backend | Database / Storage | Health data needs effective clinical authorization and append-only authorized history. [CITED: docs/privacy/privacy-decisions.md#L13-L21] |
| Signed-PDF authorization/metadata boundary | API / Backend | Storage | Every future upload/read/replacement/delete is server-authorized and tenant-bound; persistent storage is explicitly deferred. [CITED: docs/architecture/technical-foundations.md#L99-L103] |
| Daily attendance/clinical workflow | Browser / Client | API / Backend | The browser preserves contextual interaction state and accessible feedback; it cannot decide eligibility or authority. [CITED: docs/architecture/technical-foundations.md#L33-L47] |
| Agenda timing, resource availability, cancellation history | API / Backend (Agenda) | Browser / Client | Phase 3 Agenda retains timing/availability ownership; Physiotherapy attaches consequences without redefining cancellation. [VERIFIED: .planning/phases/03-shared-agenda/03-VERIFICATION.md] |

## Project Constraints (from AGENTS.md)

- Treat the repository as a prototype reference, not a production implementation; do not describe it as production complete. [VERIFIED: AGENTS.md]
- Preserve organization isolation, explicit clinic/unit context, module enablement separate from permission, one administrative patient identity, specialty ownership, and separation of appointment/attendance/clinical/consumption/replacement/payment. [VERIFIED: AGENTS.md]
- Do not infer frequency from appointment count or invent auto-expansion, standalone conversion, billing, or plan-limit override. [VERIFIED: AGENTS.md]
- Do not use UI visibility as authorization; preserve server-side effective authorization, auditability, and sensitive-data boundaries. [VERIFIED: AGENTS.md]
- Keep clinical workflows Physiotherapy-specific; do not add a universal clinical form engine or infer anatomy from gender. [VERIFIED: AGENTS.md]
- Keep external integrations and persistent clinical-file storage out unless explicitly promoted; preserve accessible semantic controls, keyboard operation, focus, contrast, labels, and text-plus-color feedback. [VERIFIED: AGENTS.md]

## Standard Stack

### Core

| Library / existing seam | Version | Purpose | Why standard here |
|---|---:|---|---|
| NestJS + Fastify | `12.4.2` / `5.12.8` | API module/controller/guard boundary | Existing API stack; controller-scoped guards can protect all handlers while DI remains available. [VERIFIED: ../movune-api-phase3/package.json:26-35] [CITED: https://github.com/nestjs/docs.nestjs.com/blob/master/content/guards.md] |
| Drizzle + PostgreSQL | `0.45.4` / `8.23.1` | Relational migration and transactional persistence | Existing persisted Agenda/access stack; extend it instead of browser-local records. [VERIFIED: ../movune-api-phase3/package.json:33-35] |
| Zod | `4.3.6` | Strict untrusted HTTP input parsing | Existing schema boundary; `safeParse` provides non-throwing validation result handling. [VERIFIED: ../movune-api-phase3/package.json:38-38] [CITED: https://github.com/colinhacks/zod/blob/v4.3.6/packages/docs/content/basics.mdx] |
| OpenAPI 3.1 → openapi-typescript → openapi-fetch | `0.1.8-agenda-scope.0` current release; `7.13.0` / `0.17.0` generators | Canonical transport contract and typed Web client | Existing architecture requires API-first contract generation and an exact Web package pin. [VERIFIED: ../movune-api-phase3/openapi/openapi.yaml:1-5] [VERIFIED: ../movune-api-phase3/package.json:48-49] [CITED: docs/architecture/technical-foundations.md#L39-L47] |
| React + React Query + Playwright | `19.3.1` / `^5.107.1` / `1.65.0` | Protected Web flow, recoverable query state, browser verification | Existing app pattern and Phase 3 coverage. [VERIFIED: ../movune-app-phase3/package.json:18-26] |

### Supporting

| Library / seam | Purpose | When to use |
|---|---|---|
| Existing effective-access service and policy functions | Derive trusted identity/scope and decide module/permission/responsibility. | Every Physiotherapy read/write; never accept browser organization, role, permission, or clinical-authority fields. [VERIFIED: ../movune-api-phase3/src/modules/access/policy.ts:11-17] |
| Existing Agenda repository transaction + history pattern | Attach a Physiotherapy projection/fact to an individual Agenda occurrence without changing Agenda semantics. | Confirmation/reschedule/cancel path and occurrence history linking. [VERIFIED: ../movune-api-phase3/src/modules/agenda/agenda.service.ts:14-22] |
| Existing client package generator/check | Regenerate committed types from canonical OpenAPI and fail stale output. | Every OpenAPI change before API release. [VERIFIED: ../movune-api-phase3/scripts/generate-api-client.mjs:5-24] [VERIFIED: ../movune-api-phase3/scripts/check-api-client.mjs:1-7] |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|---|---|---|
| API-owned eligibility and audited facts | Browser-managed counters/local records | Rejected: it cannot enforce concurrent confirmation or effective clinical access. [CITED: docs/architecture/technical-foundations.md#L33-L47] |
| Fixed Physiotherapy record | Generic form engine | Rejected by scope: generic clinical behavior is unapproved. [CITED: docs/product/interface-architecture.md#L294-L305] |
| Metadata/authorization boundary for PDFs | Object-store implementation | Deferred: malware handling, storage, retention and deletion decisions remain unresolved. [CITED: docs/privacy/privacy-decisions.md#L19-L21] |

**Installation:** None. This phase extends already declared dependencies and releases the existing private generated client; do not add packages.

## Architecture Patterns

### System Architecture Diagram

```text
Authorized browser context
  -> typed generated client (exact released version)
  -> NestJS controller + access-token guard
  -> effective access + Physiotherapy policy
  -> strict Zod parsing / API service
       -> Agenda occurrence lookup and timing boundary
       -> eligibility evaluator (unit-local period + effective facts)
       -> atomic repository transaction
            -> occurrence link/origin
            -> attendance / single consumption / replacement facts
            -> clinical record or addendum
            -> authorized history + audit event
  -> typed API result / explicit conflict or forbidden response
  -> recoverable browser feedback and invalidated contextual queries

Future PDF upload/read/delete (not implemented in this phase)
  -> server-side clinical authorization + tenant binding + audit
  -> private storage provider (requires separate production decisions)
```

### Recommended Project Structure

```text
movune-api/src/modules/physiotherapy/
├── physiotherapy.schema.ts        # strict transport parsing, no browser authority fields
├── physiotherapy.service.ts       # eligibility + consequence transitions
├── physiotherapy.repository.ts    # transaction, tenant predicates, append-only history
├── physiotherapy.controller.ts    # guarded OpenAPI-matched endpoints
├── physiotherapy.module.ts        # explicit dependencies on Agenda/access
└── *.test.ts                      # domain and HTTP authorization cases
movune-app/src/
├── api/physiotherapy-client.ts    # generated-client adapter only
├── components/physiotherapy/      # attendance + clinical contextual composition
└── physiotherapy/                 # presentation-only helpers and focused tests
```

### Pattern 1: Separate facts, explicit approved consequences

**What:** Persist occurrence linkage/origin, attendance, consumption, replacement, clinical entries, and audit history as distinct records. A service transition may atomically create only the explicitly allowed consequence. [CITED: docs/product/core-flows.md#L97-L103]

**When to use:** every schedule confirmation, attendance change, clinical save, pain save, replacement grant/use, and correction.

**Implementation rule:** The existing source-of-truth values are `"pending"`, `"confirmed"`, `"absent"`, `"no-show"`, and `"present"`; quote preserved verbatim from the operational rules. [VERIFIED: docs/product/operational-flows.md:346-348] Treat a consumption insert as idempotent by enforcing one applicable consumption per occurrence/eligible offer; do not encode money/payment in this module. [CITED: docs/product/core-flows.md#L99-L103]

### Pattern 2: Eligibility evaluator on effective consequences, in unit time

**What:** Compute a candidate occurrence’s period from the unit time zone, then evaluate the applicable association’s modality/validity/frequency-or-credits against pending reservations and effective consumption/replacement facts inside final confirmation. [CITED: docs/product/operational-flows.md#L176-L221]

**When to use:** new Physiotherapy booking, pre-start reschedule, and confirming a draft opened from a replacement. [CITED: docs/product/operational-flows.md#L201-L203]

**Required branches:** full frequency or exhausted credits returns an explicit block; a replacement-linked cancellation releases the opportunity; no branch auto-creates standalone, payment, expansion, or exception. [CITED: docs/product/operational-flows.md#L200-L221]

### Pattern 3: Append-only clinical records and correction addenda

**What:** Insert an initial clinical record once; corrections insert a child addendum with required justification, actor, timestamp, and authorization scope. Preserve original authorized history. [CITED: docs/product/core-flows.md#L97-L101]

**When to use:** fixed anamnesis, session-linked progress, and pain snapshot/intensity updates. Each pain region/intensity change is a new historical record, not an update. [CITED: docs/product/operational-flows.md#L348-L348]

### Pattern 4: Client release precedes Web use

**What:** Change canonical OpenAPI, generate/check committed types, build/release a new private client version, then update the Web’s exact dependency pin and adapter. [CITED: docs/architecture/technical-foundations.md#L39-L47]

**Existing proof:** the generated package exports `components`, `operations`, and `paths`, then creates a `createClient<paths>` factory. [VERIFIED: ../movune-api-phase3/packages/api-client/src/index.ts:1-10] The current Web pin is exactly `"@leonardoblauth/movune-api-client": "0.1.8-agenda-scope.0"`. [VERIFIED: ../movune-app-phase3/package.json:17-23]

### Anti-Patterns to Avoid

- **Agenda-only attendance fields:** Agenda’s `"scheduled" | "cancelled"` occurrence state is not a physiotherapy attendance/consumption model. [VERIFIED: ../movune-api-phase3/src/modules/agenda/agenda.service.ts:5-5]
- **Naive appointment count:** it mishandles pending reservation, consumption, cancellation, and replacement. [CITED: docs/product/operational-flows.md#L183-L221]
- **POST body authority:** do not accept organization, role, permission, responsibility, or clinical-access assertions from the Web. [CITED: docs/privacy/privacy-decisions.md#L7-L11]
- **PUT-style overwrite:** no mutable update path for sensitive clinical content or corrections. [CITED: docs/product/core-flows.md#L97-L101]
- **Public PDF URLs or electronic-signature wording:** both violate the approved boundary. [CITED: docs/privacy/privacy-decisions.md#L13-L21]

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---|---|---|---|
| Transport types/client | Manually copied Web DTOs | Existing canonical OpenAPI generator + private client | It is the required transport authority and detects stale generated types. [CITED: docs/architecture/technical-foundations.md#L39-L45] |
| Authentication guard | New ad-hoc token parser per Physiotherapy endpoint | Existing `AccessTokenGuard` and effective-access service pattern | Maintains trusted server-derived identity/scope. [VERIFIED: ../movune-api-phase3/src/modules/agenda/agenda.controller.ts:9-16] |
| Input validation | Controller casts / implicit coercion | Existing strict Zod schemas with safe parsing | Existing Agenda schemas are strict and reject invalid interval input before service execution. [VERIFIED: ../movune-api-phase3/src/modules/agenda/agenda.schema.ts:4-24] [CITED: https://github.com/colinhacks/zod/blob/v4.3.6/packages/docs/content/basics.mdx] |
| Medical record framework | Universal form builder or anatomy inference | Fixed validated Physiotherapy fields and snapshots | Generic clinical architecture is explicitly unapproved. [CITED: docs/product/interface-architecture.md#L294-L305] |
| Document-storage policy | Ad-hoc persistent upload/storage | Metadata-only boundary plus future explicit storage decision | Storage security/retention/malware/deletion are unresolved. [CITED: docs/privacy/privacy-decisions.md#L19-L21] |

## Common Pitfalls

### Pitfall 1: Counting appointments instead of effective consequences
**What goes wrong:** A cancelled-with-replacement occurrence blocks frequency, or a pending occurrence is not reserved. [CITED: docs/product/operational-flows.md#L183-L221]

**How to avoid:** evaluate unit-local period and eligible facts during final transaction; test concurrent last-opportunity confirmation.

### Pitfall 2: Conflating cancellation, attendance, and payment
**What goes wrong:** A cancellation silently consumes/creates a replacement or payment; Present creates clinical content. [CITED: docs/product/operational-flows.md#L334-L348]

**How to avoid:** separate tables/commands and allow only the D-04 consequence paths.

### Pitfall 3: Losing audit evidence on correction
**What goes wrong:** An attendance correction or clinical edit replaces prior value/content.

**How to avoid:** append correction/addendum plus actor/time/reason; enforce correction windows in the API. [CITED: docs/product/operational-flows.md#L362-L362]

### Pitfall 4: Treating signed-PDF support as file storage or e-signature
**What goes wrong:** The prototype claims persistent clinical documents or exposes predictable links.

**How to avoid:** represent authorized state/metadata only unless a separately approved storage design exists; communicate handwritten signature and no transcription for external signed anamnesis. [CITED: docs/privacy/privacy-decisions.md#L13-L21]

### Pitfall 5: Updating the Web before the API client release
**What goes wrong:** The browser imports unpublished DTOs or calls a contract not in its immutable pin.

**How to avoid:** API contract → generated type check → reviewed client release → exact Web pin → adapter/browser test. [CITED: docs/architecture/technical-foundations.md#L41-L45]

## Code Examples

### Guarded service boundary (illustrative, not a new contract)

```ts
// Follow the existing protected-controller shape.
// Source pattern: ../movune-api-phase3/src/modules/agenda/agenda.controller.ts:9-31
@UseGuards(AccessTokenGuard)
@Post("physiotherapy/occurrences/:occurrenceId/attendance")
async recordAttendance(/* parsed body + authenticated request */) {
  // Resolve effective access server-side, then call the transactional service.
  // The browser never submits organization, role, permission, or clinical authority.
}
```

NestJS documents that `@UseGuards()` can bind a class at controller scope, allowing framework construction and dependency injection. [CITED: https://github.com/nestjs/docs.nestjs.com/blob/master/content/guards.md]

### Generated client adapter (existing pattern)

```ts
// Existing client factory uses the generated `paths` type.
// Source: ../movune-api-phase3/packages/api-client/src/index.ts:1-10
const client = createMovuneApiClient(apiOrigin, authenticatedFetch)
// Use client.POST(the generated Physiotherapy path, generated params/body).
```

The production implementation must use the operation/path generated by the released client, rather than adding the literal placeholder above as a copied DTO. [CITED: docs/architecture/technical-foundations.md#L41-L45]

## State of the Art

| Old / prohibited approach | Current Phase 4 approach | Impact |
|---|---|---|
| Agenda cancellation decides all clinical/session effects | Agenda releases timing/resources; Physiotherapy decides individual consequence. [CITED: docs/product/operational-flows.md#L334-L342] | Preserves specialty ownership. |
| Browser has modeled access scope | API derives effective authorization from verified identity. [CITED: docs/privacy/privacy-decisions.md#L7-L11] | Prevents client-side authority escalation. |
| Edits overwrite health records | Append-only addenda and snapshots. [CITED: docs/product/core-flows.md#L97-L101] | Keeps authorized clinical/audit history. |
| Generic medical record | Fixed validated Physiotherapy experience. [CITED: docs/product/interface-architecture.md#L294-L305] | Prevents premature cross-specialty abstraction. |

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|---|---|---|
| A1 | The phase executor will receive the integrated Phase 3 API/Web `dev` worktrees (not the older feature worktrees) as its starting code. | Architecture Patterns | File locations and current client version could differ; verify at execution start. |
| A2 | A persistent PDF binary store is not required for Phase 4’s prototype acceptance; metadata/authorization behavior can be tested without it. | Architecture Patterns | If persistence is required, product/security must first decide provider, malware, retention, deletion, backup, and access/export handling. |

## Open Questions

1. **PDF binary storage production design**
   - What we know: PDF format, maximum size, authorization, tenant binding, audit, and non-public URL constraints are approved. [CITED: docs/architecture/technical-foundations.md#L99-L103]
   - What's unclear: provider, malware scanning, retention/deletion propagation, backups, and export behavior. [CITED: docs/privacy/privacy-decisions.md#L19-L21]
   - Recommendation: keep binary persistence outside Phase 4; verify only the authorized record state/metadata boundary.
2. **Post-limit operational path**
   - What we know: final scheduling is blocked and no automatic alternative is allowed. [CITED: docs/product/operational-flows.md#L200-L200]
   - What's unclear: human recovery workflow after the explanation.
   - Recommendation: show clear recoverable explanation and leave product decision for a later phase; do not invent an action.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|---|---|---:|---|---|
| Node.js | API/client/app checks | ✓ | `v24.20.0` | — |
| pnpm | frozen install, test/build scripts | ✓ | `11.24.0` | — |
| Docker | PostgreSQL Testcontainers/migration tests | ✓ (CLI located) | Not probed with `docker info` | Use existing disposable migration suite; executor must verify daemon before running. |

**Missing dependencies with no fallback:** None observed.

**Missing dependencies with fallback:** Docker daemon readiness is unverified; focused domain/unit tests and static checks remain available, but migration/integration evidence requires a working daemon.

## Validation Architecture

### Test Framework

| Property | Value |
|---|---|
| API framework | Vitest `5.1.0`; API `test` script is `vitest run`. [VERIFIED: ../movune-api-phase3/package.json:10-13] [VERIFIED: ../movune-api-phase3/package.json:50-53] |
| API contract/migration checks | `pnpm api-client:check`, `pnpm run db:migrate:test`, `pnpm run migration:test`. [VERIFIED: ../movune-api-phase3/package.json:14-18] |
| Web framework | Playwright `1.65.0`; Web `test` script is `playwright test`. [VERIFIED: ../movune-app-phase3/package.json:10-15] [VERIFIED: ../movune-app-phase3/package.json:25-35] |
| Build/type checks | API `pnpm run typecheck`; Web `pnpm run typecheck && pnpm run build`. [VERIFIED: ../movune-api-phase3/package.json:10-21] [VERIFIED: ../movune-app-phase3/package.json:10-15] |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|---|---|---|---|---|
| PHYSIO-01 | Server-authorized plan/package/standalone scheduling; no financial side effect | API integration + contract | `pnpm test -- physiotherapy-http physiotherapy-contract` | ❌ Wave 0 |
| PHYSIO-02 | Unit-local reservation/consumption/replacement eligibility and concurrent last-slot block | domain + PostgreSQL integration | `pnpm test -- physiotherapy-eligibility physiotherapy-concurrency` | ❌ Wave 0 |
| PHYSIO-03 | attendance/absence/no-show, exception authorization, idempotent consumption and correction history | domain + HTTP integration | `pnpm test -- physiotherapy-attendance physiotherapy-http` | ❌ Wave 0 |
| PHYSIO-04 | clinical permission denial, append-only addenda, pain history, anamnesis/PDF state boundary | API integration + browser | `pnpm test -- physiotherapy-clinical`; `pnpm exec playwright test test/physiotherapy.spec.ts --workers=1 --reporter=list` | ❌ Wave 0 |

### Sampling Rate

- **Per task commit:** affected API Vitest file(s), `pnpm api-client:check` after contract changes, and affected Playwright spec after Web flow changes.
- **Per wave merge:** API migration/integration slice plus Web `pnpm run typecheck && pnpm run build`.
- **Phase gate:** frozen installs, API typecheck/test/migration/client check, Web typecheck/build/Playwright, and manual keyboard/text-enlargement review of the protected clinical/attendance surface.

### Wave 0 Gaps

- [ ] `movune-api-phase3/test/physiotherapy-eligibility.test.ts` — PHYSIO-01/02 consequence evaluation and concurrency.
- [ ] `movune-api-phase3/test/physiotherapy-http.integration.test.ts` — PHYSIO-01/03/04 effective access and transport.
- [ ] `movune-api-phase3/test/physiotherapy-contract.test.mjs` — generated contract/client release and forbidden browser-authority fields.
- [ ] `movune-app-phase3/test/physiotherapy.spec.ts` — protected contextual workflow/accessibility/error recovery.

## Security Domain

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---|---|---|
| V2 Authentication | yes | Existing access-token guard before all Physiotherapy routes. [VERIFIED: ../movune-api-phase3/src/modules/agenda/agenda.controller.ts:9-16] |
| V3 Session Management | yes | Reuse existing authenticated browser/API session, never add a clinical-specific session mechanism. [CITED: docs/architecture/technical-foundations.md#L33-L47] |
| V4 Access Control | yes | Effective organization/unit/module/permission/responsibility policy at every server operation; clinical permission is separate. [CITED: docs/architecture/technical-foundations.md#L85-L103] |
| V5 Input Validation | yes | Strict Zod transport schema plus server lookup of occurrence/client/offer context. [VERIFIED: ../movune-api-phase3/src/modules/agenda/agenda.schema.ts:4-24] |
| V6 Cryptography | yes | Reuse server-side document-protection/storage boundaries; never hand-roll cryptography or expose health files. [CITED: docs/privacy/privacy-decisions.md#L5-L21] |

### Known Threat Patterns for this stack

| Pattern | STRIDE | Standard Mitigation |
|---|---|---|
| Browser submits another tenant/unit or a clinical role | Elevation / Information disclosure | Derive identity and effective access server-side; query by authorized tenant/unit only. [CITED: docs/privacy/privacy-decisions.md#L7-L11] |
| Reception reads or changes clinical content | Information disclosure / Tampering | Require explicit clinical permission in every clinical read/write; do not rely on hidden UI. [CITED: docs/privacy/privacy-decisions.md#L19-L19] |
| Duplicate consumption on repeated save | Tampering | Transactional idempotency/unique applicable-consumption constraint and retry-safe response. [CITED: docs/product/core-flows.md#L99-L103] |
| Silent alteration of attendance/clinical evidence | Repudiation / Tampering | Append correction/addendum with actor, timestamp, prior value, and required reason. [CITED: docs/product/operational-flows.md#L362-L362] |
| Guessable or public clinical PDF | Information disclosure | Server-authorize every document action, tenant-bind assets, audit, and avoid public URLs. [CITED: docs/architecture/technical-foundations.md#L99-L103] |

## Sources

### Primary (HIGH confidence)

- `docs/product/core-flows.md` — Physiotherapy facts, approved consequence paths, clinical history, frequency, replacement policy.
- `docs/product/operational-flows.md` — detailed eligibility, attendance, correction, replacement and Agenda-separation rules.
- `docs/architecture/technical-foundations.md` and `docs/privacy/privacy-decisions.md` — API/OpenAPI authority and health-document privacy boundary.
- Phase 3 integrated code and verification: Agenda/access/client-generator seams and observed commands.

### Secondary (MEDIUM confidence)

- [NestJS guards documentation](https://github.com/nestjs/docs.nestjs.com/blob/master/content/guards.md) — controller-scoped guard/DI pattern.
- [Zod 4.3.6 basics](https://github.com/colinhacks/zod/blob/v4.3.6/packages/docs/content/basics.mdx) — safe parsing behavior.

### Tertiary (LOW confidence)

- None.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — versions and release/toolchain seams read from integrated manifests/scripts; framework use cross-checked with official Context7 docs.
- Architecture: HIGH — locked Phase 4 decisions and canonical product/architecture documents directly define it.
- Pitfalls: HIGH — derived from explicit scope boundaries and tested Phase 3 integration conventions.

**Research date:** 2026-11-17
**Valid until:** 2026-12-17 for stable project-internal contracts; refresh if Phase 3 integration base changes.
