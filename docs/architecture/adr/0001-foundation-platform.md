# ADR-0001: Foundation platform and controlled configuration

**Status:** Accepted for planning; no infrastructure has been provisioned.  
**Date:** 2026-11-10

## Context

Movune starts with one clinic operator, but must preserve organization isolation,
unit context, authorization and modular growth from the first real record. The
current `movune` repository remains the documentation and prototype reference;
it is not a production runtime workspace.

## Decisions

### D-01 — Invitation-only initial access

There is no public self-sign-up. An organization-bound invitation creates a
pending activation path, where the invited person defines their own password.

### D-02 — Non-enumerating recovery

Password recovery is separate from activation and returns a generic response
that does not disclose whether an account exists.

### D-03 — Initial roles

The initial roles are **Administradora**, **Profissional** and **Recepção**.

### D-04 — Effective authorization

Every API authorization decision considers organization, accessible unit,
enabled module, permission and responsibility. The browser is never the final
authority.

| Role | Allowed actions | Denied actions |
| --- | --- | --- |
| Administradora | `foundation.invitation.manage`, `foundation.audit.read`, `identity.session.self` | Client, Agenda, clinical, offer, finance and specialty actions |
| Profissional | `identity.session.self` | `foundation.invitation.manage`, `foundation.audit.read`, bootstrap and all domain actions |
| Recepção | `identity.session.self` | `foundation.invitation.manage`, `foundation.audit.read`, bootstrap and all domain actions |

### D-05 — Organization and unit

The first clinic has one unit, but organization and unit are first-class data
and authorization boundaries from the first stored resource. The unit selector
appears only for a user with access to more than one unit.

### D-06 — Repository and application boundaries

`movune-api` owns the NestJS/TypeScript modular-monolith API on the Fastify
adapter, Drizzle schemas and versioned SQL migrations, server-only AWS adapters,
authorization, auditability, canonical contract-first OpenAPI 3.1 source, and
the private generated client package. `movune-app` owns the strict-TypeScript
React + Vite web application. `movune` remains documentation and prototype only.

The API publishes `@leonardoblauth/movune-api-client`. The package is private by
GitHub Packages repository visibility and access policy; its manifest must not
use npm's `private: true`. The API owns the canonical OpenAPI source;
`openapi-typescript` generates committed types and `openapi-fetch` supplies the
exported typed client factory. The Web pins a released exact version and never
copies transport DTOs or imports API source.

### D-07 — Managed platform

AWS is the V1 managed foundation:

- Amazon RDS for PostgreSQL in `sa-east-1`;
- Amazon Cognito for identity;
- private Amazon S3 for future documents;
- Amazon SES for transactional mail;
- ECS/Fargate as the API deployment target;
- CDK in TypeScript under `movune-api/infra`;
- OpenTelemetry and CloudWatch for technical observability.

The Movune API remains authoritative for domain rules, authorization,
persistence orchestration and auditability. Observability is not the audit trail.

### D-08 — Modular application shape and interface foundation

The API is a modular monolith with explicit boundaries: identity, access,
organizations, units, clients, agenda, physiotherapy, Pilates, offers, finance,
audit and notifications. Tailwind CSS, Radix UI primitives and Movune-owned
design tokens form the web foundation. A transactional outbox records durable
local events; Amazon SQS is not introduced until there is a real asynchronous
consumer.

### D-09 — Development and release flow

`master` is the production default branch. Development starts from `dev` on
named `feature/*`, `fix/*` or `update/*` branches. Pull requests target `dev`.
Only a complete, validated pull request from `dev` may later target `master`.

Phase 1 uses an API bootstrap branch for the first reviewed contract client,
then a separate API identity/access branch, and an independent web branch. Every
push, pull request, merge and client-release checkpoint compares the relevant
repository's current `master` commit with its G-01 baseline. No Phase 1 action
may push, merge or tag `master`.

## Cognito contract

Before any provisioning, Cognito configuration must retain:

- `AllowAdminCreateUserOnly` — no public self-registration;
- `PreventUserExistenceErrors` — account discovery is not exposed;
- API-only administration;
- `MessageAction: SUPPRESS` for Movune-controlled invitation delivery.

## Identity abuse-protection parameters

- Organization-bound activation proofs expire after 24 hours and are single-use.
- Password-recovery proofs expire after one hour and are single-use.
- Recovery requests are capped at three per e-mail address and ten per source IP in a rolling 15-minute interval. Recovery confirmation is capped at five attempts for the same e-mail and source-IP pair in that interval.
- Recovery responses remain generic for known, unknown and rate-limited addresses.
- The browser never supplies a recovery redirect URL; any later delivery redirect is selected only from server configuration.

## Session transport policy

