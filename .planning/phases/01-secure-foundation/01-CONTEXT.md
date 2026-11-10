# Phase 1: Secure foundation - Context

**Gathered:** 2026-11-09
**Status:** Ready for planning

<domain>
## Phase Boundary

Define and implement the secure base for the first real Movune user: an organization-bound identity lifecycle, secure sessions and recovery, effective organization/unit/module/permission access context, and a documented, testable technical foundation. This phase establishes the platform boundary; it does not deliver clients, Agenda, clinical care, offers or finance workflows.

</domain>

<decisions>
## Implementation Decisions

### Initial access and account lifecycle
- **D-01:** There is no public self-sign-up. The initial operational user receives an organization-bound email invitation, activates the account through a temporary link, and creates their own password. — **Reversibility:** costly — changing this later alters acquisition, identity, activation and security flows already relied on by real accounts.
- **D-02:** Password recovery remains a separate, non-enumerating flow; a recovery response must not disclose whether an account exists. — **Reversibility:** costly — it establishes a security contract across the login and recovery API surface.

### Initial access model
- **D-03:** Start with three simple roles: Administradora, Profissional and Recepção. The pilot may use only the roles it needs, but the model must support all three from the beginning.
- **D-04:** Every effective authorization decision considers organization, accessible unit, enabled module, permission and responsibility. UI visibility is only a convenience layer; the API is authoritative. — **Reversibility:** one-way — weakening or retrofitting tenant/access boundaries after storing real clinical and financial data would require risky data and authorization migrations.

### Organization and unit context
- **D-05:** The initial clinic starts with one unit, while organization and unit remain first-class data and authorization boundaries from the first stored resource. The unit selector appears only when the signed-in user can access more than one unit.

### Technical foundation
- **D-06:** Keep three independent concerns in two implementation repositories: this `movune` repository remains documentation and prototype only; `movune-api` owns the NestJS/TypeScript modular-monolith API running on the Fastify adapter, Drizzle schemas and versioned SQL migrations, server-only AWS adapters, authorization, auditability, the contract-first canonical OpenAPI source and private `@leonardoblauth/movune-api-client` publication through GitHub Packages; `movune-app` owns the strict-TypeScript React + Vite Web application and consumes an explicitly pinned generated client version. The API owns domain enforcement, authorization, persistence and auditability; the Web app owns presentation and local interaction state. — **Reversibility:** costly — replacing repository, framework or contract ownership later changes every operational contract, release path and authorization boundary.
- **D-07:** Use AWS as the managed V1 foundation: Amazon RDS for PostgreSQL in `sa-east-1` (São Paulo), Amazon Cognito for identity, Amazon S3 private storage and Amazon SES for transactional e-mail. The API deployment target is ECS/Fargate, with AWS CDK/TypeScript source under `movune-api/infra`; OpenTelemetry and CloudWatch provide technical observability without replacing the Movune audit trail. The Movune API remains the authority for rules, authorization, persistence orchestration and auditability. — **Reversibility:** costly — changing identity, database, storage, delivery or deployment providers after real records and sessions exist requires migration, credential rotation, data-transfer and continuity work.
- **D-08:** Use Tailwind CSS, Radix UI primitives and Movune-owned design tokens for the Web; use a transactional outbox for durable local event recording and introduce SQS only when an actual asynchronous consumer needs it. The first API remains a modular monolith with explicit module boundaries; neither UI primitives nor asynchronous infrastructure create a user-facing module or justify microservices. — **Reversibility:** costly — changing the styling system, module boundary or durable-event mechanism after user-facing flows and integrations depend on them creates broad migration and consistency risk.
- **D-09:** `master` remains the production default branch. All implementation starts from `dev`, uses a named `feature/*`, `fix/*` or `update/*` branch, and reaches `master` only through a complete, validated pull request from `dev`. Phase 1 uses `feature/secure-foundation-api-bootstrap` for the API workspace, canonical contract, generated client and trusted publication workflow; that branch is owner-reviewed and merged only to `dev` before the first client tag. A second `feature/secure-foundation-api-identity` branch is then created from the updated `dev` for the remaining API identity/access work and receives its own final pull request to `dev`; `feature/secure-foundation-app` remains the independent Web branch. An owner-approved immutable `api-client-v*` tag on the reviewed `dev` bootstrap commit triggers the private client publication. The API contract uses canonical local OpenAPI 3.1 as its single source, with `openapi-typescript` generating committed types and `openapi-fetch` providing the exported typed fetch-client factory. — **Reversibility:** costly — changing the release and contract paths after dependents consume published client versions risks incompatible production deliveries.

