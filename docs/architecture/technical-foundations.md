# Movune technical foundations

## Purpose and status

This document records the technical direction approved before production implementation begins.

It describes architectural principles, identity and tenancy guardrails, and the intended implementation approach. The V1 managed platform selection is AWS. For V1, the independent Web application uses React + Vite with strict TypeScript, while the independent API uses NestJS with the Fastify adapter and strict TypeScript. The API is a modular monolith, not a premature collection of microservices.

Movune remains in product definition, documentation refinement and prototype reconstruction. Nothing in this document should be interpreted as proof of a production implementation.

The accepted foundation decision and its controlled prerequisites are recorded in [ADR-0001](./adr/0001-foundation-platform.md). Exact dependency versions remain subject to its package-provenance checkpoint; no dependency or infrastructure change is authorized merely by this direction.

## System boundary

Movune will use independent frontend and backend applications. The current `movune` repository remains the documentation and prototype reference. Production implementation is intentionally separated into `movune-app` (Web) and `movune-api` (API).

```text
Web application
        │
        ▼
Movune API
        │
        ├── Database
        ├── Queues and jobs
        ├── Storage
        └── Optional integrations
              ├── WhatsApp
              ├── Payments
              ├── Calendar
              └── Other authorized integrations
```

The web application is responsible for presentation, navigation, interaction, local interface state and user-experience validation.

The API is responsible for domain rules, authorization, persistence, auditability, integrations and final validation of sensitive operations.

The frontend may anticipate a conflict or unavailable resource to improve the experience. It must not be the final authority on whether an appointment, cancellation, payment, attendance event, capacity allocation or other domain operation is allowed.

## Repository and API-contract boundary

`movune-api` owns the canonical versioned OpenAPI source, the compatibility policy and generation of the private `@leonardoblauth/movune-api-client` package. The local OpenAPI 3.1 file is the only transport source: `openapi-typescript` generates committed TypeScript types from it, and `openapi-fetch` supplies the exported typed-client factory. NestJS must implement and be tested against that contract; it must not generate a competing schema. The API publishes reviewed package versions through GitHub Packages.

`movune-app` consumes an explicitly pinned version of that generated package. It must not copy request/response DTOs manually, import unpublished API source, or treat a browser-local type as the API authority. A contract change is released by the API repository before the application updates its dependency; the application CI verifies that its pinned version is resolvable and that its browser flow remains compatible.

The first tracer client and later identity/access client releases are immutable, separately reviewed semver versions. The Web upgrades its exact package pin before it calls an operation introduced by a later API contract version. Local development and CI must use a reviewed, matching Node.js, Corepack, pnpm, Docker engine and Testcontainers baseline before resolving lockfiles; package versions and toolchain values are recorded through provenance review rather than assumed.

The package distribution mechanism does not move domain validation into the client. OpenAPI describes transport; the API remains the final authority for authorization and all sensitive operations.

## Development branch policy

`master` is the production default branch. Every implementation begins from `dev` on a named `feature/*`, `fix/*` or `update/*` branch and is merged back by pull request into `dev`. Only a complete and validated pull request from `dev` may enter `master`. Direct implementation commits, routine pushes and merges to `master` are not part of the development workflow.

## Modular application shape

Movune begins as one deployable API with explicit internal module boundaries. The initial module map is:

```text
identity · access · organizations · units
clients · agenda · physiotherapy · pilates
offers · finance · audit · notifications
```

This is an organizational and testing boundary, not a commitment to microservices or to generic clinical behavior. Modules may communicate through explicit application contracts and database transactions. A transactional outbox records local events together with the domain change; Amazon SQS is introduced only when a concrete asynchronous consumer requires it.

The API repository owns infrastructure-as-code under `movune-api/infra`, using AWS CDK with TypeScript. ECS/Fargate is the intended API deployment target. Infrastructure source may be tested or synthesized locally, but deployment remains a separately approved operation.

## Architectural principles

1. Business rules are enforced by the API.

2. Every relevant operation is evaluated within its effective organization and access context.

3. Multi-tenancy is designed from the first real resource, not added later as a collection of filters.

4. Shared platform capabilities are an architectural boundary. They must not appear as a user-facing module called “Core”.

5. Optional modules and integrations extend the authorized product context. They must not become dependencies for local operation.

6. Sensitive facts preserve history and auditability rather than being silently overwritten.