- Access state lasts 15 minutes and remains only in Web application memory.
- Refresh sessions last at most 30 days, rotate and are revocable.
- Rotation has no grace period: a previous refresh credential is invalid immediately and replay receives a generic failure.
- There is no initial fixed device/session limit; users can revoke individual or all other sessions.
- Refresh transport is a host-only `Secure`, `HttpOnly`, `SameSite=Lax` cookie restricted to `/identity/refresh`.
- Credentialed CORS accepts only the exact configured HTTPS Web origin.
- Refresh and logout validate `Origin` and use an anti-CSRF token; the client does not choose a production origin or cookie domain.

## Controlled prerequisites, not provisioned resources

Before any AWS deployment, the accountable owner must define the AWS account
boundary, IAM roles, networking, encryption, backup/restore testing, retention,
private S3 policy, SES sender configuration, Web origin, cookie/CSRF strategy
and secret handling. No AWS resource, credential, real data or compliance claim
is created by this ADR.

## Package provenance ledger

The following exact versions were reviewed on 2026-11-10 against the npm
registry and their official publishers. The initial lockfiles may contain only
the packages needed by their respective workspace; no version range is allowed.

| Area | Package | Exact version | Official publisher/source |
| --- | --- | --- | --- |
| API | `@nestjs/common`, `@nestjs/core`, `@nestjs/platform-fastify`, `@nestjs/testing` | `12.4.2` | NestJS / npm |
| Tooling | `tsx` | `4.23.15` | privatenumber / npm |
| API | `fastify` | `5.12.8` | Fastify / npm |
| API | `rxjs` | `7.8.2` | ReactiveX / npm |
| API | `reflect-metadata` | `0.2.2` | rbuckton / npm |
| Data | `drizzle-orm` | `0.45.4` | Drizzle Team / npm |
| Data | `drizzle-kit` | `0.31.11` | Drizzle Team / npm |
| Data | `pg` | `8.23.1` | node-postgres / npm |
| Data | `@types/pg` | `8.23.1` | DefinitelyTyped / npm |
| Tests | `testcontainers`, `@testcontainers/postgresql` | `12.2.1` | Testcontainers / npm |
| Contract | `openapi-typescript` | `7.13.0` | openapi-ts / npm |
| Contract | `openapi-fetch` | `0.17.0` | openapi-ts / npm |
| Contract | `@leonardoblauth/movune-api-client` | `0.1.0` | Movune API / GitHub Packages |
| Web | `react`, `react-dom` | `19.3.1` | React / npm |
| Web | `@types/react`, `@types/react-dom` | `19.3.0` | DefinitelyTyped / npm |
| Web | `vite` | `8.3.7` | Vite / npm |
| Web | `@vitejs/plugin-react` | `6.3.0` | Vite / npm |
| UI | `tailwindcss`, `@tailwindcss/vite` | `4.3.5` | Tailwind Labs / npm |
| UI | `radix-ui` | `1.8.1` | Radix UI / npm |
| Quality | `typescript` | `5.9.3` | Microsoft / npm |
| Quality | `vitest` | `5.1.0` | Vitest / npm |
| Quality | `@playwright/test` | `1.65.0` | Microsoft / npm |
| Quality | `eslint` | `10.14.0` | ESLint / npm |
| Infrastructure | `aws-cdk-lib` | `2.275.0` | AWS / npm |
| Infrastructure | `constructs` | `10.8.1` | AWS CDK / npm |
| Server-only AWS | `@aws-sdk/client-cognito-identity-provider` | `3.1165.0` | AWS SDK for JavaScript / npm |
| Observability | `@opentelemetry/api` | `1.10.0` | OpenTelemetry / npm |
| Observability | `@opentelemetry/sdk-node` | `0.301.1` | OpenTelemetry / npm |

`typescript@5.9.3` is deliberately selected instead of TypeScript 7 because
`openapi-typescript@7.13.0` declares TypeScript 5.x compatibility. OpenAPI
generation uses only the local canonical schema. Remote schema generation,
another OpenAPI source, browser AWS SDKs, unpublished API source imports and
SQS without a real consumer are prohibited.

## Toolchain contract

The reviewed local and CI toolchain is:

```yaml
toolchain_contract:
  node: "v24.20.0"
  corepack: "0.35.0"
  pnpm: "11.24.0"
  docker_engine: "29.9.3"
  testcontainers: "12.2.1"
  ci_node: "v24.20.0"
  ci_pnpm: "11.24.0"
```

Docker Desktop must be running before the disposable PostgreSQL/Testcontainers
checks. The local engine was verified as `29.9.3` after this contract was
recorded. Dependency resolution is still prohibited until the D-09 worktree
checkpoint is complete.

## Consequences

Phase 1 may prepare local repositories and reviewed configuration only. It must
not provision AWS, publish a package, use real clinical/financial data or claim
production readiness.
