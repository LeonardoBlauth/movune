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
| G-01 | FOUND-01 | ADR checkpoint in Plan 01 | D-01–D-09, repository ownership, dev-derived bootstrap/identity feature-branch policy, NestJS/Fastify, Drizzle, Web design boundary, AWS/Cognito controls and package provenance are approved before installs or provisioning. |
| API toolchain | FOUND-01 | pnpm --dir ../movune-api run api-client:check; test toolchain; typecheck; build | Canonical local OpenAPI 3.1 generates checked types with openapi-typescript and the exported openapi-fetch factory; Nest tests use the Fastify adapter and local PostgreSQL is disposable and synthetic. |
| Client release | FOUND-01 | Plans 25/26 owner-approved bootstrap API integration to dev, identity branch creation from that updated dev head, then Plan 21 tag-triggered GitHub Packages release record | Only movune-api publishes an exact private client version from a reviewed dev commit; movune-app has package-read only. |
| Web toolchain | FOUND-01 | pnpm --dir ../movune-app test -- toolchain; typecheck; build | App is independently runnable, uses the approved Tailwind/Radix token boundary and has no server/AWS dependency. |
| Infrastructure source | FOUND-01 | pnpm --dir ../movune-api run infra:synth | CDK source targets ECS/Fargate and can synthesize without provisioning or cloud credentials. |
| Cross-repo tracer | FOUND-01 | Plan 02 API tracer, Plan 23 integration checkpoint, and Plan 22 app browser test | Pinned generated client invokes API-owned synthetic status probe; browser holds no provider/database access; identity/access expansion follows explicit tracer review. |
| Development integration | FOUND-01, AUTH-01, AUTH-02, ACCESS-01, ACCESS-02 | Plans 25/26 bootstrap integration, Plan 26 identity branch creation and Plan 24 identity/Web checkpoints | Bootstrap reaches `dev` only through its owner-approved PR; identity starts from that updated `dev` head and identity/Web changes reach `dev` only through separate owner-approved PRs; no direct `master` mutation, PR or merge occurs. |
| Access policy | ACCESS-01 | API access-policy test and synthetic migration | Five independent access dimensions and organization/unit persistence backstop. |
| Identity lifecycle | AUTH-01, AUTH-02 | API bootstrap, invitation, identity and session test suites | Organization-bound invite/activation, recovery nonenumeration, session rotation/revocation and redaction. |
| Effective access + app shell | ACCESS-01, ACCESS-02 | API access suite plus app access suite | API resolves access; Web only presents it. |
| Browser security | AUTH-02, ACCESS-02 | App security suite | No credential storage, controlled origin/cookie behavior and generic recovery/throttle feedback. |
| Repository CI | QUALITY-01 | API and App CI runs their frozen-install, test, typecheck, build, dependency-audit and secret-scan checks | CI never provisions AWS, sends mail or uses real personal data. |

## Cross-repository release rule

1. Bootstrap API change updates canonical local OpenAPI and passes deterministic openapi-typescript generation/API tests on `feature/secure-foundation-api-bootstrap`.
2. After that owner-approved bootstrap PR is merged to `dev`, movune-api creates `feature/secure-foundation-api-identity` from the updated `dev` head. The trusted tag-triggered workflow may then publish the bootstrap client from an owner-approved immutable api-client-v* tag on that reviewed `dev` commit.
3. movune-app pins exactly that version, refreshes its lockfile through GitHub Packages and runs its own checks.
4. A package mismatch or inaccessible package fails closed; neither repository falls back to file links, copied DTOs or unpublished source.

## Final Phase 1 evidence

- Both repositories have independent CI evidence, with no committed credential or prototype dependency.
- The API has a synthetic-only test database and server-only AWS adapters.
- The Web uses a pinned generated package and exposes no AWS, database, Cognito or session secret.
- The owner has completed the bootstrap integration/package-release checkpoints; identity and Web remain separate dev-targeted feature reviews, and no AWS account resource or real clinic record is required.
