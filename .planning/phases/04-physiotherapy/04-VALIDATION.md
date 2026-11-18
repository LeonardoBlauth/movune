---
phase: "04"
slug: "physiotherapy"
status: planned
nyquist_compliant: true
wave_0_complete: false
created: "2026-11-17"
---

# Phase 04 — Validation Strategy

Every result below is pending until its command is observed during execution on isolated synthetic data. Record failing focused tests before implementing each behavior and their GREEN results afterward.

## Test Infrastructure and Sampling

| Boundary | Execution command |
|---|---|
| API focused tests | `pnpm --dir ../movune-api-phase3 test -- physiotherapy-eligibility physiotherapy-http physiotherapy-attendance physiotherapy-clinical physiotherapy-storage physiotherapy-contract` |
| Existing Agenda regressions | `pnpm --dir ../movune-api-phase3 test -- agenda-http agenda-recurrence agenda-joint-confirmation agenda-web-contract-gap` |
| API release gate | `pnpm --dir ../movune-api-phase3 run verify:frozen`, `pnpm --dir ../movune-api-phase3 test`, `pnpm --dir ../movune-api-phase3 run db:migrate:test`, `pnpm --dir ../movune-api-phase3 run api-client:check`, `pnpm --dir ../movune-api-phase3 run typecheck`, `pnpm --dir ../movune-api-phase3 run build` |
| Web focused tests | `$env:PLAYWRIGHT_PORT='4310'; pnpm --dir ../movune-app-phase3 test -- physiotherapy.spec.ts` |
| Web regression and release gate | `pnpm --dir ../movune-app-phase3 test -- agenda.spec.ts`, `pnpm --dir ../movune-app-phase3 run verify:frozen`, `pnpm --dir ../movune-app-phase3 run typecheck`, `pnpm --dir ../movune-app-phase3 run build` |
| Exact client release | Plans 04-01 and 04-04 respectively verify Agenda and signed-PDF contracts before handlers in 04-08 and 04-09. Plans 04-02 and 04-03 verify each operational and clinical contract before implementation. Plan 04-05 validates the integrated contract, regenerates the final versioned client, obtains human authorization and records matching commit, tag, exact version and registry evidence in immutable `04-05-RELEASE.json`. Plan 04-06 verifies and consumes that exact release before changing Web dependencies. |

Paths are relative to the planning repo. Complete the worktree preflight below before the first phase command. Run each focused check after its task, migration/type/build after an additive migration and drift checks after contract changes. A nonzero result, no matching tests, migration failure, stale client or unresolved package version fails the gate.

## Execution Worktree Preflight

Before executing any plan, prepare the integrated Phase 3 API and App worktrees on their respective `dev` baselines. From the planning repo, verify both targets and record their absolute paths, repository identities, branch names and full base commits in the execution log.

| Repository | Integrated worktree | Verified minimum Phase 3 commit |
|---|---|---|
| API | `../movune-api-phase3` | `ee6c9a5` |
| App | `../movune-app-phase3` | `f094f1e` |

1. For each path, run `git -C <path> rev-parse --show-toplevel`, `git -C <path> branch --show-current`, `git -C <path> rev-parse HEAD` and `git -C <path> status --short`. Confirm it is the expected API or App repository and that the prepared base is `dev`, with unrelated work preserved.
2. Run `git -C <path> merge-base --is-ancestor <verified-phase3-commit> HEAD` for each row and require exit code zero. Confirm the integrated evidence in [Phase 3 verification](../03-shared-agenda/03-VERIFICATION.md). Record an alternate worktree path only after verifying the same repository and integrated `dev` ancestry and then use that verified path in all plan commands and file references.
3. If the Git workflow uses a Phase 04 topic branch, base it on the recorded integrated `dev` commit. Before each plan, verify the actual execution branch and `git -C <path> merge-base --is-ancestor <recorded-dev-commit> HEAD`. On a missing worktree, wrong repository/branch, failed ancestry check or unrelated changes that make execution unsafe, stop and resolve the workspace before running pnpm, applying a migration or editing implementation files. The sibling `../movune-api` and `../movune-app` paths were on unrelated feature branches at planning time.

## Wave 0 Coverage Required Before GREEN

