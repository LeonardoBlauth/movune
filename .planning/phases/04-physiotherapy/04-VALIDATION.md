---
phase: "04"
slug: "physiotherapy"
status: gaps_planned
nyquist_compliant: true
wave_0_complete: false
created: "2026-11-17"
---

# Phase 04 — Validation Strategy

Record failing focused tests before implementing each gap and the corresponding GREEN results on isolated synthetic data. Phase completion requires the integrated browser gate in addition to the isolated API and intercepted browser suites.

## Observed Baseline and Open Verification Gaps

| Evidence | Observed baseline | Open gate |
|---|---|---|
| API integration and client generation | Plan 04-05 reports 219 API tests across 60 files, 89 focused tests, disposable migration, frozen install, generated-client drift, typecheck and build. The original immutable package is `0.1.9-physiotherapy.0`. See [04-05 summary](04-05-SUMMARY.md) and [release record](04-05-RELEASE.json). | Re-run on the gap candidate after 04-11 through 04-15. |
| Chromium with intercepted responses | Plan 04-06 observed 30 cases, 04-10 observed 37, and 04-07 observed 50 combined Agenda, Clients and Physiotherapy cases, including synthetic print and reflow review. These runs verify Web handling of simulated API outcomes. See [04-06](04-06-SUMMARY.md), [04-10](04-10-SUMMARY.md) and [04-07](04-07-SUMMARY.md). | Retain these regressions and run the real API plus Web gate in 04-17. |
| Browser transport | The phase verifier observed a local HTTP 204 preflight to the configured Web origin whose allow-headers omitted Authorization. The Vite proxy source also omitted the Agenda and Physiotherapy API subpaths. | 04-11 adds focused RED/GREEN tests. 04-17 must observe Chromium through both exact-origin CORS and the same-origin proxy. |
| Attendance | The baseline ordinary-action window denies absence preview and recording after scheduled end. The product owner approved the first-absence matrix in D-23 and Operational Flows §6.1. | 04-12 verifies clock, role, actual notice, mandatory post-end justification and stale confirmation. 04-16 and 04-17 verify the protected drawer and real browser integration. |
| Private signed PDFs | Plan 04-09 verified bounded upload, scoped key binding, isolated storage, and five-minute reads. Its structural check was the magic header, including success fixtures with header plus arbitrary bytes. See [04-09 summary](04-09-SUMMARY.md). | 04-13 verifies xref Index and decoded span, indexed catalog resolution, malformed and truncated cases, and the exact byte limit with private isolated storage. |
| Active unit and registered-client anamnesis | Web source chooses the first accessible unit. The record constraint is unique by organization/client, while the read binds the record to its original unit. An authorized linked unit can therefore see a false empty state. | 04-14 proves the singleton and privacy controls. 04-15 and 04-16 deliver labels, explicit selection and scoped UI. |
| Delayed protected callbacks | Booking, occurrence history/cancellation, replacement and clinical history have post-await UI or shared cache effects. Several existing keys omit session generation. | 04-18 proves that settled prior-scope reads and mutations cannot change the current route, state, feedback or cache across a unit change or a same-subject relogin. |
| Real integrated Chromium with isolated providers | 04-17 observed eight passing cases, four per project, using Nest/Fastify and migrated disposable PostgreSQL with synthetic identity and private storage adapters. | Live Cognito, S3 and CloudTrail verification remain separately authorized manual boundaries. |
| PDF structural field types | The reader collapses literal/hex strings, booleans and reals into PDF null, and structural filter and predictor paths can treat malformed values as defaults. | 04-19 proves typed rejection on both upload modes and preserves valid decoder behavior. |
| D-23 attendance reopen | The current status can return to Pending or Confirmed after formal correction of prior finalized attendance. Current-status eligibility alone lets the ordinary first-absence path attempt to replay its consequence. | 04-20 proves history-aware preview and recording denial, formal correction and exact durable consequence counts. |
| Audited selected-unit document reveal | The controller's effective access snapshot can precede a change in unit assignment, organization capability or role grant. | 04-21 proves transaction-scoped authorization, revocation ordering and minimum necessary audit. |
| Linearized PDF structure | A valid linearized base links the first-page xref forward to the main xref, whereas ordinary incremental revisions link backwards. | 04-22 proves the bounded Annex F exception, ordinary revision behavior and no durable effects on invalid input. |
| PDF parsing and database lock duration | Structural parsing and fingerprinting currently run after the upload reservation obtains write locks. | 04-23 proves off-lock parsing and fresh authorization, target and byte binding, and reruns the synthetic integration gate on the corrected API. |

