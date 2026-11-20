---
phase: 04-physiotherapy
plan: '04'
subsystem: api
tags: [physiotherapy, anamnesis, openapi, s3, signed-pdf, supply-chain]
requires:
  - phase: 04-03
    provides: Scoped clinical access, initial anamnesis and private upload-attempt persistence
provides:
  - Canonical OpenAPI and generated client for signed-PDF attachment, external signed creation and private read access
  - Verified exact AWS SDK provenance and explicit installation approval for Plan 04-09
  - Private storage environment and audit configuration contract
affects: [04-09, 04-05, 04-07]
actuals:
  tokens: 8911
  tasks: 3
  commits: 3
tech-stack:
  added: []
  patterns: [Contract-first signed-PDF operations, Exact-version provenance gate]
key-files:
  created: []
  modified:
    - ../movune-api-phase3/openapi/openapi.yaml
    - ../movune-api-phase3/packages/api-client/src/types.ts
    - ../movune-api-phase3/test/physiotherapy-contract.test.mjs
    - ../movune-api-phase3/README.md
    - ../movune-api-phase3/.env.example
key-decisions:
  - 'The user approved the two verified AWS SDK 3.1165.0 releases for the Plan 04-09 install.'
  - 'Private signed-PDF configuration uses MOVUNE_PHYSIOTHERAPY_PDF_BUCKET and the existing MOVUNE_AWS_REGION.'
requirements-completed: [PHYSIO-04]
coverage:
  - id: D1
    description: Protected signed-PDF attachment and external creation plus private 300-second read access in the canonical contract
    requirement: PHYSIO-04
    verification:
      - kind: unit
        ref: ../movune-api-phase3/test/physiotherapy-contract.test.mjs
        status: pass
      - kind: other
        ref: pnpm run api-client:check
        status: pass
    human_judgment: false
  - id: D2
    description: Provenance and installation approval for the two exact AWS SDK releases
    verification:
      - kind: other
        ref: pnpm view for the exact versions in the AWS SDK provenance table
        status: pass
      - kind: manual_procedural
        ref: User approval recorded in the AWS SDK provenance section
        status: pass
    human_judgment: true
    rationale: The plan required explicit human verification and approval of these exact package versions.
  - id: D3
    description: Private S3, workload role, CloudTrail and local synthetic testing configuration
    verification:
      - kind: other
        ref: Task 3 README and environment example checks from 04-04-PLAN.md
        status: pass
    human_judgment: false
duration: 74min elapsed including the approval checkpoint
completed: 2026-11-19
status: complete
---

# Phase 4 Plan 04 — Private Signed Anamnesis PDF Contract Summary

**The generated API client defines guarded signed-PDF attachment, external signed creation and five-minute read access. The exact AWS SDK releases and private S3 configuration are ready for the 04-09 adapter.**

## Accomplishments

- The three POST operations under `/physiotherapy/clients/{clientId}/clinical/anamnesis` use the operation IDs `physiotherapy-anamnesis-signed-pdf`, `physiotherapy-anamnesis-external-signed-pdf` and `physiotherapy-anamnesis-signed-pdf-read-access`. The upload paths accept binary `application/pdf` up to 10,000,000 bytes, including external creation without transcription. The read-access contract returns an HTTPS URL and `expiresAt` for the 300-second grant and specifies `Cache-Control: private, no-store`. The API contract defines typed scope, document-state, validation and storage denials.
- The API README and empty `.env.example` setting establish the environment contract. They cover fail-closed PDF operations, private encrypted S3 with Block Public Access, a workload role scoped to the PDF prefix, object-level `PutObject` and `GetObject` CloudTrail events and isolated synthetic tests. A live AWS test requires separate authorization.

## AWS SDK provenance

The user responded “Approve verified AWS SDK packages”. The npm registry returned the exact versions, publisher `aws-sdk-bot`, and repository `git+https://github.com/aws/aws-sdk-js-v3.git`. Both tagged source manifests name the AWS SDK for JavaScript Team and match the registry package names, versions and repository.

| Exact release | Official AWS source | npm `dist.integrity` |
| --- | --- | --- |
| `@aws-sdk/client-s3@3.1165.0` | [Tagged S3 manifest](https://raw.githubusercontent.com/aws/aws-sdk-js-v3/v3.1165.0/clients/client-s3/package.json) | `sha512-6wcKobhqnJ89AEyHwvUAa8YTB2sLA4ISsSG6Ysn38XG8mHwtGfcMUrXKekshf2xKGCCA+88uoe3TXf9/BLshUg==` |
| `@aws-sdk/s3-request-presigner@3.1165.0` | [Tagged presigner manifest](https://raw.githubusercontent.com/aws/aws-sdk-js-v3/v3.1165.0/packages/s3-request-presigner/package.json) | `sha512-UxiU48TtdqtpwouOYBCfkZ0T5XEggwnrSvzSAkFt57TmnW2Z5NJsmenjDopKl0jub742g90U1Ih6si8IogAv5Q==` |

Plan 04-09 owns the exact dependency installation, lockfile review, storage adapter and guarded runtime tests. Global PHYSIO-04 remains pending for the remaining Phase 4 evidence.

## Task commits

| Task | API commit | Evidence |
| --- | --- | --- |
| 1. Signed-PDF contract | `f92c939`, `4d2da63` | RED assertions and GREEN OpenAPI with regenerated client |
| 2. AWS provenance checkpoint | Recorded in this summary | Exact npm metadata, tagged AWS manifests and user approval |
| 3. Private storage configuration | `5bb8678` | README and empty optional environment setting |

## Verification

- The resumed API worktree was `../movune-api-phase3` on `agent-phase4-physiotherapy-api`, with resume commit `4d2da63323d541edba296eba24984b45bc39b2c2` and verified ancestry from Phase 3 `dev` commit `ee6c9a5b25c176176dac9e9e0fbf847464dd64e9`.
- OpenAPI generation succeeded, 45 focused contract tests passed, and generated-client drift and Git whitespace checks passed. The README configuration checks passed and `.env.example` contains the empty bucket variable.
- Both `pnpm view` checks passed with read-only npm registry access. The network-enabled registry lookup resolved the sandbox DNS failure. `package.json` and `pnpm-lock.yaml` show no delta for the plan.

## Deviations from plan

None.

## Self-Check: PASSED

All five changed API files and this summary are present. All three API commits are reachable from the verified execution branch. The API worktree is clean and the GSD phase index recognizes Plan 04-04 as complete.