| Planned test artifact | Plans | Required deterministic cases |
|---|---|---|
| `../movune-api-phase3/test/physiotherapy-eligibility.test.ts` | 04-08 | Active/expired/full eligibility, scoped immutable chain, cancellation-independent offer identity, explicit standalone origin, unit-local allocation and concurrent last-slot rejection, zero/one active offer derivation or typed overlap without choice or fallback, missing canonical modality denial, and preservation of legitimate generic reservations. |
| `../movune-api-phase3/test/physiotherapy-http.integration.test.ts` | 04-08, 04-02, 04-03, 04-09, 04-05 | Exercise the 04-01 agenda-physiotherapy-context read for scoped occurrence and booking subjects, canonical IANA unit zone, typed absent-offer and overlap, and no writes. Exercise actual Agenda list, single create, contextual confirmation, recurrence, reschedule and cancellation guard/scope paths. Verify canonical modality, distinct zero-offer and overlap denials, generic classification, pre-start availability and denial at or after start. Prove the distinct authorized D-02 grant with required reason, reception denial, pending linked-draft operations, and a justified No-show with no entitlement in both scoped histories. Prove actual guarded Confirmed, ordinary Present, absence preview and confirmation, and No-show actions with replay, state and applicable consumption assertions, independent justification and authenticated history, while allowance, consumption, clinical and payment facts remain independent. Exercise bypass, replay and cross-scope attempts, and assert original occurrence, capacity, selected series, client, allocation, audit and treatment facts survive denied scheduling. Prove guarded registered-client clinical and document routes using isolated fake storage. |
| `../movune-api-phase3/test/physiotherapy-attendance.test.ts` | 04-02 | Three-hour inclusive boundary, late/no-show defaults and justified dispositions without automatic grants, attention at end, explicit Pending-to-Confirmed with independent consequences and ordinary Present distinct from explicit consumption, read-only early and late absence preview, Pending/Confirmed to Absent or No-show, and authoritative consequences/history, immutable correction and admin reversal, explicit Pending/Confirmed-to-Present consumption once, Present replay idempotence and Absent/No-show rejection, authorized replacement removal/extension requiring a new date, linked-use atomicity, exact D-17/D-20 and D-22 deadlines. |
| `../movune-api-phase3/test/physiotherapy-clinical.test.ts` | 04-03 | Explicit permission, one initial record after registration and one primary progress per session, both authorized print data modes, original-linked and attributed pain addenda with required justification, Movune baseline vs external first-session timeline, 0–10 snapshots and the first applicable pain record’s single D-04 consequence without created progress. |
| `../movune-api-phase3/test/physiotherapy-storage.test.ts` | 04-09 | Isolated fake and SDK doubles cover valid PDF size boundary, type/bytes, private scoped conditional upload, retry/digest/failure, external signed state, authorization/audits, 300-second private signing and no public/guessable object exposure. |
| `../movune-api-phase3/test/physiotherapy-contract.test.mjs` | 04-01–04-05 | Define each slice’s OpenAPI operations and schemas before handlers, add matching contract assertions, regenerate committed types and check drift. Verify combined Agenda, operational, clinical and PDF contracts and final matching generated version with no browser authority or finance DTOs in 04-05. Require the original agenda-physiotherapy-context operation ID, subject params/guard, canonical IANA zone, typed sole-offer/absent-offer/overlap outcomes, D-14 reschedule availability and distinct 04-02 attendance, absence-preview, replacement-exception and client operational context operations. |
| `../movune-app-phase3/test/physiotherapy.spec.ts` | 04-06, 04-10, 04-07 | Real Agenda/registered-client entry points, scoped generated payloads, server-derived sole offer and typed overlap without a chooser or fallback, D-14 just-before/exact-start/after-start availability and stale open draft, RED/GREEN scenarios for Pending to Confirmed with intent only, ordinary Present versus explicit consumption, Pending/Confirmed to Absent with edited actual notice and preview before confirm, Pending/Confirmed to No-show with independent justification and confirmation, the same No-show and reason in the drawer and registered-client attendance history with no entitlement in the no-grant case, responsible professional/admin grant with required justification and linked pending draft, reception denial and stale-permission failure, API status/consequences/scoped history and no automatic clinical or financial effects, correction and explicit consumption, pending replacement removal and required-date extension, eligibility/expiry/reversal outcomes, actual Agenda cancellation by cause with offer-backed/standalone provenance, denial/draft retention, authorized filled/blank printing, no-transcription external PDF, clinical role isolation, one primary, original-linked pain addenda and initial pain without created progress, and read/expiry recovery with synthetic destinations. |

## Requirements Traceability

