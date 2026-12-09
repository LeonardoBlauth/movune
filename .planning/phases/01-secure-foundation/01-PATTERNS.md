# Phase 1: Secure foundation - Pattern Map

**Mapped:** 2026-11-09  
**Files classified:** 32 proposed file groups  
**Tracked code analogs found:** 0 / 32

## Scope and evidence boundary

Phase 1 is a **new Web/API architecture**, not an incremental persistence/authentication layer for the current local-state prototype. The authoritative split is Web (presentation and local interaction state) -> Movune API (rules, authorization, persistence and audit) -> managed services. The product sources require access to be evaluated by organization, unit, enabled module, permission and responsibility; UI visibility is not authorization.

The nearest implementation examples are in the local `movune-dashboard` prototype, but every inspected prototype path is untracked in this working tree (`git ls-files -- <path>` returned no path). Per the tracked-source gate, this document deliberately does **not** assign them as code analogs or quote them as copy sources. They remain useful, non-authoritative UX/rule references only: Portuguese labels, visible focus, semantic controls, semantic CSS tokens, pure testable rules and adjacent Node tests. They must not supply session, persistence, authorization or API patterns.

Tracked planning/documentation sources establish the reusable requirements:

- `.planning/phases/01-secure-foundation/01-CONTEXT.md` — invitation-only lifecycle, three initial roles, five access dimensions, first-class organization/unit, separate Web and API.
- `.planning/codebase/CONVENTIONS.md` — isolate testable product rules from rendering; use deterministic synthetic scenarios; communicate state with text as well as color.
- `docs/product/interface-architecture.md:395-408` — navigation is contextual, enablement and permission remain distinct, and responsive/accessibility behavior is preserved.
- `docs/design/design-principles.md:23-38, 50-60, 144-150` — effective-context composition, no user-facing “Core”, authorized navigation only, focus/semantic/error requirements.

`docs/architecture/technical-foundations.md` was consulted as the architecture authority but is currently untracked, so it is cited as normative context rather than a code analog.

## File Classification

Proposed paths come from `01-RESEARCH.md` architecture and validation sections; they are not existing files. A dash in **Closest tracked analog** means no tracked source implementation exists.

| New/Modified File | Role | Data Flow | Closest tracked analog | Match quality |
|---|---|---|---|---|
| `../movune-api/package.json` | config | batch | — | none; API workspace scripts |
| `../movune-api/tsconfig.json` | config | transform | — | none |
| `../movune-api/.github/workflows/ci.yml` | config | batch | — | none |
| `../movune-app/package.json` | config | batch | — | none; Web workspace scripts |
| `../movune-api/src/app.module.ts` | service | request-response | — | none; new NestJS composition root |
| `../movune-api/src/main.ts` | service | request-response | — | none; Fastify adapter bootstrap |
| `../movune-api/src/plugins/config.ts` | config | request-response | — | none |
| `../movune-api/src/plugins/security.ts` | middleware | request-response | — | none |
| `../movune-api/src/plugins/auth.ts` | middleware | request-response | — | none |
| `../movune-api/src/plugins/effective-access.ts` | middleware | request-response | — | none |
| `../movune-api/src/plugins/audit.ts` | middleware | event-driven | — | none |
| `../movune-api/src/plugins/errors.ts` | middleware | request-response | — | none |
| `../movune-api/src/db/schema.ts` | model | CRUD | — | none; new Drizzle schema |
| `../movune-api/src/db/migrations/0000_secure_foundation.sql` | migration | transform | — | none |
| `../movune-api/src/modules/access/effective-access.ts` | service | request-response | — | none |
| `../movune-api/src/modules/access/policy.ts` | service | transform | — | none |
| `../movune-api/src/modules/access/routes.ts` | route | request-response | — | none |
| `../movune-api/src/modules/identity/service.ts` | service | request-response | — | none |
| `../movune-api/src/modules/identity/routes.ts` | route | request-response | — | none |
| `../movune-api/src/modules/identity/schemas.ts` | utility | transform | — | none |
| `../movune-api/src/modules/invitations/service.ts` | service | request-response | — | none; D-01 organization-bound invitation lifecycle |
| `../movune-api/src/modules/invitations/routes.ts` | route | request-response | — | none; server-authorized `foundation.invitation.manage` |
| `../movune-api/openapi/openapi.yaml` | contract | source | — | canonical local OpenAPI 3.1 source |
| `../movune-api/packages/api-client/src/types.ts` | model | generated | — | committed openapi-typescript output |
| `../movune-api/packages/api-client/src/index.ts` | utility | transform | — | openapi-fetch factory over generated types |
| `../movune-api/test/app.factory.ts` | utility | request-response | — | none |
| `../movune-api/test/identity.integration.test.ts` | test | request-response | — | none |
| `../movune-api/test/invitations.integration.test.ts` | test | request-response | — | none; invite/resend and negative authorization coverage |
| `../movune-api/test/access.integration.test.ts` | test | request-response | — | none |
| `../movune-app/src/api/client.ts` | service | request-response | — | none |
| `../movune-app/src/features/access/AccessProvider.tsx` | provider | request-response | — | none |
| `../movune-app/src/features/identity/*.tsx` and `../movune-app/src/features/access/UnitSelector.tsx` | component | request-response | — | none; new access surfaces |