## Test Infrastructure and Sampling

| Boundary | Execution command |
|---|---|
| API focused tests | `pnpm --dir ../movune-api-phase3 test -- physiotherapy-eligibility physiotherapy-http physiotherapy-attendance physiotherapy-clinical physiotherapy-storage physiotherapy-contract` |
| Existing Agenda regressions | `pnpm --dir ../movune-api-phase3 test -- agenda-http agenda-recurrence agenda-joint-confirmation agenda-web-contract-gap` |
| API release gate | `pnpm --dir ../movune-api-phase3 run verify:frozen`, `pnpm --dir ../movune-api-phase3 test`, `pnpm --dir ../movune-api-phase3 run db:migrate:test`, `pnpm --dir ../movune-api-phase3 run api-client:check`, `pnpm --dir ../movune-api-phase3 run typecheck`, `pnpm --dir ../movune-api-phase3 run build` |
| Web focused tests | `$env:PLAYWRIGHT_PORT='4310'; pnpm --dir ../movune-app-phase3 test -- physiotherapy.spec.ts` |
| Web regression and release gate | `pnpm --dir ../movune-app-phase3 test -- agenda.spec.ts`, `pnpm --dir ../movune-app-phase3 run verify:frozen`, `pnpm --dir ../movune-app-phase3 run typecheck`, `pnpm --dir ../movune-app-phase3 run build` |
| Protected callback regressions added by 04-18 | `pnpm --dir "$env:PHASE04_APP_DIR" exec playwright test agenda.spec.ts physiotherapy.spec.ts --grep 'protected scope' --reporter=list`. Require named RED/GREEN scenarios in both transitions for booking, cancellation/history, replacement and clinical history/progress, including delayed cache continuations and positive current-scope actions. |
| Integrated Chromium gate added by 04-17 | From the verified path handoff, run `pnpm --dir "$env:PHASE04_APP_DIR" exec playwright test --config playwright.physiotherapy-integration.config.ts --workers=1 --reporter=list`. Require four passed cases per project for `cors` and `proxy`, eight total, no skips. The transport subset runs three cases per project. |
| Corrected API and integrated Chromium gate added by 04-23 | Verify and export `PHASE04_PNPM_CLI` using the PowerShell setup below. Run `python -B "../.tmp-phase04-app-0416-evidence/04-23-preflight.py"` before the full API release gate, including `verify:frozen`. In the same PowerShell session run `node "$env:PHASE04_PNPM_CLI" --dir "$env:PHASE04_APP_DIR" exec playwright test --config playwright.physiotherapy-integration-04-23.config.ts --workers=1 --reporter=list`. Each project must pass the corrected preflight before API/Vite/browser startup. Require four named passes per project, eight total with zero skips, and reverify provenance after teardown. |
| Exact client release | The baseline 04-05 publication is recorded in immutable `04-05-RELEASE.json` and consumed by 04-06. For gap closure, 04-15-SUMMARY identifies the locally packed candidate. The later authorized immutable `04-15-RELEASE.json` binds the replacement pin to the approved API commit, tag, exact registry version and integrity. |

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

### Gap Execution Preflight

For 04-11 through 04-18, retain the Phase 3 ancestry checks and preserve prior Phase 04 delivery. The observed topic baselines are API `agent-phase4-physiotherapy-api` at `55d908744669562f3bd06828492fb2b519632b2d` and App `agent-phase4-physiotherapy-app` at `97feaa7f4c5a0fe1a81f9ae6b4eead6ad45257ea`. Verify those commits are ancestors of the chosen execution heads and record actual commits and absolute worktree paths. For command examples in the table, use the verified paths in place of sibling placeholders.

04-15-SUMMARY records the verified API worktree, source commit, tarball path, package version, SHA-256 and SHA-512 SRI. Before App tests or typecheck, 04-16 installs that digest-verified package in a disposable App copy and builds with it. Record both absolute execution paths, source commits, approved source diff digest and installed artifact provenance in 04-16-SUMMARY for 04-18. Use the same `PHASE04_API_DIR` and `PHASE04_APP_DIR` for 04-18, which rechecks the provenance and records the updated cumulative App source digest and regression results in 04-18-SUMMARY. Verify that updated handoff and exact installed client before 04-17 startup. Published registry evidence is recorded after separate authorization in `04-15-RELEASE.json`.

Confirm Docker/Testcontainers, available loopback ports and Chromium. The harness uses a disposable migrated PostgreSQL, synthetic seeded prerequisites, injected identity and private storage adapters, and an ephemeral synthetic client document key. Vite excludes dotenv and inherited origin/proxy settings. Verify resolved loopback origin and upstream before entering credentials. Check guarded SPA navigation after login in both transport modes and assert direct HTML independently in a fresh browser context.