| Requirement | Planned evidence | Plans / waves |
|---|---|---|
| PHYSIO-01 | Guarded Agenda creation, contextual confirmation, finite recurrence and ordinary reschedule enforce a server-derived sole active offer or explicit standalone origin. Typed overlap blocks the operation. API and browser verify action availability at the start boundary. | 04-01/W1, 04-08/W2, 04-02/W3, 04-05/W7, 04-06/W8, 04-10/W9 |
| PHYSIO-02 | Transactional unit-local effective allocation blocks last-slot race and denied/scope-invalid changes. Replacement and reversal affect only the applicable allocation. | 04-01/W1, 04-08/W2, 04-02/W3, 04-05/W7, 04-06/W8, 04-10/W9 |
| PHYSIO-03 | Explicit Pending-to-Confirmed records intent only. Attendance, absence/no-show, correction, consumption reversal and traceable D-17/D-20/D-22 replacement from the actual Agenda cancellation preserve independent facts, including final expiry denial. Both authorized histories show justified No-show without a grant; the separate authorized exception requires a reason and issues a pending entitlement with a linked draft. | 04-02/W3, 04-03/W4, 04-05/W7, 04-06/W8, 04-10/W9 |
| PHYSIO-04 | Registered-client clinical workflow, one anamnesis with filled/blank printing or external signed PDF, one primary session progress, addenda and baseline/history, private S3 upload/read and denied roles. | 04-03/W4, 04-04/W5, 04-09/W6, 04-05/W7, 04-07/W10 |

## Locked Decision Traceability

| Decision | Deterministic validation planned | Plans |
|---|---|---|
| D-01 | Eligible early notice creates one pending replacement; only the linked final Agenda confirmation uses it. Same-calendar-month client-origin expiry requires authorized remove or explicit manual extension. | 04-02, 04-05, 04-06, 04-10 |
| D-02 | Actual notice is used with exactly three hours eligible. Reception records actual notice but cannot grant a late/no-show exception. Justification can stand alone and remains visible with No-show in the occurrence drawer and client attendance history without an entitlement. The responsible professional or authorized administrator can explicitly grant with a required nonblank reason, then open the linked draft while the entitlement remains pending. | 04-02, 04-05, 04-06 |
| D-03 | Creator/responsible professional corrects through scheduled end, admin through seven calendar days with justification and immutable prior value, actor, time, reason. Distinct admin-only consumption reversal has the same seven-day bound and preserves the original movement without payment or entitlement effects. | 04-02, 04-05, 04-06 |
| D-04 | Present, progress, first applicable pain or explicit consumption transitions only Pending or Confirmed to Present and records at most one consumption, without creating payment. Replays are idempotent and Absent/No-show denies the action. The first pain save never creates progress. | 04-02, 04-03, 04-06, 04-07 |
| D-05 | Eligibility/version schemas have only minimum modality, validity, frequency/credit and origin facts. Server derives zero or one active record per authorized organization, unit, client and modality. Overlap fails with no choice, fallback or monetary effect. Catalog, offer assignment/renewal, payment and payment reversal remain outside the Phase 04 contract. | 04-01, 04-08, 04-05 |
| D-06 | Full plan or package returns a typed block without standalone conversion, charge or recovery action. | 04-01, 04-08, 04-05, 04-06 |
| D-07 | Pending/consumed/released/reversed facts plus unit time zone determine allocation. All original state remains on denied reschedule or recurrence. | 04-01, 04-08, 04-02, 04-05, 04-06 |
| D-08 | Authorized standalone path persists its own origin, independently of offer or payment. No inference is allowed from missing/exhausted offer. | 04-01, 04-08, 04-05, 04-06 |
| D-09 | One initial anamnesis after client registration, optional to registration, protected filled/blank print for handwriting, Signature pending until attached signed PDF or external without transcription. | 04-03, 04-04, 04-09, 04-05, 04-07 |
| D-10 | Every clinical read/write and print request requires explicit clinical permission with effective org/unit/client scope; reception and admin-only receive no clinical data. | 04-03, 04-04, 04-09, 04-05, 04-07 |
| D-11 | Authorized justified corrections of anamnesis, progress and pain append addenda linked to the original, with actor/date/reason and the unchanged original in chronological history. | 04-03, 04-05, 04-07 |
| D-12 | Pain uses dated 0–10 anatomical snapshots without gender inference. Movune assessment may establish a separate baseline; external PDF starts at first registered session. | 04-03, 04-05, 04-07 |
| D-13 | Existing Agenda context links occurrence, attendance, progress, pain and applicable consumption. Agenda owns timing. Contextual attendance confirmation independently records Pending to Confirmed. API and Web test every operational status. | 04-02, 04-03, 04-06, 04-07 |
| D-14 | Only pre-start ordinary reschedule revalidates resources and allowance in one scoped transaction. The Web uses server-returned availability and disables ordinary remarcação from the scheduled start before submit, including stale/open drafts. The normal pre-start Agenda route remains available. Rejection retains original state. | 04-01, 04-08, 04-05, 04-06 |
| D-15 | Pending at scheduled end gives attention for human review with no automatically recorded no-show. | 04-02, 04-05, 04-06 |
| D-16 | Dated optional one-primary-session progress can create only the applicable single attendance/consumption consequence. History and justified addenda preserve original. | 04-03, 04-05, 04-07 |
| D-17 | Existing scoped cancellation of an offer-backed occurrence attributable to the clinic or its responsible professional grants the offer-origin entitlement with cause/history. Active related offer or effective same-chain renewal keeps expiry null. Unrenewed offer lapse allows one calendar month after offer expiry in the unit time zone. The normative sources carry the same offer-backed origin rule. | 04-01, 04-02, 04-05, 04-06, 04-10 |
| D-18 | Server scope and clinical permission guard PDF validation, private storage and non-guessable temporary reads; access is audited and bytes, keys and URLs stay out of audit/logs. | 04-04, 04-09, 04-05, 04-07 |
| D-19 | A frequency/credit denial exposes explanation only, with no automatic or manual workaround. | 04-01, 04-08, 04-05, 04-06 |
| D-20 | Same-chain effective successor keeps null expiry; future/out-of-scope rows do not. Original IDs remain immutable. An unrenewed lapse has an exclusive cutoff even for an open draft. | 04-01, 04-08, 04-02, 04-05, 04-06, 04-10 |
| D-21 | SDK doubles and isolated storage prove private scope-bound S3 put and 300-second signed GET after fresh authorization and successful audit. Exactly 10,000,000 bytes is allowed; one more or invalid PDF is rejected before storage. | 04-04, 04-09, 04-05, 04-07 |
| D-22 | Product Overview, Core Flows, Operational Flows and Interface Architecture distinguish standalone from offer-backed origin. Existing scoped Agenda standalone cancellation emits one entitlement with persisted standalone origin, cause and cancellation instant. Unit-local calendar month, including month-end clamp, defines cutoff. Accept before cutoff and deny exactly at or after, including stale drafts, with no slot or use mutation and no offer, chain, finance or conversion. | 04-01, 04-08, 04-02, 04-05, 04-06, 04-10 |