### Locked release and toolchain clarification
- The bootstrap contract is published only as immutable `@leonardoblauth/movune-api-client@0.1.0`. After identity/access work is reviewed and merged to `dev`, the canonical contract is regenerated, versioned and published separately as immutable `0.2.0`; the Web must pin `0.2.0` before it calls any identity or effective-access operation. No browser fallback may copy DTOs or consume unpublished API source.
- Before either first lockfile is resolved, G-01 records and the execution receipt verifies the supported Node.js, Corepack, pnpm, Docker engine and Testcontainers package baselines plus matching CI setup. Exact values come from provenance review, never an unreviewed planner default.
- The completed API identity branch and Web branch are both integrated only to `dev` through separate owner-approved PR merges. A future `dev` to `master` production PR remains outside Phase 1.
- G-01 records the immutable `master` baseline SHA before runtime work. Each API/Web PR, integration and client-release gate compares its fetched `origin/master` to that exact recorded SHA; ancestry checks do not replace this comparison. The `api-client-v0.1.0` and `api-client-v0.2.0` tags must resolve exactly to the reviewed `dev` SHA recorded for their respective merges.
- API telemetry and `movune-api/.github/workflows/ci.yml` are completed on `feature/secure-foundation-api-identity` before its PR to `dev`. Web CI remains only on `feature/secure-foundation-app`. The unpushed Web branch rebases locally after bootstrap integration and again after identity integration, before its own review.
- The G-01 ADR contains one machine-readable `toolchain_contract` with exact Node, Corepack, pnpm, Docker engine, Testcontainers, CI Node and CI pnpm values. Plan 27 compares actual local tools and CI parity to it before dependency resolution.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Product and phase scope
- `.planning/PROJECT.md` — V1 value, constraints, pilot boundary and approved experience criteria.
- `.planning/REQUIREMENTS.md` — FOUND-01, AUTH-01, AUTH-02, ACCESS-01 and ACCESS-02 acceptance scope.
- `.planning/ROADMAP.md` §Phase 1 — phase goal and success criteria.
- `docs/product/product-overview.md` — organization, clinic/unit, enablement and permission model.
- `docs/product/core-flows.md` — cross-flow product invariants and access boundaries.

### Technical and security direction
- `docs/architecture/technical-foundations.md` — required system boundary, tenancy, identity lifecycle, session, recovery, abuse-protection and technology-selection constraints.
- `docs/product/interface-architecture.md` — unit context, progressive disclosure, responsive access and authorization-aware interface composition.

### Quality direction and existing reference
- `docs/design/design-principles.md` — interaction, accessibility and responsive design constraints.
- `.planning/codebase/STACK.md` — current prototype stack and its non-production limit.
- `.planning/codebase/ARCHITECTURE.md` — current local-state prototype architecture and target boundary.
- `.planning/codebase/CONVENTIONS.md` — reusable rule-extraction and test conventions.
- `.planning/codebase/CONCERNS.md` — risks that must not be carried from prototype into V1.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `movune-dashboard/app/*.mjs` domain helpers and adjacent `*.test.mjs` files — useful behavioral reference and test examples, but not a server-side authorization implementation.
- `movune-dashboard/app/page.tsx` and the CSS layers — interface reference for navigation, unit context and progressive disclosure only.

### Established Patterns
- Product rules that can be tested are isolated from UI rendering and covered with deterministic tests.
- The prototype uses Portuguese (Brazil), visible focus, semantic controls and states expressed with text as well as color.

### Integration Points
- The V1 must be a new web/API foundation in the separate `movune-app` and `movune-api` repositories rather than a persistence layer added to the prototype's local React state.
- The canonical transport schema and generated client are released from `movune-api`; `movune-app` must not manually duplicate API DTOs or point to unpublished local source.
- Authentication, access context and audit data must be present before later client, Agenda, clinical and finance slices connect to the API.

</code_context>

<specifics>
## Specific Ideas

- The first real user is the project owner's mother, operating a small physiotherapy and Pilates clinic. The experience should remain simple for that initial daily use while preserving safe boundaries for later invited users and units.
- AWS is the approved managed foundation for the V1. Managed services reduce maintenance overhead, but do not outsource Movune's domain or authorization decisions.
- The two implementation repositories are intentionally empty at planning time. Phase 1 must first establish their independent local/CI execution paths and the explicit client-package compatibility contract; it must not modify this prototype repository into a production workspace.

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 01-secure-foundation*
*Context gathered: 2026-11-09*