7. External failure is distinct from the result of a local domain operation.

8. The system evolves through tested vertical slices rather than completing all frontend screens or all backend endpoints in isolation.

## Multi-tenancy and authorization

Every organization-owned resource and operation must have an unambiguous tenant context.

Authorization must account for:

```text
organization
+ accessible clinic / unit
+ enabled module or integration
+ user permissions
+ user responsibilities
```

The backend must enforce this context for reads, writes, jobs, webhooks, audit records, integrations and storage access.

Signed clinical-anamnesis uploads are sensitive health-document assets. A future implementation must authorize every upload, read, replacement and deletion server-side against effective organization, clinic or unit, module and clinical permission; bind stored objects to that same context; preserve audit history; and avoid public or guessable document URLs. The initial accepted format is PDF with a maximum size of 10 MB. Malware handling, storage retention and deletion propagation require explicit implementation decisions before production storage is introduced.

The user interface may adapt its navigation and available actions to effective access. It must not be relied upon as the security boundary.

A user authorized to see an aggregated organization view may only access data from clinics or units included in that authorization. When an operation requires an exact operational location, such as creating an appointment or assigning a room, a specific clinic or unit must be selected before the API accepts the action.

## Identity and account lifecycle

Identity, session management, activation and recovery are separate concepts.

### Acquisition

The authenticated Movune application does not provide a public traditional sign-up flow.

After initial acquisition, an authorized Administradora may issue a pending invitation only within her effective organization and an accessible unit. The initial invitation target roles are **Profissional** and **Recepção**; creating another Administradora remains a restricted operational process. An invitation derives the caller's authority server-side and never accepts organization, capability, permission or responsibility from the browser as authority.

The initial organization and responsible user originate from the commercial acquisition flow outside the authenticated app.

```text
Landing page
→ offer and contracting
→ responsible user details
→ confirmed acquisition state
→ organization and initial user creation
```

The exact persistence timing around pending, failed or abandoned payments remains an implementation decision. It must not create active organizations or access unintentionally.

### First access

The initial user does not receive an automatic password.

After the appropriate acquisition confirmation, the account enters a state equivalent to `pending_activation`.

```text
pending_activation
→ first-access email
→ unique and temporary link
→ token validation
→ first password definition
→ active account
```

The activation token must be unpredictable, temporary, single-use and invalidated after successful use. It must not expose sensitive information by itself. Its approved lifetime is 24 hours.

An invitation-delivery failure must not cause an automatic retry loop. A later explicit reissue generates a new token and invalidates the previous invitation; the server enforces a bounded rate limit and preserves the delivery history. The raw token is never retained merely to retransmit it.

### Authentication

Authentication begins with email and password, followed by a device-specific session.

Users may remain authenticated on multiple devices at the same time. Logging in on one device must not automatically invalidate other valid sessions.

Passwords are never stored reversibly. The current preferred password-hashing direction is Argon2id with appropriate salts and parameters selected according to current security guidance at implementation time.

### Password recovery

The login experience includes a password-recovery flow.

```text
Forgot password
→ email submitted
→ generic response
→ recovery email, when applicable
→ unique temporary link
→ token validation
→ new password
→ appropriate session revocation
```

The response must not reveal whether an email address has an associated account.

Recovery tokens must be unpredictable, temporary, single-use and invalidated after use. Their approved lifetime is one hour. The recovery flow does not require the previous password because its purpose is to support users who no longer know it.

Recovery requests are limited to three requests for the same e-mail address and ten requests from the same source IP in a rolling 15-minute interval. Recovery confirmation is limited to five attempts for the same e-mail and source-IP pair in that interval. The API returns the same generic response for accepted, unknown and rate-limited requests so it does not reveal whether an account exists. The browser never supplies a recovery redirect URL; any later delivery redirect is selected only from server configuration.

A password change made from an already authenticated session is a separate sensitive action. It may require the current password or an equivalent future reauthentication method.

After recovery-based password reset, existing sessions should be revoked by default. The user should receive a security notification that the password was changed or reset. Passwords are never sent by email.

## Sessions and tokens

Each authenticated device or browser session must be individually identifiable and revocable.

The intended model uses:

```text
Short-lived access token
→ normal API requests

Longer-lived refresh token
→ specific session
→ refresh token rotation
→ revocable
```

The current preferred web direction is:

```text
Access token
→ application memory

Refresh token
→ Secure, HttpOnly cookie
→ appropriate SameSite configuration
```

Refresh tokens must not be stored in plain text in the database or in browser local storage.

The approved session policy for the secure foundation is an access token lasting 15 minutes and a refresh session lasting at most 30 days. Refresh tokens rotate and remain revocable. The access token remains only in application memory. The refresh token is transported only by a host-only `Secure`, `HttpOnly`, `SameSite=Lax` cookie restricted to `/identity/refresh`.

Access tokens are Cognito access JWTs. The API verifies their signature, issuer, intended client and `token_use=access` server-side before deriving an identity subject; browser-provided organization, role or unit values are never accepted as authorization context.

The secure foundation resolves the verified subject to active Movune memberships in the API database. Until explicit multi-organization selection is designed, a subject with no active membership or memberships in more than one organization fails closed; the API does not select a tenant from browser input.

Refresh rotation has no grace period: the old refresh credential is revoked immediately, and reuse receives a generic failure that requires a new login. The initial foundation does not impose a maximum number of simultaneous devices or sessions; users retain explicit session inspection and revocation controls.

The Web application and API use HTTPS Movune subdomains. CORS accepts credentials only from the exact configured Web origin. Cookie-authenticated operations validate the `Origin` header and use a dedicated anti-CSRF token for refresh and logout. The anti-CSRF value is transported separately in a readable `Secure`, `SameSite=Lax` cookie scoped to `.movune.com`; it is not an authentication credential. The refresh cookie remains host-only and `HttpOnly`. Exact production host names and the configured origin remain deployment configuration, not browser-supplied input.

The first personal-session implementation exposes only the minimum operational metadata: current-session status plus creation, last-use and expiry timestamps. It deliberately does not collect or display IP address, geolocation, browser fingerprint or device name. Session inspection and individual self-revocation are authorized server-side from the verified identity and effective access; a future “revoke all other sessions” action remains out of scope until its confirmation and audit behavior are defined.

A session may include information equivalent to:

```text
id
user_id
refresh_token_hash
created_at
last_used_at
expires_at
revoked_at
ip_address
user_agent
device/browser
operating_system
approximate_location
```

The final data model may normalize or adjust these fields.

## Security surfaces and audit history

The future authenticated application should provide a personal security area:

```text
My account
→ Security
→ Devices and sessions
```

The first personal-session implementation allows a user to identify the current session, inspect relevant active sessions and revoke one specific session at a time. A global “revoke all other sessions” action remains outside this first scope until its confirmation and audit behavior are explicitly defined.

Approximate location may be derived from IP information when appropriate. It must be clearly described as approximate and potentially inaccurate because of VPNs, mobile networks or internet providers.

Active sessions and security history are distinct concepts. Security history may record events such as:

- successful login;
- unsuccessful login attempt;
- new device connected;
- password changed;
- password reset;
- session revoked.

Retention, IP handling, location display and privacy notices must be defined with the applicable security and privacy requirements before production.

## Abuse protection

Sensitive public and authenticated endpoints require appropriate protection against abuse, including rate limiting where applicable.

This includes at least:

- login;
- password recovery;
- activation validation;
- activation resend;
- token validation;
- sensitive account-security operations.

Concrete limits and monitoring behavior remain implementation decisions.

## Future authentication methods

Email is the initial recovery channel.

The architecture should allow future verified recovery or authentication methods, including:

- SMS;
- WhatsApp;
- time-based one-time passwords;
- passkeys;
- other appropriate multi-factor authentication methods.

SMS and WhatsApp recovery must use a phone number previously associated with and verified by the account. A user must not be able to introduce an unverified new number during account recovery.

WhatsApp used for account security is conceptually separate from the optional commercial WhatsApp add-on.

MFA and passkeys are not mandatory commitments for the first implementation. Their future addition must not require replacing the identity model.

## Optional integrations

Integrations are optional capabilities that connect to the Movune API through authorized, tenant-scoped configurations.

They must not block a completed local operation merely because an external request is processing or fails.

The WhatsApp add-on is a transversal optional integration. It can extend authorized workflows in Agenda, customer or patient context, finance and specialty modules, but none of those workflows may depend on it.

For WhatsApp, the principal future use case is individual organization-to-customer communication. The production direction is to use official WhatsApp Business Platform infrastructure or an official compatible provider, not browser automation or WhatsApp Web automation.