## Plan and Gate Map

| Wave | Plan | Deterministic gate | Status |
|---|---|---|---|
| 1 | 04-01 Agenda contract | Agenda scheduling, guarded context read and availability contract, generated drift, persistence approval and D-17/D-20/D-22 normative consistency | ⬜ pending |
| 2 | 04-08 Agenda eligibility | Existing guarded Agenda routes and rollback, shared context operation subject scope and IANA zone, sole active offer or typed overlap, D-14 server boundary, additive 0013 migration and regression checks | ⬜ pending |
| 3 | 04-02 operational lifecycle | Operational contract and drift, distinct ordinary attendance, absence preview, authorized client and occurrence history and status matrix, justified D-02 grant with pending linked draft and reception denial, actual Agenda cancellation, D-17/D-20/D-22 expiry and separate audited consumption reversal | ⬜ pending |
| 4 | 04-03 clinical boundary | Clinical slice contract and drift, additive 0014 test migration, scoped after-registration workflows, singleton and append-only history tests | ⬜ pending |
| 5 | 04-04 signed-PDF contract | All three signed-PDF contracts and generated drift, blocking AWS SDK provenance and private storage configuration documentation | ⬜ pending |
| 6 | 04-09 private signed PDFs | Verified SDK install and frozen lockfile, isolated S3/HTTP fake and SDK-double upload, external creation and private read | ⬜ pending |
| 7 | 04-05 contract and immutable release | Full API gate, generated-client drift, human approval, verified exact publication and immutable release record | ⬜ pending |
| 8 | 04-06 operational Web | Exact pin and frozen lockfile, real Agenda and registered-client entry points, time-bound remarcação, protected Confirmed, ordinary Present, previewed Absent, justified No-show in both authorized histories without a grant, authorized exception with mandatory reason and pending linked draft, reception denial | ⬜ pending |
| 9 | 04-10 Agenda cancellation Web | Existing cancellation dialog, D-17/D-20 attribution, offer provenance and effective expiry, D-22 cancellation-based deadline, linked draft and typed stale denial | ⬜ pending |
| 10 | 04-07 clinical Web | Client-context printing, clinical access, immutability, PDF pain/progress Playwright and Web gates | ⬜ pending |

