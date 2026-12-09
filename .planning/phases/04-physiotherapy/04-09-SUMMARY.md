---
phase: 04-physiotherapy
plan: '09'
subsystem: api
tags: [physiotherapy, signed-pdf, s3, access-control, audit]
requires:
  - phase: 04-03
    provides: Scoped clinical authority, immutable anamnesis and upload-attempt persistence
  - phase: 04-04
    provides: Signed-PDF OpenAPI operations, server configuration and approval for the two exact SDK releases
provides:
  - Bounded private signed-PDF attachment and external anamnesis creation
  - Audited, newly authorized S3 GET grants valid for 300 seconds
  - Isolated SDK and HTTP verification of authorization, retry, persistence and audit failure
affects: [04-05, 04-07]
actuals:
  tokens: 17152
  tasks: 2
  commits: 4
tech-stack:
  added: ['@aws-sdk/client-s3@3.1165.0', '@aws-sdk/s3-request-presigner@3.1165.0']
  patterns: [Conditional private S3 put, Persistent checksum-bound retries, Audited private read grants]
key-files:
  created:
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy-document-storage.ts
    - ../movune-api-phase3/test/physiotherapy-storage.test.ts
  modified:
    - ../movune-api-phase3/package.json
    - ../movune-api-phase3/pnpm-lock.yaml
    - ../movune-api-phase3/README.md
    - ../movune-api-phase3/src/main.ts
    - ../movune-api-phase3/src/app.factory.ts
    - ../movune-api-phase3/src/app.module.ts
    - ../movune-api-phase3/src/modules/agenda/agenda.module.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.module.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.schema.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.repository.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.service.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.controller.ts
    - ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
key-decisions:
  - 'The reserved external upload-attempt ID is the future anamnesis ID. The external record and its signed association are committed together.'
  - 'Report expiration at the same whole-second precision used by the S3 SigV4 timestamp.'
requirements-completed: [PHYSIO-04]
coverage:
  - id: D1
    description: Bounded, clinically authorized Movune upload and checksum-safe private S3 retry
    requirement: PHYSIO-04
    verification:
      - kind: unit
        ref: ../movune-api-phase3/test/physiotherapy-storage.test.ts
        status: pass
      - kind: integration
        ref: ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
        status: pass
    human_judgment: false
  - id: D2
    description: Singleton external signed record and private 300-second GET after fresh authorization and committed audit
    requirement: PHYSIO-04
    verification:
      - kind: unit
        ref: ../movune-api-phase3/test/physiotherapy-storage.test.ts
        status: pass
      - kind: integration
        ref: ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
        status: pass
      - kind: other
        ref: pnpm run api-client:check
        status: pass
    human_judgment: false
duration: 19min
completed: 2026-11-19
status: complete
---

# Phase 4 Plan 09 — Private Signed Anamnesis PDFs

**Clinicians with current Physiotherapy permission can attach a signed copy or create one external signed anamnesis. The API issues a private five-minute download only after committing the scoped access audit.**

## Accomplishments

- PDF upload accepts raw `application/pdf` up to 10,000,000 bytes and validates the actual byte count and PDF header. The two upload routes use an opaque S3 key bound to scope and record, conditional creation without an ACL, and provider SHA-256 verification for ambiguous persistence. The database binds a retry to the same scope, actor and content.
- Movune attachment and external creation commit the immutable association and success audit together. The external flow creates the first anamnesis without transcription. Concurrent and replayed requests cannot create a second record. A database or audit failure leaves the attempt inaccessible through the API.
- Reads check current clinical permission and the finalized unit/client association on every call. The audit commits before S3 signing. Both the API response and the signed download use `private, no-store`. The application audit uses verified identifiers and decisions without clinical text, bytes, keys or URLs. Rejections with a resolved tenant are attributed to its membership without recording other tenants' identifiers.
- The API uses the isolated injected adapter for tests and the workload credential chain when the two server settings are configured. PDF operations fail closed without storage configuration.

## Task commits

| Task | API commits | Evidence |
| --- | --- | --- |
| 1. Attach one private signed Movune anamnesis | `7fb63bd`, `a1f49c7` | RED missing route and adapter, then GREEN with private storage and guarded upload |
| 2. Create external signed anamnesis and issue scoped access | `a44e1ad`, `dfc8ac0` | RED missing external/read operations, then GREEN with singleton, audited grant and rollback coverage |

## Verification

- The API worktree was `../movune-api-phase3` on `agent-phase4-physiotherapy-api`. The start commit was `5bb8678d5860341b60a7e4b8c55bd2c497095e50`, with verified ancestry from Phase 3 `dev` commit `ee6c9a5b25c176176dac9e9e0fbf847464dd64e9`.
- The first RED observed four expected failures and 38 passing tests. The tracer and its recheck each passed 87 tests. The second RED observed four expected failures and 42 passing tests. Two additional focused assertions reproduced the parser scope and expiration precision issues before correction.
- The final `pnpm run api-client:check` and `pnpm test -- physiotherapy-storage physiotherapy-http physiotherapy-clinical physiotherapy-contract` passed with 92 tests in four suites. `pnpm run verify:frozen`, `pnpm run typecheck`, `pnpm run build` and Git whitespace checks passed.
- Both direct dependency pins and integrity entries match the approvals in Plan 04-04. The lockfile delta adds only the approved SDKs and their transitive packages. The README and adapter use the same two configuration names, with empty values in `.env.example`.

## Deviations from plan

- **[Rule 1 - Bug]** The raw PDF parser initially extended to other POST routes and the expiration response retained milliseconds discarded by SigV4. Regression assertions in the clinical HTTP suite reproduced both. The final code limits PDF parsing to the two upload routes and reports the provider's whole-second expiry. Covered by `dfc8ac0`.
- The README wording was synchronized with the implemented adapter.

## Remaining verification

- All storage checks used SDK doubles or isolated in-process fakes with synthetic PDFs. Bucket policy, workload credentials, live S3 response and CloudTrail data events remain for a separately authorized environment. An object persisted before a rejected finalization can remain private and unassociated. A matching retry can recover it while the relevant record remains eligible.
- Global PHYSIO-04 remains pending for the integrated and Web evidence in Plans 04-05 and 04-07.

## Self-Check: PASSED

All 15 changed API files and this summary exist. All four task commits are reachable from the verified API branch. The API worktree is clean and the GSD phase index recognizes Plan 04-09 as complete.
