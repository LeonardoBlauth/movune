# Phase 4: Physiotherapy - Research

**Researched:** 2026-11-17
**Domain:** authoritative Physiotherapy scheduling consequences, restricted clinical records, and integrated API/Web contract delivery
**Confidence:** HIGH

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

### Attendance, absence and replacement
- **D-22:** A clinic- or responsible-professional-caused standalone cancellation issues one replacement with the stored standalone origin and server cancellation instant. Expiry is one calendar month from cancellation in the unit time zone. Final linked confirmation at or after expiry is denied and this branch uses no offer or payment.
- **D-01:** An eligible absence creates a pending replacement entitlement by default. “Agendar reposição agora” opens a new linked scheduling draft; it is consumed only after the new occurrence is confirmed. — **Reversibility:** costly — changing it would alter persisted replacement/occurrence links and the operator’s recovery workflow.
- **D-17:** An offer-backed cancellation caused by the clinic or responsible professional creates a replacement entitlement with persisted offer provenance. It has no expiry while the related offer remains active per D-20. If that offer expires without renewal, it expires exactly one calendar month after offer expiry in the unit time zone. Standalone cancellations follow D-22. — **Reversibility:** costly — the provenance/effective-expiry model affects persisted eligibility and operator commitments.
- **D-02:** Reception may record an absence and the real notice time, but only the responsible professional or an administrator may grant a late-absence/no-show replacement exception; the exception requires a justification. — **Reversibility:** costly — it defines clinical-operational authority and the audit contract.
- **D-03:** The responsible professional or occurrence creator may correct attendance through its scheduled end. An administrator may correct for seven calendar days after that end with justification; every correction preserves prior value, actor, time and reason. — **Reversibility:** one-way — reducing retained correction history after records exist would lose audit evidence.
- **D-23:** Authorized reception and the existing attendance roles may record a first absence through the scheduled end. Only an effective administrator can record it after that end through the inclusive unit-local seven-day cutoff, with a justification. The actual notice time controls the consequence, and existing Absent, No-show or Present records follow D-03.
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
- **D-18:** The signed-anamnesis PDF lifecycle is a fixed Physiotherapy-only private capability: a server-authorized clinically permitted actor uploads only a PDF of at most 10 MB; private storage and key binding use effective organization, unit, module and clinical permission; authorized reads use a non-guessable temporary access path and every upload/read is audited. It provides no public URL, generic document system, deletion/export workflow, or electronic-signature claim. — **Reversibility:** costly — health-document storage, audit and access-key semantics require migration and privacy review to change.
- **D-21:** Implement D-18 in Phase 4 with a concrete server-side AWS S3 adapter. Bind each private object key to the effective organization, unit, Physiotherapy module and clinical permission. The API authorizes each PDF upload (maximum 10 MB) and issues a non-guessable temporary read URL valid for five minutes after authorizing each read request. Audit upload and read, and inject isolated fake storage in automated tests. The capability is limited to signed-anamnesis PDFs and excludes public URLs, deletion, export, generic documents and electronic-signature claims. — **Reversibility:** costly — changing the storage and access contract affects sensitive document references and audit evidence.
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