## Multi-Source Coverage Audit

| Source | Scope | Plans | Status |
|---|---|---|---|
| GOAL | ROADMAP Phase 04 scheduling, documentation and traceable daily reconciliation with separated facts | 04-01–04-10 | COVERED |
| REQ | PHYSIO-01/02/03/04, with execution evidence in Requirements Traceability | 04-01–04-10 | COVERED |
| RESEARCH | Agenda/controller and effective eligibility transactions, unit-time locks and provenance | 04-01, 04-08, 04-02, 04-05, 04-06, 04-10 | COVERED |
| RESEARCH | Separate attendance, consumption, reversal, replacement and audit history, correction authority and human attention | 04-02, 04-05, 04-06, 04-10 | COVERED |
| RESEARCH | Registered-client clinical scope, fixed form and print, one primary progress, immutable addenda and dated pain baseline/history | 04-03, 04-05, 04-07 | COVERED |
| RESEARCH | Isolated private S3 SDK, bounded PDF DTO/parser, provenance, 300-second GET and audit, deployment separation | 04-04, 04-09, 04-05, 04-07 | COVERED |
| RESEARCH | Contract-first OpenAPI slices, generated types, integrated release validation, matching immutable publication, exact Web pin, accessible context and deterministic/manual evidence | 04-01–04-10 | COVERED |
| CONTEXT | D-01 through D-22, each mapped to executable evidence in Locked Decision Traceability | 04-01–04-10 | COVERED |

## Manual Judgment Boundaries

| Boundary | Why automated checks are insufficient | Manual review before sign-off |
|---|---|---|
| Clinical correctness | Tests can prove structure, access, append-only history, and stated states; they cannot validate clinical adequacy of progress, pain anatomy, or anamnesis wording. | A qualified clinical reviewer assesses synthetic examples for clarity, adequacy, and whether terminology avoids clinical inference beyond entered facts. |
| PDF/privacy communication | Synthetic tests prove validation, authorization, audit, exact signing configuration and access presentation. Live bucket policy and actual S3 object-level events require a separately authorized environment. | Privacy/clinical owner verifies authorized filled/blank print paths, the Signature pending and external signed states and the ephemeral handling of document URLs. Any live verification uses a private bucket with public access blocked, least-privilege IAM and restricted PutObject/GetObject data events. |
| Accessibility and responsive ergonomics | Playwright can assert labels, focusable controls, alert/error paths and keyboard scenarios, but cannot judge screen-reader clarity, enlarged-text composition, contrast, or touch ergonomics fully. | Test protected attendance and clinical surfaces keyboard-only, with visible focus, screen-reader output, 200% text enlargement, narrow viewport, and non-color-only status/error interpretation. |
| Operational wording | Tests distinguish typed blocked/attention/denied states; they cannot decide if staff interpret the wording safely in a clinic. | Reception and responsible professional review synthetic absence, replacement, late exception, pending-end, and blocked-limit messages for clarity and absence of finance/clinical implication. |

## Sign-off Conditions

- [ ] Integrated API and App Phase 3 dev baselines, actual execution branches and worktree paths are verified and recorded before any implementation command.
- [ ] Every RED test artifact has observed failing-before and GREEN-after results on isolated synthetic data.
- [ ] Both additive migrations run through the disposable API migration gate. Regression tests prove no partial changes or bypass via direct Agenda operations.
- [ ] The complete API and client-generation gates pass before approval and publication. The Web exact pin matches the immutable Plan 04-05 release record.
- [ ] Web frozen install, Agenda and Physiotherapy Playwright regressions, typecheck and build pass. Observe the authorized exception, reception denial, linked draft, and justified No-show without a grant in both existing histories.
- [ ] The manual clinical, privacy, print, accessibility and operational wording judgments are recorded with synthetic examples. Live verification requires separate environment authorization.

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky.*
