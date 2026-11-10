# Walking Skeleton — Movune V1

**Phase:** 01 — Secure foundation  
**Status:** planned; no production or compliance claim

## First proven path

`movune-app/src/main.tsx → App.tsx → exact @leonardoblauth/movune-api-client → NestJS module on Fastify → foundation-probe → Drizzle migration → disposable synthetic PostgreSQL`

The API bootstrap branch owns the initial contract and `0.1.0` client. It is reviewed and integrated to `dev` through Plans 25/26 before the separate identity branch is created. The identity branch owns completed identity/access operations and its generated `0.2.0` candidate; Plans 28/29 require a reviewable PR to `dev`, an owner-approved dev merge, then the immutable `api-client-v0.2.0` tag and `@leonardoblauth/movune-api-client@0.2.0` receipt. Plan 30 pins the app feature branch to that exact client before identity/access Web calls and CI. Plan 24 can propose only the Web feature PR to `dev`; Plan 31 is the separate owner-approved final merge. No Phase 1 change reaches `master`, provisions AWS, contacts a real identity provider or uses real user data.

## Decision and readiness ledger

| Item | State | Evidence needed before implementation step |
|---|---|---|
| Branch flow | Resolved: feature → `dev`; `master` remains production/default | Every API/Web feature originates from updated `dev`, is reviewed by PR to `dev`, and records remote refs before/after owner-approved merge. |
| Toolchain | Controlled by G-01 | G-01 records approved Node.js range/version, Corepack policy/version, pnpm policy/version, Docker engine/version, Testcontainers package/version and equivalent CI setup. Plan 27 records observed local/CI parity before any lockfile. |
| Web/API framework | Resolved: React + Vite strict TypeScript / NestJS strict TypeScript on Fastify | G-01 records technical rationale before package installation. |
| Persistence, contract and design system | Resolved: Drizzle migrations, local contract-first OpenAPI, Tailwind + Radix + Movune tokens | Plans 14/16 own contract/persistence evidence; Plans 18/19 own browser design evidence. |
| Client package | Resolved: generated private GitHub Packages client | `movune-api` alone publishes immutable exact versions from reviewed `dev`; `movune-app` receives package-read only and never creates manual DTO or transport bypass. |
| Deployment and telemetry | Resolved target: CDK TypeScript, ECS/Fargate, OpenTelemetry/CloudWatch | Source/local synth/telemetry seams may be tested, but Phase 1 does not deploy. |
| AWS account/IAM/network/encryption/backup/retention/SES | Controlled configuration | Owner and prerequisites are recorded in ADR-0001 before provisioning; no resources created by this phase. |
| Local test database | Controlled local harness | Plan 16 uses disposable PostgreSQL 16 with synthetic fixtures in `movune-api`, never RDS. |
| Cognito adapter and invitation delivery | Server-only API seams | Plans 12 and 04 compose fakeable contracts; no User Pool, email or secret is created. |
| Public sign-up | Resolved: prohibited by D-01 | Plans 04, 05, 08 and 10 prove invitation-only lifecycle. |

## Foundation-only permission matrix

| Role / subject | Allowed actions | Explicitly not granted in Phase 1 |
|---|---|---|
| Administradora | `foundation.invitation.manage`, `foundation.audit.read`, own-session management | Any patient, Agenda, clinical, finance, offer or specialty action |
| Profissional | own-session management | Bootstrap, invitation/audit foundation management and all domain actions |
| Recepção | own-session management | Bootstrap, invitation/audit foundation management and all domain actions |
| Restricted operator command | First-org bootstrap via server-held one-time capability | Browser, public HTTP, authenticated-admin prerequisite |

`identity.session.self` uses membership, `core.identity`, permission and self responsibility. It has no unit-owned resource; supplied unit context cannot become an authorization bypass. This is only a personal identity-security exception.

## Release sequence

1. Plan 01: G-01 architecture, package provenance, branch/worktree safety, and exact approved toolchain ledger.
2. Plan 27: observe Node/Corepack/pnpm/Docker/Testcontainers/CI parity; owner permits first dependency resolution.
3. Plans 11–20 and 02: create independent manifests, generated contract, API/Web tracer, persistence, UI and CI on dev-derived feature branches.
4. Plans 25/26: owner-approved bootstrap API PR and merge to `dev`; create identity API branch from updated `dev`.
5. Plan 21: owner-approved immutable bootstrap `0.1.0` package from reviewed `dev`; Plan 22 consumes it for the Web tracer.
6. Plans 03–10 and 12: identity/access, lifecycle/session/access and browser/CI work on their prescribed branches.
7. Plans 28/29: regenerate canonical identity/access contract, verify staleness, owner-approve identity API PR/merge to `dev`, then owner-approve immutable `0.2.0` publication from that reviewed dev commit.
8. Plan 30: update the Web feature branch and CI to exact `0.2.0`; manual DTOs, alternative schemas and direct transport remain prohibited.
9. Plan 24: owner-approved Web feature PR to `dev` after all checks and receipts; no merge.
10. Plan 31: final owner-approved Web PR merge to `dev`, record both API and Web merge SHAs and verify `master` remains unchanged.

## Deferred boundary

No client, Agenda, specialty, clinical, document upload, offer, finance, integration, public signup, or generic role/domain permission behavior belongs to this skeleton. Private S3 and SES are planned AWS capabilities only; this phase neither provisions them nor claims real delivery or legal compliance. The synthetic inbox validates the Movune-owned delivery boundary only and is not an SES sender.