Phase 4 wires the mandatory Physiotherapy policy into the existing Agenda single create, contextual confirmation, finite recurrence confirmation, ordinary reschedule and cancellation transactions. The API resolves effective scope, canonical modality, unit time and persisted origin. It commits resource allocation, occurrence, eligibility/consequence and audit together. A failed reschedule keeps the original occurrence, allocation and history. D-20 resolves same-chain continuity for D-17. D-22 uses the separately persisted standalone origin and server cancellation instant. Phase 6 owns offer assignment and renewal. [CITED: docs/architecture/technical-foundations.md#L33-L47] [CITED: docs/product/operational-flows.md#L201-L236]

Model the cycle as independent, linked facts: occurrence/origin, attendance transition, one applicable consumption, replacement entitlement, clinical record, and audit history. The product rules explicitly forbid inferring payment from any of these facts; a pending replacement is an entitlement, not a dated Agenda event. [CITED: docs/product/operational-flows.md#L164-L175] [CITED: docs/product/operational-flows.md#L334-L358]

The clinical slice exposes one initial fixed anamnesis from the authorized client context after registration. A clinician can fill it in Movune and print it, or print a blank form for handwritten signature. A successful private signed PDF upload attaches the copy or creates the external signed record without transcription. A separate Pain area may store a Movune-assessment baseline; the external PDF path starts at the first registered session. One primary progress per session and justified addenda preserve history. D-18/D-21 supply the private S3 server adapter, authorization, temporary access, audit and isolated tests. [CITED: docs/product/operational-flows.md#L59-L64] [CITED: docs/product/operational-flows.md#L344-L362] [CITED: docs/product/interface-architecture.md#L294-L305] [CITED: docs/privacy/privacy-decisions.md#L13-L21]

**Primary recommendation:** Deliver API-owned eligibility/consequences and clinical history in small vertical slices, release a new immutable generated client, then implement one protected contextual attendance surface that consumes only that release.

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|---|---|---|---|
| Final eligibility, frequency/credit reservation and standalone provenance | API / Backend | Database / Storage | The API is final authority; concurrent confirmation and unit-local consequence evaluation require one transactional persistence boundary. [CITED: docs/architecture/technical-foundations.md#L33-L47] |
| Replacement origin and expiry | API / Backend | Database / Storage | D-17/D-20 retain the immutable offer origin and derive same-chain continuity. D-22 retains standalone origin and expires one calendar month after cancellation. Issuance runs inside the existing scoped Agenda cancellation; final linked Agenda confirmation rechecks expiry and use. |
| Attendance, consumption and replacement transitions | API / Backend | Database / Storage | They are separate audited facts with authorization/time-window rules, not browser state. [CITED: docs/product/operational-flows.md#L344-L362] |
| Anamnesis, progress, pain and addenda | API / Backend | Database / Storage | Health data needs effective clinical authorization and append-only authorized history. [CITED: docs/privacy/privacy-decisions.md#L13-L21] |
| Signed-anamnesis PDF upload and read | API / Backend | Private AWS S3 | D-18/D-21 make upload and five-minute signed reads effective-scope operations. The API authorizes and audits them and the storage adapter binds the opaque object key to the clinical record's scope. [CITED: docs/architecture/technical-foundations.md#L99-L103] |
| Daily attendance/clinical workflow | Browser / Client | API / Backend | The browser preserves contextual interaction state and accessible feedback; it cannot decide eligibility or authority. [CITED: docs/architecture/technical-foundations.md#L33-L47] |
| Agenda timing, resource availability, cancellation history | API / Backend (Agenda) | Browser / Client | Phase 3 Agenda retains timing/availability ownership; Physiotherapy attaches consequences without redefining cancellation. [VERIFIED: .planning/phases/03-shared-agenda/03-VERIFICATION.md] |

## Project Constraints (from AGENTS.md)

- Treat the repository as a prototype reference, not a production implementation; do not describe it as production complete. [VERIFIED: AGENTS.md]
- Preserve organization isolation, explicit clinic/unit context, module enablement separate from permission, one administrative patient identity, specialty ownership, and separation of appointment/attendance/clinical/consumption/replacement/payment. [VERIFIED: AGENTS.md]
- Do not infer frequency from appointment count or invent auto-expansion, standalone conversion, billing, or plan-limit override. [VERIFIED: AGENTS.md]
- Do not use UI visibility as authorization; preserve server-side effective authorization, auditability, and sensitive-data boundaries. [VERIFIED: AGENTS.md]
- Keep clinical workflows Physiotherapy-specific; do not add a universal clinical form engine or infer anatomy from gender. [VERIFIED: AGENTS.md]
- Limit clinical file storage to the D-18/D-21 private signed-anamnesis PDF lifecycle. Preserve accessible semantic controls, keyboard operation, focus, contrast, labels, and text-plus-color feedback. [VERIFIED: AGENTS.md]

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
| `@aws-sdk/client-s3` and `@aws-sdk/s3-request-presigner` | Server PUT to a private S3 bucket and signature for a single scoped GET. | D-21 only, using exact AWS SDK `3.1165.0` to align with the existing Cognito/SES SDKs. Confirm registry provenance in the blocking checkpoint below. [CITED: https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-s3-request-presigner/] |
| Fastify content-type parser | Raw `application/pdf` body with a per-media byte limit. | Use the existing Fastify adapter with a bounded buffer parser. Leave the default limit in place for other request media types. [CITED: https://github.com/fastify/fastify/blob/main/docs/Reference/ContentTypeParser.md] |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|---|---|---|
| API-owned eligibility and audited facts | Browser-managed counters/local records | Rejected: it cannot enforce concurrent confirmation or effective clinical access. [CITED: docs/architecture/technical-foundations.md#L33-L47] |
| Fixed Physiotherapy record | Generic form engine | Rejected by scope: generic clinical behavior is unapproved. [CITED: docs/product/interface-architecture.md#L294-L305] |
| Private S3 adapter with AWS SDK signing | Browser-managed upload, public URL or custom signing | A server-mediated PDF upload bounds untrusted input and keeps AWS credentials private. The API issues a scoped, signed GET for 300 seconds only after authorization. [CITED: https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html] |

**Installation:** Plan 04-04 verifies the PDF contract and exact package provenance. Plan 04-09 may then add only the two AWS SDK packages below to the API. Plan 04-05 records the immutable generated-client release before Web consumes it in Plan 04-06.

## Package Legitimacy Audit

| Package | Registry | Age | Downloads | Source Repo | Verdict | Disposition |
|---|---|---|---|---|---|---|
| `@aws-sdk/client-s3@3.1165.0` | [npm](https://www.npmjs.com/package/@aws-sdk/client-s3) | Unverified by local probe | Unverified by local probe | [AWS release manifest](https://raw.githubusercontent.com/aws/aws-sdk-js-v3/v3.1165.0/clients/client-s3/package.json) | [SUS] | Verify exact npm release, integrity, publisher and official AWS repository at the blocking checkpoint before install. |
| `@aws-sdk/s3-request-presigner@3.1165.0` | [npm](https://www.npmjs.com/package/@aws-sdk/s3-request-presigner) | Unverified by local probe | Unverified by local probe | [AWS release manifest](https://raw.githubusercontent.com/aws/aws-sdk-js-v3/v3.1165.0/packages/s3-request-presigner/package.json) | [SUS] | Verify exact npm release, integrity, publisher and official AWS repository at the blocking checkpoint before install. |

The GSD npm probe could not resolve registry metadata from the planning environment. Both exact versions and package names are present in the official AWS release manifests and the server-side signing API is documented by AWS. Plan 04-04 requires independent npm provenance before Plan 04-09 changes the API lockfile.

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

Signed-anamnesis PDF upload / temporary read (D-18, D-21)
  -> server-side clinical authorization + scoped metadata + audit
  -> bounded PDF validation and private S3 PUT / five-minute presigned GET
  -> S3 object-level access events for actual retrieval in configured environments
```

### Recommended Project Structure

```text
movune-api/src/modules/physiotherapy/
├── physiotherapy.schema.ts        # strict transport parsing, no browser authority fields
├── physiotherapy.service.ts       # eligibility + consequence transitions
├── physiotherapy.repository.ts    # transaction, tenant predicates, append-only history
├── physiotherapy-document-storage.ts # clinical storage port and concrete private AWS S3 adapter
├── physiotherapy.controller.ts    # guarded OpenAPI-matched endpoints
├── physiotherapy.module.ts        # explicit dependencies on Agenda/access
└── *.test.ts                      # domain and HTTP authorization cases
movune-app/src/
├── api/physiotherapy-client.ts    # generated-client adapter only
├── components/physiotherapy/      # attendance + clinical contextual composition
└── physiotherapy/                 # presentation-only helpers and focused tests
```

### Pattern 1: Separate facts, explicit approved consequences

In the protected Agenda drawer, Pending can record Confirmed intent independently of consumption. Authorized Pending or Confirmed can record Present through an ordinary status action separate from explicit consumption, with at most one applicable consumption under D-04. Absent uses editable actual notice date and time in the unit zone and a guarded read-only preview of the consequence before confirmation. No-show requires confirmation and accepts an independent optional justification, which appears with the No-show status in both the authorized occurrence drawer and the registered client's attendance history. The separate late-absence or No-show exception requires an effective responsible professional or administrator and a justification. A granted exception returns a pending entitlement whose authorized action opens a linked draft. Attendance and grant recheck authority and consequence on the server. UI staff actions never automatically create progress, pain or financial facts. Plan 04-02 defines both operational context reads and the distinct generated mutations first. Plan 04-06 proves the protected transitions and error outcomes with RED/GREEN Playwright scenarios. Plan 04-10 extends the existing Agenda cancellation dialog with the D-17/D-20/D-22 outcomes. [CITED: docs/product/operational-flows.md §6.1] [CITED: docs/product/interface-architecture.md §12.1]

**What:** Persist occurrence linkage/origin, attendance, consumption, replacement, clinical entries, and audit history as distinct records. A service transition may atomically create only the explicitly allowed consequence. [CITED: docs/product/core-flows.md#L97-L103]

**When to use:** every schedule confirmation, attendance change, clinical save, pain save, replacement grant/use, and correction.

**Implementation rule:** The existing source-of-truth values are `"pending"`, `"confirmed"`, `"absent"`, `"no-show"`, and `"present"`; quote preserved verbatim from the operational rules. [VERIFIED: docs/product/operational-flows.md:346-348] Treat a consumption insert as idempotent by enforcing one applicable consumption per occurrence/eligible offer; do not encode money/payment in this module. [CITED: docs/product/core-flows.md#L99-L103]

### Pattern 2: Eligibility evaluator on effective consequences, in unit time

Plan 04-01 defines a single guarded Agenda context read, `GET /agenda/physiotherapy-context` (`agenda-physiotherapy-context`), before any handler. It scopes the occurrence or prebooking subject to the effective organization and unit and provides the canonical IANA zone and sole active offer or typed zero-offer outcome. Overlap is a typed conflict without candidate data. The read is provisional and never allocates. Plan 04-08 implements this contract, Plan 04-05 verifies it in the immutable release, and Plan 04-06 consumes its generated operation.

**What:** Compute a candidate occurrence’s period from the unit time zone, then evaluate the applicable association’s modality/validity/frequency-or-credits against pending reservations and effective consumption/replacement facts inside final confirmation. [CITED: docs/product/operational-flows.md#L176-L221]

**When to use:** existing Agenda single, contextual, recurring and linked replacement confirmations and pre-start scoped reschedule. Use the same repository transaction and a mandatory server-owned specialty policy. Treat old allocation as released only for the proposed reschedule calculation and retain it on any denial. [CITED: docs/product/operational-flows.md#L201-L203]

**Required branches:** full frequency or exhausted credits returns an explicit block; a replacement-linked cancellation releases the opportunity; no branch auto-creates standalone, payment, expansion, or exception. [CITED: docs/product/operational-flows.md#L200-L221]

**D-17/D-20 continuity:** Hold the immutable origin and offer-chain identity in the scoped eligibility/replacement facts. Derive active/lapsed state from the effective version in the same organization/unit/client/modality chain at the server's evaluation time. A successor active now keeps the entitlement available with no expiry. When effective eligibility lapses without an active renewal, derive the one-calendar-month window from offer expiry in the unit time zone and recheck inside final linked confirmation. Client-origin absence/no-show still uses the separate same-calendar-month rule. [CITED: docs/product/core-flows.md#Physiotherapy-V1-flow] [CITED: docs/product/operational-flows.md#L592-L596]

**D-22 standalone cancellation:** The same Agenda cancellation path delegates issuance of a standalone-origin entitlement to Physiotherapy. Persist the original occurrence, validated cause, standalone origin and server cancellation instant. Derive exactly one calendar month from that instant in the unit time zone and deny final confirmation at or after the cutoff even for an open draft. The entitlement keeps standalone provenance throughout. [DECISION: 04-CONTEXT.md D-22] [CITED: docs/product/product-overview.md#Validated-operational-rules] [CITED: docs/product/operational-flows.md §3.4]

**Administrative consumption reversal:** Under effective administrative permission, a separate justified operation appends a reversal no later than seven calendar days after the scheduled end and preserves the original movement and effective history. Late absence/no-show can retain justification without a replacement grant. [CITED: docs/product/operational-flows.md#L233-L236] [CITED: docs/product/operational-flows.md#L348-L362]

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
| Signed-anamnesis document lifecycle | Custom object signing or generic storage paths | Fixed private S3 adapter with effective-scope authorization, 10 MB PDF validation, `GetObjectCommand` with `getSignedUrl` for 300 seconds, and audit | D-18/D-21 cover private signed-anamnesis PDFs only. The API returns a read URL after authorization and recording an audit event. |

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

### Pitfall 4: Treating signed-PDF support as public storage or e-signature
**What goes wrong:** A health PDF is exposed by predictable/public access, stored outside effective scope, or represented as an electronic signature.

**How to avoid:** validate the PDF media type and bytes in the API with a hard 10 MB limit before S3 writes. D-21 uses opaque keys bound to effective organization, unit, module and clinical permission in the metadata. Use a private bucket with public access blocked, least-privilege workload credentials and five-minute presigned GETs. Record upload and read-grant decisions in the API audit. An authorized AWS environment must also record actual S3 `PutObject` and `GetObject` data events with restricted audit access. Protect signed URLs as temporary credentials and exclude bytes, clinical contents, object paths and signed URLs from application logs. Simulate document storage in automated tests with a process-isolated fake. [CITED: https://docs.aws.amazon.com/AmazonS3/latest/userguide/enable-cloudtrail-logging-for-s3.html]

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
| A2 | The concrete S3 adapter follows the existing AWS service-injection pattern. No S3 client or private PDF adapter is declared in the verified Phase 3 API source. | Architecture Patterns | Verify SDK package provenance before install. Tests inject synthetic storage or AWS SDK transport doubles. AWS connectivity and bucket controls are separate evidence for a configured, authorized environment. |
| A3 | The Phase 3 API unit table has no time-zone field, and the Agenda Web shell uses a fixed pilot display zone. Agenda professional IDs refer to resources, not authenticated memberships. | Architecture Patterns | Phase 04 provisions scoped server-side unit zones and professional-to-membership links additively, preserves unclassified history, and exercises authorization with synthetic fixtures. Existing units require verified configuration before Physiotherapy calendar rules can use them. |

## Resolved Phase Decisions

D-17 and D-20 define offer-backed replacement continuity. D-22 defines the separate standalone cancellation entitlement and cancellation-based expiry. D-19 defers post-limit recovery. D-18 and D-21 define the private signed-anamnesis PDF lifecycle and select AWS S3 for the concrete Phase 4 adapter. Registry provenance is checked before SDK installation. Production provisioning, real health data, malware handling, retention, backups and deletion propagation remain governed by the existing architecture and privacy decisions.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|---|---|---:|---|---|
| Node.js | API/client/app checks | ✓ | `v24.20.0` | — |
| pnpm | frozen install, test/build scripts | ✓ | `11.24.0` | — |
| Docker | PostgreSQL Testcontainers/migration tests | ✓ (CLI located) | Not probed with `docker info` | Use existing disposable migration suite; executor must verify daemon before running. |
| AWS S3 | Configured environment for real adapter access | Not accessed | AWS SDK v3 | Automated tests use isolated synthetic storage and SDK doubles. Live bucket/role/audit evidence requires a separately authorized environment. |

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
| PHYSIO-02 | Unit-local reservation/consumption/replacement eligibility, scoped active successor lookup and concurrent last-slot block | domain + PostgreSQL integration | `pnpm test -- physiotherapy-eligibility physiotherapy-http` | ❌ Wave 0 |
| PHYSIO-03 | Attendance, justification without replacement, administrative consumption reversal and transactional Agenda cancellation with offer-backed or standalone entitlement expiry | domain + HTTP integration | `pnpm test -- physiotherapy-attendance physiotherapy-http` | ❌ Wave 0 |
| PHYSIO-04 | Post-registration clinical authority, one initial anamnesis, both print paths, baseline and progress history, private S3 upload and five-minute read | API integration + browser | `pnpm test -- physiotherapy-clinical physiotherapy-storage physiotherapy-http physiotherapy-contract` and `pnpm exec playwright test test/physiotherapy.spec.ts --workers=1 --reporter=list` | ❌ Wave 0 |

### Sampling Rate

- **Per task commit:** affected API Vitest file(s), `pnpm api-client:check` after contract changes, and affected Playwright spec after Web flow changes.
- **Per wave merge:** API migration/integration slice plus Web `pnpm run typecheck && pnpm run build`.
- **Phase gate:** frozen installs, API typecheck/test/migration/client check, Web typecheck/build/Playwright, and manual keyboard/text-enlargement review of the protected clinical/attendance surface.

### Wave 0 Gaps

- [ ] `../movune-api/test/physiotherapy-eligibility.test.ts` — PHYSIO-01/02 consequence evaluation and concurrency.
- [ ] `../movune-api/test/physiotherapy-http.integration.test.ts` — PHYSIO-01/03/04 Agenda and clinical effective access and transactions.
- [ ] `../movune-api/test/physiotherapy-attendance.test.ts` — PHYSIO-03 attendance, D-17/D-20 continuity, D-22 standalone expiry and administrative consumption reversal.
- [ ] `../movune-api/test/physiotherapy-clinical.test.ts` — PHYSIO-04 registered-client clinical context, printing data, first baseline, single primary progress and immutable history.
- [ ] `../movune-api/test/physiotherapy-storage.test.ts` — D-21 private adapter, isolated PDF flows and audited 300-second signing.
- [ ] `../movune-api/test/physiotherapy-contract.test.mjs` — generated contract/client release and forbidden browser-authority fields.
- [ ] `../movune-app/test/physiotherapy.spec.ts` — protected contextual workflows, printing, accessibility and error recovery.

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
| Guessable or public clinical PDF | Information disclosure | Server-authorize upload and lookup before signing, bind private objects to effective scope, limit signed GET to 300 seconds, disable public access and audit the API grant and S3 object access. [CITED: docs/architecture/technical-foundations.md#L99-L103] |
| Scope substitution in offer chain | Tampering / Elevation | Enforce organization/unit/client/modality and chain in the effective successor lookup. Retain immutable origin evidence and re-evaluate under the final transaction. |

## Sources

### Primary (HIGH confidence)

- `docs/product/core-flows.md` — Physiotherapy facts, approved consequence paths, clinical history, frequency, replacement policy.
- `docs/product/operational-flows.md` — detailed eligibility, attendance, correction, replacement and Agenda-separation rules.
- `docs/architecture/technical-foundations.md` and `docs/privacy/privacy-decisions.md` — API/OpenAPI authority and health-document privacy boundary.
- Phase 3 integrated code and verification: Agenda/access/client-generator seams and observed commands.
- [AWS S3 JavaScript examples](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/javascript_s3_code_examples.html), [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) and [S3 object-level logging](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enable-cloudtrail-logging-for-s3.html).

### Secondary (MEDIUM confidence)

- [NestJS guards documentation](https://github.com/nestjs/docs.nestjs.com/blob/master/content/guards.md) — controller-scoped guard/DI pattern.
- [Zod 4.3.6 basics](https://github.com/colinhacks/zod/blob/v4.3.6/packages/docs/content/basics.mdx) — safe parsing behavior.

### Tertiary (LOW confidence)

- None.

## Phase Verification Follow-up

| Finding | Evidence and responsible boundary |
|---|---|
| Browser transport | The local preflight for the configured Web origin returned 204 while omitting the generated clients' Authorization header. The development Vite proxy lacked the Agenda and Physiotherapy API subpaths. Add an exact header allowlist entry and target only the API subpaths so the Web's `/agenda` entry still loads. The browser gate must prove both deployment-shaped CORS and same-origin development forwarding. [Vite server proxy](https://vite.dev/config/server-options#server-proxy) |
| Actual notice after scheduled end | The baseline ordinary attendance action window closes at the scheduled end. Approved D-23 and Operational Flows §6.1 distinguish first absence from D-03 correction. Effective administrators can preview and record a first post-end absence through the inclusive unit-local seven-day cutoff. Saving requires justification. Preview and final locked write share the approved authority and classify consequences using the actual notice timestamp. |
| PDF structural admission | The current validator accepts a matching header by itself. Verify classic, incremental, hybrid and supported xref streams. Bound section traversal and structural decoding, validate Index ranges and decoded entries, and resolve the effective Root to an indexed Catalog. Keep page/content streams opaque. Preserve private S3, the 10,000,000-byte ceiling, five-minute read and metadata-only audit under D-18/D-21. [Adobe PDF 32000-1 §§7.3.8, 7.5.4–7.5.8, 7.7](https://udp.adobe.io/document-services/docs/assets/35e4369068f86065372c18787171a17e/PDF_ISO_32000-1.pdf) |
| Named unit context and clinical provenance | The Web currently picks the first unit. In PostgreSQL, the initial anamnesis has one organization/client key with originating-unit bindings for addenda and private documents. Resolve the singleton only after effective permission and client linkage in the selected unit; keep original row bindings, origin-scoped mutations and selected-unit audit. Unit labels come from the effective membership projection. Web consumes generated contracts and presents the authorized choice. |
| Real browser environment | The existing Chromium suites intercept API responses. The new gate launches actual Vite, Chromium, Nest/Fastify and migrated disposable PostgreSQL from explicitly verified paths. Test exact loopback CORS and same-origin forwarding with resolved Vite config verified before credential entry, actual login and bearer actions, and independent direct-HTML coverage. Seed synthetic effective capabilities, named IANA-zoned units, memberships, client links, resources, professional links and D-05 eligibility facts. Use synthetic provider adapters and a per-run test document key. Phase 6 retains catalog, assignment and finance. |

The gap plans reuse the existing package stack. 04-15-SUMMARY records the exact packed candidate and its source/digests. 04-16 installs and builds it from the verified tarball in a disposable App copy before tests or typecheck. 04-18 completes the protected scope guards in that copy and records the cumulative App source digest and intercepted regression results for 04-17's real integrated gate. Separate authorization and immutable `04-15-RELEASE.json` tie the eventual registry version and integrity to the replacement Web pin.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — versions and release/toolchain seams read from integrated manifests/scripts; framework use cross-checked with official Context7 docs.
- Architecture: HIGH — locked Phase 4 decisions and canonical product/architecture documents directly define it.
- Pitfalls: HIGH — derived from explicit scope boundaries and tested Phase 3 integration conventions.

**Research date:** 2026-11-17
**Valid until:** 2026-12-17 for stable project-internal contracts; refresh if Phase 3 integration base changes.
