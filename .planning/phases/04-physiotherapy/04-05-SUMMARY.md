---
phase: 04-physiotherapy
plan: '05'
subsystem: api
tags: [physiotherapy, openapi, api-client, github-packages]
requires:
  - phase: 04-08
    provides: Guarded Agenda routes and Physiotherapy eligibility and availability
  - phase: 04-02
    provides: Attendance, operational history, consumption and replacements
  - phase: 04-03
    provides: Protected clinical operations and immutable anamnesis, progress and pain history
  - phase: 04-09
    provides: Authorized private signed PDF upload, attach and read operations
provides:
  - Integrated canonical and generated client contracts for Phase 4
  - Approved immutable Physiotherapy API-client release on GitHub Packages
  - Exact package, API commit, tag and registry resolution evidence for Web
affects: [04-06, 04-10, 04-07]
actuals:
  tokens: 6274
  tasks: 2
  commits: 3
tech-stack:
  added: []
  patterns: [Canonical OpenAPI with generated types, Owner-triggered release tags, Exact registry resolution before consumer pinning]
key-files:
  created:
    - .planning/phases/04-physiotherapy/04-05-RELEASE.json
  modified:
    - ../movune-api-phase3/openapi/openapi.yaml
    - ../movune-api-phase3/packages/api-client/package.json
    - ../movune-api-phase3/packages/api-client/src/types.ts
    - ../movune-api-phase3/scripts/generate-api-client.mjs
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.repository.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.service.ts
    - ../movune-api-phase3/test/ai-scheduling-client-release.test.mjs
    - ../movune-api-phase3/test/physiotherapy-contract.test.mjs
    - ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
key-decisions:
  - 'The approved Physiotherapy API client is 0.1.9-physiotherapy.0 from merged API commit 43437fca2b11011e0fc4db81175deb9d4036115c.'
requirements-completed: [PHYSIO-01, PHYSIO-02, PHYSIO-03, PHYSIO-04]
coverage:
  - id: D1
    description: Integrated Phase 4 Agenda, operations, clinical and protected PDF contract
    verification:
      - kind: integration
        ref: 'pnpm test -- physiotherapy-contract physiotherapy-http'
        status: pass
      - kind: other
        ref: 'pnpm run api-client:check'
        status: pass
    human_judgment: false
  - id: D2
    description: Authorized publication and exact registry resolution of the Physiotherapy client
    verification:
      - kind: other
        ref: 'GitHub Actions run 44667982499'
        status: pass
      - kind: other
        ref: 'pnpm --dir ../movune-app-phase3 view @leonardoblauth/movune-api-client@0.1.9-physiotherapy.0 version'
        status: pass
    human_judgment: false
duration: 64min elapsed
completed: 2026-11-20
status: complete
---

# Phase 4 Plan 05 — Physiotherapy API Client Release

**The integrated Physiotherapy contract is available as `@leonardoblauth/movune-api-client@0.1.9-physiotherapy.0`, with the exact version resolved from the registry configured in the Web repository.**

## Accomplishments

- The canonical OpenAPI and generated client share the release version. The integrated contract covers guarded Agenda and Physiotherapy operations, protected clinical history and print data, and typed binary PDF uploads and reads.
- Public replacement responses expose scoped provenance and deadlines while keeping internal offer continuity identifiers server-side.
- The approved owner-triggered tag points to the API `dev` merge of PR #12. The exact published version, merged commit, tag and resolution evidence are recorded in `04-05-RELEASE.json`.

## Task commits

| Task | Commit | Evidence |
| --- | --- | --- |
| 1. Validate the integrated contract and generate the final client | API `0331777`, `55d9087` | RED covered offer-ID exposure and untyped raw PDF bodies. GREEN applied the contract corrections and prepared the release. |
| 2. Record the approved immutable client release | Planning `7b0ef16` | The owner authorized the tag and publication. The workflow published the package and the Web registry resolved it. |

## Verification

- PR #12 records 219 passing API tests across 60 files and 89 passing focused tests. Frozen install verification, isolated PostgreSQL test migration, generated-client drift, type checking, the API build and the client build passed on `55d908744669562f3bd06828492fb2b519632b2d`. The merged commit has the same tree. [API PR #12](https://github.com/LeonardoBlauth/movune-api/pull/12)
- The exact tag and package version were absent before publication. The remote tag now resolves to `43437fca2b11011e0fc4db81175deb9d4036115c`. The existing workflow passed its `dev` ancestry, generated client and publish steps. [GitHub Actions run](https://github.com/LeonardoBlauth/movune-api/actions/runs/44667982499)
- In `../movune-app-phase3`, `pnpm view @leonardoblauth/movune-api-client@0.1.9-physiotherapy.0 version` returned exactly `0.1.9-physiotherapy.0` from the configured GitHub Packages registry. The registry also returned SHA-512 integrity metadata. [Published package version](https://github.com/users/LeonardoBlauth/packages/npm/movune-api-client/1601664600)

## Deviations from plan

- Task 1 updated the client generator, Physiotherapy repository and service, and adjacent release and HTTP tests to preserve typed binary requests and keep private offer continuity out of public responses.
- Task 2 verified ancestry against the fetched `origin/dev` ref. This used the integrated remote branch without moving the local `dev` checkout.

## Issues encountered

- GitHub Actions reported that `actions/checkout@v4` and `actions/setup-node@v4` targeted deprecated Node.js 20 and ran on Node.js 24. The release workflow completed successfully.

## Follow-through

- Plan 04-06 can consume the exact release record when Web execution is authorized. The aggregate Physiotherapy requirements await the remaining Web implementation and verification.

## Self-Check: PASSED

The release record, summary, API task files and recorded commit objects exist. The release identity, tag and Web registry resolution were verified before committing the record.