Each connected account or number must resolve to its organization before any webhook, message, job, automation or data access is processed.

```text
WhatsApp business account / phone number
→ organization or tenant context
→ authorized domain processing
```

A customer phone number alone is never a global identifier. Context must include the owning organization.

Group capabilities are not a guaranteed product commitment and must be evaluated separately against the applicable official platform requirements.

## Implementation approach

Production implementation begins with a short backend foundation:

```text
Authentication
+ tenant context
+ users
+ permissions
```

After that foundation, frontend and backend evolve together through vertical slices of real operational behavior.

Example:

```text
Create appointment
→ API and domain tests
→ frontend workflow

Edit appointment
→ API and domain tests
→ frontend workflow

Cancel appointment
→ API and domain tests
→ frontend workflow

Recurrence and conflicts
→ API and domain tests
→ frontend workflow
```

This avoids both extremes:

- building a complete mocked frontend before the domain and API contracts exist;
- building the full backend without confronting it with real workflow and interface needs.

## Technology-selection criteria

The final stack must be chosen for Movune’s product and architectural needs, not primarily because of prior familiarity.

Evaluation should consider:

- long-term maintainability;
- development productivity;
- ecosystem maturity;
- security;
- performance;
- accessibility;
- support for complex forms, tables and schedules;
- calendar and agenda capabilities;
- microinteractions and motion;
- API integration;
- testing;
- availability of sustainable UI primitives and components;
- capacity to evolve with modules, integrations and future clients.

The frontend comparison may include React, Vue and another justified alternative. With an independent API, the relevant comparison is closer to:

```text
React + Vite
vs
Vue + Vite
vs
other justified alternatives
```

The current styling direction under consideration is:

```text
Tailwind CSS
+ CSS custom properties
+ Movune design tokens
```

### Framework decision

For V1, React + Vite with strict TypeScript is selected for the independent Web application. NestJS with its Fastify adapter and strict TypeScript is selected for the independent API. Vite gives a narrow browser build boundary; React supports the planned responsive and accessible interface work; NestJS establishes clear modules, dependency injection and test seams; and Fastify remains the HTTP adapter for efficient API delivery. The API remains a modular monolith whose authorization, persistence orchestration, auditability and server-only AWS access are authoritative.

The Web uses Tailwind CSS, Radix UI primitives and Movune-owned design tokens. Radix provides accessible behavior primitives without dictating the visual identity; Tailwind and the tokens remain the single styling system. The API uses Drizzle ORM with reviewed, versioned SQL migrations so that PostgreSQL constraints, transactions and schema evolution stay explicit. The canonical OpenAPI specification is contract-first; NestJS implements and is tested against it, rather than producing a competing transport source.

The implementation should use one dominant styling strategy and avoid unnecessary combinations of unrelated styling systems.

Visual values such as colors, typography, spacing, radius, elevation, motion, surfaces and semantic states must be centralized through design tokens rather than scattered as arbitrary values.

External components or visual effects may be adapted to the Movune design system. They must not define the entire product interface or create an inconsistent collection of unrelated styles.

## V1 managed platform selection

Movune V1 will use AWS-managed infrastructure while preserving a Movune-owned API as the authority for business rules, authorization, persistence orchestration and auditability.

```text
Amazon RDS for PostgreSQL
→ relational operational data
→ South America (São Paulo), sa-east-1

Amazon Cognito
→ managed identity primitives
→ no public self-registration

Amazon S3
→ private future document storage

Amazon SES
→ transactional activation, recovery and security email

Amazon ECS on Fargate
→ target runtime for the API modular monolith

AWS CDK with TypeScript
→ versioned infrastructure source under `movune-api/infra`

OpenTelemetry and CloudWatch
→ technical observability without treating logs as the audit trail
```

This selection does not itself authorize provisioning, storing real personal data, or making a privacy/compliance claim. Before a real environment is created, the implementation must document the account boundary, exact AWS services and region configuration, encryption, backups/restore testing, retention/deletion ownership, e-mail sender configuration, access policy and applicable privacy or contractual review.

## Decisions still open

The following are intentionally not decided yet:

- router and server-state strategy;
- payment provider;
- MFA and passkeys timing;
- SMS or WhatsApp recovery timing.

These decisions must be evaluated against the principles in this document before implementation begins.