### Observed 04-17 local integration

On 2026-11-21, eight cases passed in 24.0 seconds with zero skips. The run used Chromium 158.0.8127.18, Node 24.20.0, pnpm 11.24.0 and Docker Desktop 29.9.3. Each project migrated its own disposable PostgreSQL 16 Alpine database. The API connected on loopback, and both projects shut down cleanly. The post-run checks found no labeled test database containers or listeners on the four dedicated ports.

| Input | Observed provenance |
|---|---|
| API execution path | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-api-phase3` at commit `bddd459e77ed5d1a64b54aefdfbdd915e81111ad` and tree `6410619b588ea223da7f7180d89275aad1decaf0`. All 187 tracked working blobs matched the [04-15 candidate](04-15-SUMMARY.md). |
| App execution path | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/.tmp-phase04-app-0416` at base `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e`. The original [04-18 cumulative handoff](04-18-SUMMARY.md) retained SHA-256 `1451421e1c31dc4f058de410ed4de1cc8578e527c2aaa92a3449f361508fd3bc`. |
| Client | `@leonardoblauth/movune-api-client@0.1.10-physiotherapy.0`. The archive matched SHA-256 `3eefdc1319d1ee9ca1e96c010ccf9191768731f504d9687c15836fcdb6f6c121` and the 04-15 SRI. The lockfile and all seven installed files matched the original candidate. |
| Reviewed additions | The startup verifier accepted only the two named API harness files and three named App harness files. The manifest `04-17-harness-hashes.json` has SHA-256 `72d1aeaeccb46710c01963a1021b3a4ce2981a4d35070b9cb43ce1827a69f6f8`. |

| Observed case | CORS | Proxy |
|---|---|---|
| Login and guarded Agenda navigation | The browser used Web `127.0.0.1:4317` and API `127.0.0.1:4318`. The real login POST, bearer identity context and seeded Agenda JSON succeeded without an SPA document reload. | The browser used Web `127.0.0.1:4417` and reached API `127.0.0.1:4418` through the Vite proxy. The same login, identity and Agenda checks passed. |
| Transport evidence | A browser Authorization preflight returned 204 with the exact allowed origin and header. A separate unconfigured origin received no CORS grant. | The real upstream listener observed an unchanged Agenda GET, unit query and bearer scheme from the same-origin browser request. |
| Direct Agenda shell | A fresh browser context received the Vite HTML shell from `/agenda`. | A fresh browser context received the Vite HTML shell from `/agenda`. |
| Critical workflow | One eligible visit persisted. A second visit returned 409 for exhausted allowance. Reception was denied post-end preview and clinical access. The administrator previewed and saved the first absence with a reason, actual notice time and attributed history. The linked unit reopened the same anamnesis. The unlinked unit received 403 and malformed PDF bytes received 422 with zero storage calls. | The same scheduling, attendance, scope and PDF assertions passed. |

The report is `.tmp-phase04-app-0416-evidence/04-17-critical-run-3.log` in the workspace, SHA-256 `845d6868d5c226d62fb0d140c8774dd0e19519468fd11e7709b37fcd3f5ab700`. The 148 passing 04-18 scope-transition cases are separate intercepted-response evidence. Immutable publication and durable App checks await `04-15-RELEASE.json`.

### Security review verification

Plans 04-19 through 04-23 are pending. Before the 04-23 run, verify the worktree and ancestry and review the cumulative approved API source delta from the 04-15 baseline. Record the corrected API commit, tree, tracked entry count and SHA-256 of `04-23-corrected-api-source-manifest.txt` in this section and in 04-23-SUMMARY. Store the full manifest and separately named `04-23-preflight.py` under `../.tmp-phase04-app-0416-evidence/` and record the verifier SHA-256. The verifier must compare the pinned corrected identity with the actual commit, tree, canonical full manifest, modes and working blobs, and reject source, harness and archive mismatches before startup. Record rejection evidence from isolated mismatches.

Verify all five original 04-17 harness digests from the recorded baseline hash manifest, the exact 04-18 App source and candidate lock, and the installed original 04-15 client against the retained archive version, SHA-256 and SHA-512 SRI. Keep the 04-17 baseline script, hashes and results intact. Record the SHA-256 of each 04-23 disposable config, spec and launcher copy. Their only differences are the selection of the copied spec, the import of the copied launcher and the call to the corrected verifier. The corrected API requires its own named database and API results and eight real-browser passes. The harness startup/shutdown race is deferred test-infrastructure hardening outside these five fixes. Record observed normal teardown in 04-23.