## Pattern Assignments

There is no safe source-code copy assignment because the V1 architecture does not exist and the available prototype code is untracked. The following are **normative construction assignments** for the planner, derived from Phase 1 research and tracked product conventions. They intentionally distinguish a pattern to build from an existing implementation to copy.

### Workspace and quality baseline

**Files:** `../movune-api/package.json`, `../movune-api/tsconfig.json`, `../movune-api/.github/workflows/ci.yml`, `../movune-app/package.json`, `../movune-app/.github/workflows/ci.yml`

**Superseded topology:** the earlier single-workspace pattern is replaced by the approved two-repository boundary below.

### Independent repository and contract pattern

**Pattern:** three sibling repositories: `movune` remains documentation/prototype, `movune-api` is the independent NestJS modular-monolith API workspace using the Fastify adapter, and `movune-app` is the independent strict-TypeScript React/Vite workspace. `movune-api/openapi/openapi.yaml` is canonical and contract-first. It deterministically generates private `@leonardoblauth/movune-api-client`; an owner-approved immutable `api-client-v*` tag on a reviewed `dev` commit triggers its GitHub Packages publication, then `movune-app` pins that released semver version. Do not install V1 dependencies inside the prototype dashboard, import the prototype, copy transport DTOs, use file/Git dependencies, let Nest generate a competing OpenAPI source, publish from an unreviewed feature ref, or let the Web publish a client package.

**Scripts to establish:** `test:api`, `test:web`, `lint`, `typecheck`, `build`, migration check and dependency/secret scanning. CI must run the corresponding deterministic controls; no CI result should be claimed until observed.

**Testing convention to retain:** test an observable rule/contract with synthetic data. The prototype’s adjacent Node test style is a reference only, not a source-code analog. API tests should use Nest testing modules and the injected Fastify adapter; browser flows should use Playwright.

### API composition and security plugins

**Files:** `../movune-api/src/app.module.ts`, `main.ts`, `modules/*`, `config/*`, `common/security/*`, `common/errors/*`

**Pattern:** construct a Nest application factory with the Fastify adapter, validate configuration at startup, register exact-origin CORS/security headers/rate limits centrally, then import explicit application modules. Keep `main.ts` to process startup/shutdown; tests create the Nest testing module and call the injected Fastify adapter rather than bind a port.

**Error/logging rule:** public auth failures are generic; structured logs/audit use explicit allowlists. Never serialize request bodies, passwords, tokens, `Authorization`, cookies, complete identity objects, clinical or financial payloads.

**Avoid:** ad-hoc parsing middleware; reflected credentialed CORS; provider/service secrets in Web configuration; logging entire errors/requests.

### Web design-system boundary

**Files:** `../movune-app/src/styles/tokens.css`, `../movune-app/src/styles/index.css`, `../movune-app/src/components/ui/*`

**Pattern:** Tailwind supplies layout and utility generation; Movune tokens define semantic visual values; Radix primitives provide accessible behavior for dialogs, menus, selects and popovers without imposing a visual theme. Keep copy and operational state in feature modules, not inside generic primitives.

**Avoid:** importing the prototype stylesheet, arbitrary specialty-specific tokens, a second component-library theme, or a visually unreviewed Radix default.

### Infrastructure and observability boundary

**Files:** `../movune-api/infra/*`, `../movune-api/src/common/observability/*`, `../movune-api/src/common/outbox/*`

**Pattern:** CDK TypeScript models intended AWS resources and can synthesize locally; deployment is a separate approved action. OpenTelemetry emits allowlisted technical telemetry to CloudWatch; Movune audit records remain domain history. A database transaction persists the domain change, audit event and outbox record together. SQS is not configured until a concrete asynchronous consumer exists.

