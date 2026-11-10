# Walking Skeleton — Movune V1

**Phase:** 01 — Secure foundation  
**Status:** planned; no production or compliance claim

## First proven path

`movune-app/src/main.tsx → App.tsx → pinned @leonardoblauth/movune-api-client → NestJS module on Fastify → foundation-probe → Drizzle migration → disposable synthetic PostgreSQL`

Plans 11 and 13 establish independent API and Web manifests plus reviewed first lockfiles on feature branches rooted at `dev`. The API bootstrap branch owns Plans 14–17 and 02: API contract/generation, Nest/Fastify, Drizzle/PostgreSQL, CDK/release and the initial tracer. Plan 23 requires review before that bootstrap branch is integrated to `dev` in Plans 25/26; Plan 26 then creates the separate identity branch from updated `dev`, Plan 21 creates the owner-approved immutable package tag from the reviewed bootstrap commit, and Plans 03–07, 10 and 12 proceed only on the identity branch. Plans 20 and 22 build and validate the read-only registry/Web tracer on the separate app branch. Plan 24 requires separate owner approval before pushing identity and Web feature branches and opening their PRs to `dev`. No slice uses the dashboard prototype, a real AWS resource, identity data or a service secret.

## Decision and readiness ledger

| Item | State | Evidence needed before implementation step |
|---|---|---|
| D-07 provider and primary region | Resolved: AWS / `sa-east-1` | ADR-0001 records RDS PostgreSQL, Cognito, private S3, SES and API authority; it must not reopen selection. |
| Web/API framework | Resolved: React + Vite strict TypeScript Web / NestJS strict TypeScript API on Fastify | G-01 records its technical-criteria rationale before any package installation. |
| Persistence, contract and design system | Resolved: Drizzle migrations, contract-first OpenAPI, Tailwind + Radix + Movune tokens | Plans 14/16 own contract and persistence evidence; Plans 18/19 own browser design evidence. |
| Deployment and technical telemetry | Resolved target: CDK TypeScript, ECS/Fargate, OpenTelemetry/CloudWatch | Source and local synth/telemetry seams may be tested, but there is no deployment in Phase 1. |
| AWS account/IAM/network/encryption/backup/retention/SES | Controlled configuration | Owner and prerequisites in ADR-0001 before provisioning; no resources created by this phase plan. |
| Access/refresh session duration | Resolved for Phase 1 | Plan 06 proves 15-minute access, refresh of at most 30 days, rotation and revocation with synthetic fixtures. |
| Cookie, exact CORS and CSRF | Controlled configuration | ADR-0001 values before session routes. |
| Package source and exact versions | Controlled configuration | Official provenance review before installation; the API client is published only from `movune-api` and consumed as an exact GitHub Packages version by `movune-app`. |
| Local test database | Controlled local harness | Plan 16 uses disposable PostgreSQL 16 with synthetic fixtures inside `movune-api`, never RDS. |
| Cognito adapter | Server-only API dependency | Plan 12 wires the modular official client in `app.ts`/`server.ts`; tests inject a fake port. |
| Invitation delivery | Server-only Movune seam | Plan 12 defines `InvitationDelivery`, an injected synthetic inbox and safe receipts; Plan 04 persists a post-commit outbox bound to the pending membership. Production composition must receive a real future adapter explicitly and cannot choose the fake. |
| Cognito pre-provisioning contract | Controlled configuration | G-01 records `AllowAdminCreateUserOnly`, `PreventUserExistenceErrors`, API-only administration and `AdminCreateUser` with `MessageAction: SUPPRESS`; Plan 12 proves the descriptor and command against a fake. |
| Foundation permission matrix | Resolved for Phase 1 | D-03/D-04 contract and Plan 03 tests. |
| Public sign-up | Resolved: prohibited by D-01 | Plans 04, 05, 08 and 10 prove invitation-only lifecycle. |
| Personal-session D-04 semantics | Resolved for Phase 1 | Plan 06 proves unit is not applicable to a personal, non-unit-owned resource. |

## Foundation-only permission matrix

| Role / subject | Allowed actions | Explicitly not granted in Phase 1 |
|---|---|---|
| Administradora | `foundation.invitation.manage`, `foundation.audit.read`, own-session management | Any patient, Agenda, clinical, finance, offer or specialty action |
| Profissional | own-session management | Bootstrap, invitation/audit foundation management and all domain actions |
| Recepção | own-session management | Bootstrap, invitation/audit foundation management and all domain actions |
| Restricted operator command | First-org bootstrap via server-held one-time capability | Browser, public HTTP, authenticated-admin prerequisite |

Every domain/foundation action is evaluated by D-04. For `identity.session.self`, organization membership, `core.identity` capability, `identity.session.self` permission and `self` responsibility apply. Unit has no semantic resource to evaluate and a supplied unit is ignored/rejected; Plan 06 proves it cannot become an authorization bypass. This exception applies only to personal identity security, never later unit-owned resources.

## Slice sequence

1. Plan 01: AWS-controlled configuration, package provenance and D-09 development-branch preflight.
2. Plans 11/13: independent API/Web manifests and reviewed initial lockfiles.
3. Plans 14–20: small API and Web foundation slices for generation, server, database, synth, UI and CI.
4. Plan 02: tested API synthetic database tracer.
5. Plans 25/26: explicit owner approval to open, review and merge the bootstrap API feature PR to `dev`, then create the identity API branch from that updated `dev` head; never `master`.
6. Plan 21: explicit owner approval and immutable client-release tag on the reviewed bootstrap `dev` commit.
7. Plan 22: exact released-client Web tracer.
7. Plan 23: explicit API tracer integration review before identity/access expansion.
8. Plan 03: access migration and five-dimension pure policy.
9. Plan 12: concrete server-only Cognito adapter, fakeable G-01 configuration contract and composition-root injection.
10. Plan 04: first bootstrap plus authorized organization invitation/resend lifecycle, delivery outbox and recoverable synthetic dispatch proof.
11. Plan 05: bound activation and non-enumerating recovery.
12. Plan 06: sessions, rotation, revocation and observable login rate limit.
13. Plan 07: API effective-access bootstrap and denials.
14. Plan 08: public identity routes.
15. Plan 09: authenticated shell, unit context and personal sessions UI.
16. Plan 10: browser security regression and CI.
17. Plan 24: separate owner-approved identity API and Web feature-branch pushes and PRs to `dev`, never to `master`.

## Deferred boundary

No client, Agenda, specialty, clinical, document upload, offer, finance, integration, public signup, or generic role/domain permission behavior belongs to this skeleton. Private S3 and SES are planned AWS capabilities only; this phase neither provisions them nor claims real delivery or legal compliance. The synthetic inbox validates the Movune-owned delivery boundary only and is not an SES sender.