#### 04-23 pnpm setup

Run this setup in the same PowerShell session as the corrected gate. It resolves the installed CLI as in the [04-17 transport reproduction](../../../../.tmp-phase04-app-0416-evidence/04-17-transport-evidence.md) and requires its observed version, 11.24.0. The SHA-256 values below were captured from the local installation while preparing 04-23. Stop before starting the gate if any check fails. Record the absolute path, observed version and both hashes with the 04-23 result.

```powershell
& {
    $env:PHASE04_PNPM_CLI = $null
    $phase04PnpmShim = (Get-Command pnpm -ErrorAction Stop).Source
    $phase04PnpmCli = (Resolve-Path -LiteralPath (Join-Path (Split-Path $phase04PnpmShim) 'node_modules/pnpm/bin/pnpm.mjs') -ErrorAction Stop).ProviderPath
    $phase04PnpmDist = Join-Path (Split-Path (Split-Path $phase04PnpmCli)) 'dist/pnpm.mjs'
    if (!(Test-Path -LiteralPath $phase04PnpmCli -PathType Leaf) -or !(Test-Path -LiteralPath $phase04PnpmDist -PathType Leaf)) {
        throw 'Phase 04 pnpm CLI files are missing.'
    }
    if ((Get-FileHash -LiteralPath $phase04PnpmCli -Algorithm SHA256 -ErrorAction Stop).Hash -ne 'FF3224D46B47FBB24A7E9FE15FEDEDEF7E00892D07D4E376B6762D4899906BFD' -or
        (Get-FileHash -LiteralPath $phase04PnpmDist -Algorithm SHA256 -ErrorAction Stop).Hash -ne 'AD23CEF73B049F61E2450B1BA0C0CF2259114B8EC70F5E09B241B85A0CF0841D') {
        throw 'Phase 04 pnpm CLI integrity verification failed.'
    }
    $phase04PnpmVersion = & node $phase04PnpmCli --version
    if ($LASTEXITCODE -ne 0 -or ($phase04PnpmVersion -join "`n") -cne '11.24.0') {
        throw 'Phase 04 pnpm CLI must report version 11.24.0.'
    }
    $env:PHASE04_PNPM_CLI = $phase04PnpmCli
}
```

## Wave 0 Coverage Required Before GREEN

| Planned test artifact | Plans | Required deterministic cases |
|---|---|---|
| `../movune-api-phase3/test/physiotherapy-eligibility.test.ts` | 04-08 | Active/expired/full eligibility, scoped immutable chain, cancellation-independent offer identity, explicit standalone origin, unit-local allocation and concurrent last-slot rejection, zero/one active offer derivation or typed overlap without choice or fallback, missing canonical modality denial, and preservation of legitimate generic reservations. |
| `../movune-api-phase3/test/physiotherapy-http.integration.test.ts` | 04-08, 04-02, 04-03, 04-09, 04-05 | Exercise the 04-01 agenda-physiotherapy-context read for scoped occurrence and booking subjects, canonical IANA unit zone, typed absent-offer and overlap, and no writes. Exercise actual Agenda list, single create, contextual confirmation, recurrence, reschedule and cancellation guard/scope paths. Verify canonical modality, distinct zero-offer and overlap denials, generic classification, pre-start availability and denial at or after start. Prove the distinct authorized D-02 grant with required reason, reception denial, pending linked-draft operations, and a justified No-show with no entitlement in both scoped histories. Prove actual guarded Confirmed, ordinary Present, absence preview and confirmation, and No-show actions with replay, state and applicable consumption assertions, independent justification and authenticated history, while allowance, consumption, clinical and payment facts remain independent. Exercise bypass, replay and cross-scope attempts, and assert original occurrence, capacity, selected series, client, allocation, audit and treatment facts survive denied scheduling. Prove guarded registered-client clinical and document routes using isolated fake storage. |
| `../movune-api-phase3/test/physiotherapy-attendance.test.ts` | 04-02 | Three-hour inclusive boundary, late/no-show defaults and justified dispositions without automatic grants, attention at end, explicit Pending-to-Confirmed with independent consequences and ordinary Present distinct from explicit consumption, read-only early and late absence preview, Pending/Confirmed to Absent or No-show, and authoritative consequences/history, immutable correction and admin reversal, explicit Pending/Confirmed-to-Present consumption once, Present replay idempotence and Absent/No-show rejection, authorized replacement removal/extension requiring a new date, linked-use atomicity, exact D-17/D-20 and D-22 deadlines. |
| `../movune-api-phase3/test/physiotherapy-clinical.test.ts` | 04-03 | Explicit permission, one initial record after registration and one primary progress per session, both authorized print data modes, original-linked and attributed pain addenda with required justification, Movune baseline vs external first-session timeline, 0–10 snapshots and the first applicable pain record’s single D-04 consequence without created progress. |
| `../movune-api-phase3/test/physiotherapy-storage.test.ts` | 04-09 | Isolated fake and SDK doubles cover valid PDF size boundary, type/bytes, private scoped conditional upload, retry/digest/failure, external signed state, authorization/audits, 300-second private signing and no public/guessable object exposure. |
| `../movune-api-phase3/test/physiotherapy-pdf-structure.test.ts` and guarded PDF HTTP tests | 04-19, 04-22, 04-23 | Typed filter/parameter/predictor rejections, supported classic and xref-stream linearized bases and appended revision, bounded invalid pair denial, off-lock validation, post-parse access and target recheck and exact validated/stored bytes. |
| `../movune-api-phase3/test/physiotherapy-http.integration.test.ts` | 04-20 | Reopen a historical Absent, No-show or Present event. Verify correction only for later absence, original history in both views and exactly one applicable replacement with no replay. Retain the D-23 actor, cutoff and reason controls. |
| `../movune-api-phase3/test/clients-http.integration.test.ts` | 04-21 | Committed revocation after the controller scope read, documented row-lock ordering through allowed audit, retained valid alternate grants and exact unit in the successful synthetic audit. |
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
| D-03 | Creator/responsible professional corrects through scheduled end, admin through seven calendar days with justification and immutable prior value, actor, time, reason. Formal correction remains available after reopening an occurrence with recorded finalized attendance. Distinct admin-only consumption reversal has the same seven-day bound and preserves the original movement without payment or entitlement effects. | 04-02, 04-05, 04-06, 04-20 |
| D-04 | Present, progress, first applicable pain or explicit consumption transitions only Pending or Confirmed to Present and records at most one consumption, without creating payment. Replays are idempotent and Absent/No-show denies the action. The first pain save never creates progress. | 04-02, 04-03, 04-06, 04-07 |
| D-05 | Eligibility/version schemas have only minimum modality, validity, frequency/credit and origin facts. Server derives zero or one active record per authorized organization, unit, client and modality. Overlap fails with no choice, fallback or monetary effect. Catalog, offer assignment/renewal, payment and payment reversal remain outside the Phase 04 contract. | 04-01, 04-08, 04-05 |
| D-06 | Full plan or package returns a typed block without standalone conversion, charge or recovery action. | 04-01, 04-08, 04-05, 04-06 |
| D-07 | Pending/consumed/released/reversed facts plus unit time zone determine allocation. All original state remains on denied reschedule or recurrence. | 04-01, 04-08, 04-02, 04-05, 04-06 |
| D-08 | Authorized standalone path persists its own origin, independently of offer or payment. No inference is allowed from missing/exhausted offer. | 04-01, 04-08, 04-05, 04-06 |
| D-09 | One initial anamnesis after client registration, optional to registration, protected filled/blank print for handwriting, Signature pending until attached signed PDF or external without transcription. | 04-03, 04-04, 04-09, 04-05, 04-07 |
| D-10 | Every clinical read/write and print request requires explicit clinical permission with effective org/unit/client scope. Reception and admin-only roles receive no clinical data. Post-parse reservation and finalization each require fresh locked clinical authority. | 04-03, 04-04, 04-09, 04-05, 04-07, 04-23 |
| D-11 | Authorized justified corrections of anamnesis, progress and pain append addenda linked to the original, with actor/date/reason and the unchanged original in chronological history. | 04-03, 04-05, 04-07 |
| D-12 | Pain uses dated 0–10 anatomical snapshots without gender inference. Movune assessment may establish a separate baseline; external PDF starts at first registered session. | 04-03, 04-05, 04-07 |
| D-13 | Existing Agenda context links occurrence, attendance, progress, pain and applicable consumption. Agenda owns timing. Contextual attendance confirmation independently records Pending to Confirmed. API and Web test every operational status. | 04-02, 04-03, 04-06, 04-07 |
| D-14 | Only pre-start ordinary reschedule revalidates resources and allowance in one scoped transaction. The Web uses server-returned availability and disables ordinary remarcação from the scheduled start before submit, including stale/open drafts. The normal pre-start Agenda route remains available. Rejection retains original state. | 04-01, 04-08, 04-05, 04-06 |
| D-15 | Pending at scheduled end gives attention for human review with no automatically recorded no-show. | 04-02, 04-05, 04-06 |
| D-16 | Dated optional one-primary-session progress can create only the applicable single attendance/consumption consequence. History and justified addenda preserve original. | 04-03, 04-05, 04-07 |
| D-17 | Existing scoped cancellation of an offer-backed occurrence attributable to the clinic or its responsible professional grants the offer-origin entitlement with cause/history. Active related offer or effective same-chain renewal keeps expiry null. Unrenewed offer lapse allows one calendar month after offer expiry in the unit time zone. The normative sources carry the same offer-backed origin rule. | 04-01, 04-02, 04-05, 04-06, 04-10 |
| D-18 | Server scope and clinical permission guard bounded PDF structural admission, private storage and non-guessable temporary reads. Access is audited and bytes, keys and URLs stay out of audit/logs. | 04-04, 04-09, 04-05, 04-07, 04-13, 04-19, 04-22, 04-23 |
| D-19 | A frequency/credit denial exposes explanation only, with no automatic or manual workaround. | 04-01, 04-08, 04-05, 04-06 |
| D-20 | Same-chain effective successor keeps null expiry; future/out-of-scope rows do not. Original IDs remain immutable. An unrenewed lapse has an exclusive cutoff even for an open draft. | 04-01, 04-08, 04-02, 04-05, 04-06, 04-10 |
| D-21 | SDK doubles and isolated storage prove private scope-bound S3 put and 300-second signed GET after fresh authorization and successful audit. Exactly 10,000,000 bytes is allowed for a supported PDF. Extra or invalid bytes are rejected before storage. Structural admission includes bounded Annex F, and parsed bytes remain bound across fresh locked reservation and finalization checks. | 04-04, 04-09, 04-05, 04-07, 04-13, 04-19, 04-22, 04-23 |
| D-22 | Product Overview, Core Flows, Operational Flows and Interface Architecture distinguish standalone from offer-backed origin. Existing scoped Agenda standalone cancellation emits one entitlement with persisted standalone origin, cause and cancellation instant. Unit-local calendar month, including month-end clamp, defines cutoff. Accept before cutoff and deny exactly at or after, including stale drafts, with no slot or use mutation and no offer, chain, finance or conversion. | 04-01, 04-08, 04-02, 04-05, 04-06, 04-10 |
| D-23 | At scheduled end, authorized reception or an existing authorized attendance role may preview and record first absence. After end, only an effective administrator may preview or record it through the inclusive unit-local seven-day cutoff, with nonblank justification required on write. Test missing reason, cutoff and stale preview, actual notice and reason in both histories and the server-indicated UI requirement. Prior Absent, No-show or Present events still require formal correction after reopening, without a replayed consequence. | 04-12, 04-15, 04-16, 04-17, 04-20, 04-23 |

## Plan and Gate Map

| Wave | Plan | Deterministic gate | Status |
|---|---|---|---|
| 1 | 04-01 Agenda contract | Agenda scheduling, guarded context read and availability contract, generated drift, persistence approval and D-17/D-20/D-22 normative consistency | ⬜ pending |
| 2 | 04-08 Agenda eligibility | Existing guarded Agenda routes and rollback, shared context operation subject scope and IANA zone, sole active offer or typed overlap, D-14 server boundary, additive 0013 migration and regression checks | ⬜ pending |
| 3 | 04-02 operational lifecycle | Operational contract and drift, distinct ordinary attendance, absence preview, authorized client and occurrence history and status matrix, justified D-02 grant with pending linked draft and reception denial, actual Agenda cancellation, D-17/D-20/D-22 expiry and separate audited consumption reversal | ⬜ pending |
| 4 | 04-03 clinical boundary | Clinical slice contract and drift, additive 0015 test migration, scoped after-registration workflows, singleton and append-only history tests | ⬜ pending |
| 5 | 04-04 signed-PDF contract | All three signed-PDF contracts and generated drift, blocking AWS SDK provenance and private storage configuration documentation | ⬜ pending |
| 6 | 04-09 private signed PDFs | Verified SDK install and frozen lockfile, isolated S3/HTTP fake and SDK-double upload, external creation and private read | ⬜ pending |
| 7 | 04-05 contract and immutable release | Full API gate, generated-client drift, human approval, verified exact publication and immutable release record | ⬜ pending |
| 8 | 04-06 operational Web | Exact pin and frozen lockfile, real Agenda and registered-client entry points, time-bound remarcação, protected Confirmed, ordinary Present, previewed Absent, justified No-show in both authorized histories without a grant, authorized exception with mandatory reason and pending linked draft, reception denial | ⬜ pending |
| 9 | 04-10 Agenda cancellation Web | Existing cancellation dialog, D-17/D-20 attribution, offer provenance and effective expiry, D-22 cancellation-based deadline, linked draft and typed stale denial | ⬜ pending |
| 10 | 04-07 clinical Web | Client-context printing, clinical access, immutability, PDF pain/progress Playwright and Web gates | ⬜ pending |
| 11 | 04-11 protected transport | Real HTTP preflight/denial and Vite forwarding RED/GREEN, including direct SPA navigation | ✅ seven API tests and nine Vite tests passed |
| 11 | 04-12 post-end attendance | D-23 guarded first absence and preview, inclusive seven-day administrative bound, required post-end justification, actual notice time, correction and no-show boundaries | ✅ 112 focused API tests and 241 full API tests passed. Browser gate pending in 04-17. |
| 12 | 04-13 PDF structure | Xref Index and decoded length, real catalog resolution, malformed and truncated cases, exact 10 MB and no storage side effects on rejection | ✅ 158 focused and 289 full API tests passed. Integrated Chromium remains in 04-17. |
| 13 | 04-14 shared singleton anamnesis | Two-unit authorized read, guarded origin writes, private binding and negative tenant/link/permission cases | ✅ 118 tracer, 78 clinical and storage, and 294 full API tests passed. Integrated Chromium remains in 04-17. |
| 14 | 04-15 unit metadata and client | Guarded named-unit projection, canonical generated artifacts and local candidate provenance | ✅ [verified local candidate](04-15-SUMMARY.md) |
| 15 | 04-16 active unit | Verified packed-client build before testing, named selection, logout/relogin cache isolation, stale registration and clinical actions | ✅ 66 Chromium tests passed with the verified local candidate |
| 16 | 04-18 protected callbacks | Deferred booking, cancellation/history, replacement and clinical completions across unit switches and same-subject logout/relogin. | ✅ 92 RED across 43 isolated mutations, followed by 148 Chromium passes on restored source. The exact client and replayed cumulative manifest are recorded in [04-18-SUMMARY.md](./04-18-SUMMARY.md). |
| 17 | 04-17 integrated browser | Verified 04-18 handoff and loopback destinations, real login and bearer actions over CORS/proxy, SPA navigation without reload, separate HTML check, booking/limit, absence and shared anamnesis | ✅ eight local cases passed with clean teardown. The durable App promotion and its CI gate passed with the immutable 0.1.11 release. |
| 17 | 04-19 typed PDF streams | Test-first token kind, filter/parameter and predictor validation at parser and real HTTP upload boundaries | ✅ 138 structural tests and 285 focused PDF/HTTP/storage/contract tests passed on the corrected API; typecheck and build passed. |
| 17 | 04-21 audited document reveal | Test-first effective assignment/capability/grant revocation and transaction serialization through audit on real PostgreSQL | ✅ 7 focused client HTTP tests, 57 client/effective-access/contract tests and 145 PDF/client regressions passed; typecheck and build passed. |
| 18 | 04-20 historical first absence | Test-first reopened finalized history, stale preview/confirmation, formal correction and original entitlement counts | ✅ passed |
| 19 | 04-22 linearized PDF admission | Test-first Annex F classic/xref-stream, appended revision and malformed section-pair boundaries | ✅ 303 focused PDF/HTTP/storage/contract tests passed; typecheck and build passed. |
| 20 | 04-23 signed PDF reservation and corrected API integration | Test-first off-lock parser/fingerprint, fresh grant and target check, same stored bytes, corrected startup provenance, frozen API release gate and real Chromium | ✅ 303 focused tests, 436 full API tests and eight real Chromium cases passed on the corrected source. |

## Multi-Source Coverage Audit

| Source | Scope | Plans | Status |
|---|---|---|---|
| GOAL | ROADMAP Phase 04 scheduling, documentation and traceable daily reconciliation with separated facts | 04-01–04-23 | COVERED |
| REQ | PHYSIO-01 and PHYSIO-02 scheduling and limit gate | 04-01, 04-08, 04-05, 04-06, 04-11, 04-15–04-18, 04-23 | COVERED |
| REQ | PHYSIO-03 operational outcomes and history | 04-02, 04-06, 04-10–04-12, 04-15–04-18, 04-20, 04-23 | COVERED |
| REQ | PHYSIO-04 restricted clinical, history and private document behavior | 04-03–04-05, 04-07, 04-09, 04-11, 04-13–04-19, 04-21–04-23 | COVERED |
| RESEARCH | Agenda/controller and effective eligibility transactions, unit-time locks and provenance | 04-01, 04-08, 04-02, 04-05, 04-06, 04-10 | COVERED |
| RESEARCH | Separate attendance, consumption, reversal, replacement and audit history, correction authority and human attention | 04-02, 04-05, 04-06, 04-10 | COVERED |
| RESEARCH | Registered-client clinical scope, fixed form and print, one primary progress, immutable addenda and dated pain baseline/history | 04-03, 04-05, 04-07 | COVERED |
| RESEARCH | Isolated private S3 SDK, bounded PDF DTO/parser, provenance, 300-second GET and audit, deployment separation | 04-04, 04-09, 04-05, 04-07 | COVERED |
| RESEARCH | Contract-first OpenAPI slices, generated types, integrated release validation, matching immutable publication, exact Web pin, accessible context and deterministic/manual evidence | 04-01–04-10 | COVERED |
| RESEARCH | Gap findings for real transport, absence windows, PDF structural admission, singleton unit read, protected scope and real integration | 04-11–04-18 | COVERED |
| RESEARCH | Phase 04 security review follow-up covering typed PDF metadata, reopened attendance, audited reveal, Annex F and off-lock PDF prevalidation | 04-19–04-23 | COVERED |
| CONTEXT | D-01 through D-23, including D-03/D-23 history after reopen, D-10 scope and D-18/D-21 structural and private upload controls | 04-01–04-23 | COVERED |

## Manual Judgment Boundaries

| Boundary | Why automated checks are insufficient | Manual review before sign-off |
|---|---|---|
| Clinical correctness | Tests can prove structure, access, append-only history, and stated states; they cannot validate clinical adequacy of progress, pain anatomy, or anamnesis wording. | A qualified clinical reviewer assesses synthetic examples for clarity, adequacy, and whether terminology avoids clinical inference beyond entered facts. |
| PDF/privacy communication | Synthetic tests prove validation, authorization, audit, exact signing configuration and access presentation. Live bucket policy and actual S3 object-level events require a separately authorized environment. | Privacy/clinical owner verifies authorized filled/blank print paths, the Signature pending and external signed states and the ephemeral handling of document URLs. Any live verification uses a private bucket with public access blocked, least-privilege IAM and restricted PutObject/GetObject data events. |
| Accessibility and responsive ergonomics | Playwright can assert labels, focusable controls, alert/error paths and keyboard scenarios, but cannot judge screen-reader clarity, enlarged-text composition, contrast, or touch ergonomics fully. | Test protected attendance and clinical surfaces keyboard-only, with visible focus, screen-reader output, 200% text enlargement, narrow viewport, and non-color-only status/error interpretation. |
| Operational wording | Tests distinguish typed blocked/attention/denied states; they cannot decide if staff interpret the wording safely in a clinic. | Reception and responsible professional review synthetic absence, replacement, late exception, pending-end, and blocked-limit messages for clarity and absence of finance/clinical implication. |

## Sign-off Conditions

- [x] Integrated API and App Phase 3 dev baselines, actual execution branches and worktree paths are verified and recorded before any implementation command.
- [x] Every RED test artifact has observed failing-before and GREEN-after results on isolated synthetic data.
- [x] Both additive migrations run through the disposable API migration gate. Regression tests prove no partial changes or bypass via direct Agenda operations.
- [x] The complete API and client-generation gates pass before approval and publication. The replacement published Web pin matches the immutable 04-15 release record.
- [x] Web frozen install, Agenda and Physiotherapy Playwright regressions, typecheck and build pass. The remote App CI passed 157 Playwright cases on the published client pin.
- [x] Recorded the 04-18 named intercepted RED/GREEN cases for both transitions. Old completions left the successor UI and cache intact, and fresh actions succeeded against the cumulative App source digest in [04-18-SUMMARY.md](./04-18-SUMMARY.md).
- [x] The dedicated 04-17 Chromium report shows eight passed cases, four per project, without skips. The local integration record includes exact paths, source and artifact provenance, resolved destinations, real POST login and bearer JSON, CORS preflight and proxy forwarding, client-side navigation without reload, separate direct HTML, and observed scheduling, attendance, authorization and shared clinical outcomes.
- [x] Closed all five security review findings with named database/HTTP RED and GREEN evidence, then recorded the complete API checks and eight real Chromium results against the corrected API in 04-23 before durable App promotion.
- [x] Recorded separately authorized publication in `04-15-RELEASE.json` and verified the Web registry pin and lock integrity against it. Registry SRI plus decompressed TAR content are the canonical package evidence; raw gzip bytes are not compared as identity.
- [ ] The manual clinical, privacy, print, accessibility and operational wording judgments are recorded with synthetic examples. Live verification requires separate environment authorization.

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky.*
