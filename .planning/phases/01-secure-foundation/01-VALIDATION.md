# Phase 1 validation matrix

**Status:** revised for independent repositories; no command here has yet been observed as passing.

## Repository layout assumed by every check

    parent/
      movune/       # this documentation and prototype repository
      movune-api/   # NestJS-on-Fastify API, Drizzle migrations, OpenAPI, published client and CDK source
      movune-app/   # React + Vite strict-TypeScript application with Tailwind/Radix tokens

The prototype is never imported or built by a V1 check. Synthetic local data only.

| Gate | Requirement | Command / evidence | Must prove |
| --- | --- | --- | --- |
| G-01 | FOUND-01 | ADR checkpoint in Plan 01 plus Plan 27 receipt | D-01–D-09, repository ownership, dev-derived bootstrap/identity feature-branch policy, NestJS/Fastify, Drizzle, Web design boundary, AWS/Cognito controls, package provenance, recorded immutable master baseline SHA and one machine-readable exact Node/Corepack/pnpm/Docker/Testcontainers/CI toolchain contract are approved before installs or provisioning. |
| API toolchain | FOUND-01 | pnpm --dir ../movune-api run api-client:check; test toolchain; typecheck; build | Canonical local OpenAPI 3.1 generates checked types with openapi-typescript and the exported openapi-fetch factory; Nest tests use the Fastify adapter and local PostgreSQL is disposable and synthetic. |
| Client releases | FOUND-01, AUTH-01, AUTH-02, ACCESS-01 | Plans 25/26 bootstrap integration and 0.1.0 release; Plans 28/29 identity integration and 0.2.0 release; Plan 30 exact Web pin | Only movune-api publishes immutable exact client versions whose tag commit exactly equals the reviewed dev SHA; movune-app has package-read only and upgrades before using new API operations. |
| Web toolchain | FOUND-01 | pnpm --dir ../movune-app test -- toolchain; typecheck; build | App is independently runnable, uses the approved Tailwind/Radix token boundary and has no server/AWS dependency. |
| Infrastructure source | FOUND-01 | pnpm --dir ../movune-api run infra:synth | CDK source targets ECS/Fargate and can synthesize without provisioning or cloud credentials. |
| Cross-repo tracer | FOUND-01 | Plan 02 API tracer, Plan 23 integration checkpoint, and Plan 22 app browser test | Pinned generated client invokes API-owned synthetic status probe; browser holds no provider/database access; identity/access expansion follows explicit tracer review. |
| Development integration | FOUND-01, AUTH-01, AUTH-02, ACCESS-01, ACCESS-02 | Plans 25/26 bootstrap integration, Plans 28/29 identity integration/release, Plans 24/31 Web integration | Bootstrap, identity and Web changes each reach `dev` only through owner-approved PRs; every gate compares current master exactly to the recorded G-01 baseline; no direct `master` mutation, PR or merge occurs. |
| Access policy | ACCESS-01 | API access-policy test and synthetic migration | Five independent access dimensions and organization/unit persistence backstop. |
| Identity lifecycle | AUTH-01, AUTH-02 | API bootstrap, invitation, identity and session test suites | Organization-bound invite/activation, recovery nonenumeration, session rotation/revocation and redaction. |
| Effective access + app shell | ACCESS-01, ACCESS-02 | API access suite plus app access suite | API resolves access; Web only presents it. |
| Browser security | AUTH-02, ACCESS-02 | App security suite | No credential storage, controlled origin/cookie behavior and generic recovery/throttle feedback. |
| Repository CI | QUALITY-01 | API and App CI runs their frozen-install, test, typecheck, build, dependency-audit and secret-scan checks | CI never provisions AWS, sends mail or uses real personal data. |

## Cross-repository release rule

1. Bootstrap API change updates canonical local OpenAPI and passes deterministic openapi-typescript generation/API tests on `feature/secure-foundation-api-bootstrap`.
2. After that owner-approved bootstrap PR is merged to `dev`, movune-api creates `feature/secure-foundation-api-identity` from the updated `dev` head. The Web branch rebases locally on that reviewed development commit. The trusted tag-triggered workflow publishes bootstrap client `0.1.0` only when `api-client-v0.1.0` resolves exactly to that reviewed `dev` SHA.
3. API telemetry and API CI are included in the identity API feature before its PR. movune-app pins `0.1.0` only for the foundation tracer. After the identity API PR is separately reviewed and merged to `dev`, the API regenerates its canonical types and publishes immutable `0.2.0` only when `api-client-v0.2.0` resolves exactly to the recorded reviewed `dev` SHA. The Web branch rebases locally again, pins `0.2.0`, then adds its own CI before its PR.
4. The final Web PR is reviewed and merged only to `dev`; the phase does not open or merge a production PR.
5. A package mismatch or inaccessible package fails closed; neither repository falls back to file links, copied DTOs or unpublished source.

## Final Phase 1 evidence

- Both repositories have independent CI evidence, with no committed credential or prototype dependency.
- The API has a synthetic-only test database and server-only AWS adapters.
- The Web uses a pinned generated package and exposes no AWS, database, Cognito or session secret.
- The owner has completed bootstrap and identity API integrations/releases plus the final Web integration to `dev`; no AWS account resource or real clinic record is required.