**Avoid:** provisioning from tests or CI, placing infrastructure in the Web repository, putting clinical/financial content or credentials into telemetry, and using logs as the audit trail.

### Database and authorization data boundary

**Files:** `db/schema.ts`, `db/migrations/0000_secure_foundation.sql`, `modules/access/effective-access.ts`, `modules/access/policy.ts`

**Pattern:** Movune owns organization, unit, identity link, membership, module enablement, role, permission grant, responsibility assignment, session metadata and append-only audit relations. Every organization-owned resource begins with organization context and includes unit when the operation requires it. Use reviewed SQL migration plus Drizzle schema; database RLS is a backstop, never the sole policy.

**Effective-access contract (from research; illustrative names, not an existing source):**

```ts
type EffectiveAccess = Readonly<{
  actorId: string;
  organizationId: string;
  accessibleUnitIds: readonly string[];
  enabledCapabilities: readonly string[];
  grantedPermissions: readonly string[];
  responsibilities: readonly string[];
}>;
```

Resolve it server-side from the authenticated identity and validated selected context. Pass the immutable result to use cases/repositories/audit; never accept client `organizationId`, role or unit as authority.

**Avoid:** provider organization as the only authorization model; `isAdmin` shortcut; lookup-by-ID then role check; unscoped repository queries; clinical/financial models or future operational grants in this phase.

### Identity lifecycle and session BFF

**Files:** `../movune-api/src/plugins/auth.ts`, `../movune-api/src/modules/identity/schemas.ts`, `service.ts`, `routes.ts`, `../movune-api/openapi/openapi.yaml`, `../movune-api/packages/api-client/src/types.ts`

**Pattern:** routes validate request DTOs, delegate to an identity service, and turn a managed identity subject into Movune-owned pending membership/access state. The managed identity client is server-only. The Web posts credentials only to Movune API; short-lived access token lives only in browser memory, while a longer-lived refresh credential is Secure, HttpOnly and path-limited. Refresh rotates its own session; logout/recovery revokes authorized session(s).

**Required route families:** restricted first-organization bootstrap, authenticated `foundation.invitation.manage` with resend, invitation activation (no public sign-up), login, recovery request/confirm, refresh/logout, session list/revoke and current access bootstrap. The invitation manager is API-authorized and uses a server-only Cognito adapter. Recovery request gives identical body/status/comparable work for known and unknown addresses. Activation proof is unpredictable, temporary and single-use; it consumes a pre-bound pending membership rather than choosing scope from the browser.

**Avoid:** custom password hashing/reset/refresh implementations; session identifiers or refresh/access tokens in local storage; a successful activation granting arbitrary scope; recovery responses, timing or telemetry that enumerate accounts.

### Effective-access transport and protected proof route

**Files:** `../movune-api/src/plugins/effective-access.ts`, `../movune-api/src/modules/access/routes.ts`, `../movune-api/openapi/openapi.yaml`, `../movune-api/packages/api-client/src/types.ts`

**Pattern:** authenticate first, resolve `EffectiveAccess`, place it in request context, and apply permission/responsibility predicate at the use-case boundary. `GET /me/access` returns only the effective context used for navigation/unit selection, not domain records. Include a protected non-domain route to demonstrate allow and deny behavior before later domain modules exist.

**Server obligations:** scope every read/write/job/audit/storage operation by organization and applicable unit; independently require enabled module, permission and responsibility. A UI conditional is not a substitute.

### Audit events

**File:** `../movune-api/src/plugins/audit.ts` (with schema/migration support)

**Pattern:** append an audit event for invite, activation, recovery/reset, login, logout, revocation and denied access. Capture actor, outcome, correlation identifier and resolved access context; redact all credentials/tokens/sensitive payloads. Do not make audit a best-effort client event.

### API tests

**Files:** `test/app.factory.ts`, `identity.integration.test.ts`, `access.integration.test.ts`

**Pattern:** create isolated API/db/provider fixtures containing only synthetic organization, unit and identity data. Assert response contract plus side effects/absence of side effects. Exercise negative paths as first-class behavior:

- invited user activates once; no public registration route;
- known and unknown recovery requests are observationally equivalent;
- refresh replay and revoked session are denied;
- one device session can be revoked without revoking an unrelated one;
- each organization/unit/module/permission/responsibility denial produces no protected result;
- audit event exists without secret-bearing fields.

Never seed patient, clinical or financial records in Phase 1 tests.

### Web access surfaces and contextual shell

**Files:** `../movune-app/src/api/client.ts`, `features/access/AccessProvider.tsx`, `features/identity/*.tsx`, `features/access/UnitSelector.tsx`

**Pattern:** Web owns forms, focus, loading/error state and memory-only access token; its API client calls the Movune API and receives the bootstrap context. Rendering adapts solely to returned `EffectiveAccess`. Show the unit selector only if the user has access to more than one unit. Navigation excludes unenabled or unauthorized modules rather than rendering them as disabled operational destinations. Do not add a “Core” nav item.

**Reusable UX conventions (not persistence):** Portuguese (Brazil) labels; semantic native controls; visible focus; text/icon/shape in addition to color; accessible inline errors; preserved entered data after recoverable failure; keyboard-managed dialogs/drawers with focus return. Recreate semantic CSS tokens in the new Web app rather than importing prototype styles or local state.

**Avoid:** direct database/provider browser SDK calls; refresh persistence in local storage; client role booleans as authorization; mechanically shrinking desktop shell into mobile; showing unauthorized actions/data as disabled items.

## Shared Patterns

### Naming

- Name domain rules by outcome (`resolveEffectiveAccess`, `requirePermission`, `revokeSession`) rather than UI placement.
- Keep Portuguese for human-facing copy and English, explicit domain terms for code/transport. Retain the approved role labels `Administradora`, `Profissional` and `Recepção` in presentation/seed vocabulary; do not turn roles into the sole policy primitive.
- Use `organization`, `unit`, `module/capability`, `permission`, `responsibility`, `membership` and `session` consistently. Do not conflate enablement, authorization or personal preference.

### UI tokens and accessibility

New CSS tokens should be semantic (`--surface-*`, `--text-*`, `--border-*`, `--focus-ring`, `--status-*`) rather than specialty/domain names. Neutral surfaces dominate; teal is action/focus/selection punctuation. Preserve light/dark and enlarged-text behavior without persisting local prototype preference state. Treat all auth errors and status changes as text-plus-noncolor semantics.

### Data and request boundary

Shared contract types/schemas describe only HTTP DTOs. They must not export database clients, ORM tables, server secrets or a way for the Web to construct/override `EffectiveAccess`. Validate untrusted inputs at routes; validate scope server-side; run state changes in a transaction where identity/membership/audit must agree.

### Test and fixture discipline

Use synthetic deterministic fixtures and injectable clock/provider boundaries. API injection tests cover policies/HTTP; Playwright covers cookie attributes, CORS/CSP/browser storage, form errors, focus and the conditional unit selector. A test may inspect user-visible output, but must not tie itself to the prototype's monolithic component source.

## Anti-Patterns for the Planner to Exclude

1. Retrofitting real authentication, database storage or API authority into `movune-dashboard` local React state.
2. Browser-to-database or browser-to-managed-identity access, or shipment of service secrets in a Web bundle.
3. One-dimensional role checks, `isAdmin`, trusting body/query tenant IDs or using hidden UI as a guard.
4. Public registration, account-enumerating recovery, reusable activation/recovery links or recovery that creates a session.
5. Tokens in local/session storage, plaintext refresh values in the database, guessed token lifetime/SameSite/CSRF settings presented as approved decisions.
6. Logging whole request/error objects or security emails/audit entries with credentials, tokens, clinical or financial data.
7. Adding client, Agenda, clinical, Pilates or finance persistence/models/permissions before their owning phases.
8. Copying untracked prototype files into V1 or treating their visual permission state as security evidence.

## No Analog Found

All 32 classified file groups have no tracked implementation analog. The repository contains tracked planning and product conventions, but no tracked API, database, identity, authorization, CI or V1 Web source. The planner must implement the researched architecture from the documented contracts and preserve the explicit checkpoints: human verification of flagged packages, AWS account/IAM/retention configuration readiness, minimal bootstrap permission matrix and session/cookie/CSRF policy. AWS and `sa-east-1` are resolved, not checkpoint decisions.

## Metadata

**Analog search scope:** repository root, `movune-dashboard/app`, `movune-dashboard/components`, `movune-dashboard/lib`, `movune-dashboard/test`, workspace/CI paths.  
**Tracked-source check:** `git ls-files` verified that the examined prototype files are not tracked; they are excluded from analog assignments.  
**Pattern extraction date:** 2026-11-09
