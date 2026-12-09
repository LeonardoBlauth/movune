# AGENTS.md

## Scope

These instructions apply to the entire repository.

## Project status

Movune is in product definition and prototyping.

The current repository is not a production implementation and must not be described as one.

The current prototype exists to validate essential product behavior, interface architecture and interaction decisions for the planned V1.

Prototype completeness is not equivalent to product completeness.

## Product direction

Movune is a modular B2B SaaS clinic management platform.

Its initial operational validation focuses on physiotherapy and Pilates.

The current product direction separates:

- Shared Core capabilities;
- specialty modules;
- optional integrations and cross-cutting capabilities;
- subscription and access management.

Shared Core is an architectural boundary, not a user-facing navigation module.

Do not infer support for future specialties merely because the architecture is intended to remain extensible.

## Sources of truth

Before making product, flow, interface or technical decisions, read the relevant documents under `docs/`.

### Product direction and scope

Use:

- `docs/product/product-overview.md`

for:

- what Movune is;
- conceptual product structure;
- planned V1 scope;
- product boundaries;
- validated high-level operational direction;
- explicit post-V1 boundaries.

### High-level product behavior

Use:

- `docs/product/core-flows.md`

for:

- approved high-level flows;
- domain rules;
- cross-flow behavior;
- product invariants;
- specialty ownership of operational consequences.

### Detailed operational behavior

Use:

- `docs/product/operational-flows.md`

for:

- detailed end-to-end workflows;
- workflow entry points;
- state transitions;
- operational consequences;
- interactions between product areas;
- explicitly unresolved workflow decisions.

An unresolved question in `operational-flows.md` is not permission to invent a behavior.

If implementation or prototype work depends on an unresolved decision, stop and request product clarification unless the requested work explicitly defines the missing behavior.

### Interface architecture

Use:

- `docs/product/interface-architecture.md`

for:

- navigation;
- shared surfaces;
- specialty surfaces;
- contextual workspace composition;
- progressive disclosure;
- interaction hierarchy;
- responsive interface architecture.

### UX and design principles

Use:

- `docs/design/design-principles.md`
- `docs/design/visual-direction.pdf`

for:

- UX principles;
- interaction quality;
- accessibility;
- visual hierarchy;
- responsive behavior;
- visual direction.

### Technical direction

Use:

- `docs/architecture/technical-foundations.md`

for:

- technical principles;
- security boundaries;
- API authority;
- tenant isolation;
- authorization;
- persistence and auditability;
- integration failure behavior;
- architectural constraints.

### Prototype history

Use:

- `docs/prototype/prototype-evolution.md`

for:

- prototype history;
- previously tested interaction patterns;
- reconstruction context;
- lessons learned from earlier iterations.

Prototype history is evidence and context, not permission to restore superseded behavior.

### Brand

Use:

- `docs/brand/brand-foundations.md`

for:

- brand identity;
- naming;
- tone;
- visual brand direction.

## Competitive backlog

`docs/product/competitive-backlog.md` is intentionally non-normative.

It records:

- external product references;
- competitive observations;
- possible future capabilities;
- structural questions;
- exploratory opportunities.

It is **not** a source of approved product requirements.

An item in `competitive-backlog.md` must not be implemented, prototyped, added to V1 or treated as roadmap scope unless an explicit product decision promotes it into the applicable normative source of truth.

Never use the following reasoning:

```text
competitor has feature
→ feature seems useful
→ implement in Movune
The required path is:
external reference
→ competitive backlog
→ product discussion
→ explicit validation
→ normative documentation
→ prototype or implementation when applicable
If a competitive-backlog item conflicts with a normative product document, the normative product document wins.
If a competitive-backlog item appears structurally important but has not been approved, preserve it as an open product question rather than silently designing around it.
Documentation hierarchy
Use the documents according to their responsibilities.
product-overview.md
→ product direction, scope and conceptual boundaries

core-flows.md
→ approved high-level domain behavior and invariants

operational-flows.md
→ detailed end-to-end operational behavior

interface-architecture.md
→ interface composition and navigation

design-principles.md + visual-direction.pdf
→ UX, accessibility and visual direction

technical-foundations.md
→ technical and security direction

competitive-backlog.md
→ exploratory references only
Do not duplicate detailed operational rules into interface or overview documents unless the rule materially affects that document's responsibility.
Do not use interface convenience to resolve an open domain decision.
Do not use technical convenience to redefine product behavior.
Conflict resolution
When documentation appears inconsistent:
1. identify the exact conflict;
2. determine whether the documents are speaking at different abstraction levels;
3. prefer the more specific normative source for the decision being made;
4. do not silently reconcile genuinely contradictory rules;
5. request clarification when the contradiction changes product behavior.
A later prototype implementation does not automatically override documented product behavior.
A competitive reference never overrides normative documentation.
Prototype scope discipline
The current prototype must remain intentionally constrained.
Its purpose is to validate the smallest coherent set of surfaces, states and interactions necessary to understand and test the planned V1.
Do not expand the prototype merely to:
- make it appear more complete;
- demonstrate every documented capability;
- match competitors;
- simulate infrastructure;
- implement persisted global state with little validation value;
- anticipate future specialties;
- polish low-priority areas;
- create speculative settings;
- create speculative integrations.
When a requested prototype change includes work outside the essential prototype scope:
1. identify the non-essential portion;
2. stop before implementing that portion;
3. explain why it is outside the current prototype objective;
4. ask whether the user explicitly wants to override the scope constraint.
Do not silently ignore the user's request, but do not silently expand scope either.
Documented behavior versus prototype behavior
A documented product behavior does not automatically need to exist in the current prototype.
Examples may include:
- persisted user preferences;
- authoritative server-side validation;
- production authentication;
- concurrent conflict handling;
- real external integrations;
- audit infrastructure.
The prototype should simulate or demonstrate these only when their visible behavior is necessary to validate the user experience or product decision.
Conversely, prototype simulation must not be mistaken for a production implementation.
Product invariants
Preserve the following unless an explicit product decision changes them:
- organization isolation;
- explicit clinic or unit context;
- separation of module enablement from user permission;
- separation of operational configuration from personal preference;
- one shared administrative patient identity within the authorized organization context;
- specialty ownership of specialty-specific behavior;
- separation of appointment, attendance, clinical progress, session or credit consequence, replacement entitlement and payment;
- preservation of history for sensitive changes and exceptions;
- recoverable failure states where possible;
- optional integrations must not block successful local operation;
- no unsupported specialty behavior may be inferred from architectural extensibility.
Agenda invariants
Agenda is shared infrastructure.
Preserve:
- professional, room and resource availability;
- real limited-resource conflict detection;
- explicit and contextual creation paths;
- individual physiotherapy occurrences;
- collective Pilates occurrences with participant-level state;
- finite recurrence;
- history after cancellation;
- separation between releasing Agenda availability and determining session consequence.
Week is the documented first-access default.
A user's later Day/Week preference may be remembered as a personal preference, but the current prototype is not required to persist that state unless specifically requested for validation.
Physiotherapy safeguards
Physiotherapy plan frequency must not be implemented as a naive count of appointment records.
Relevant scheduling decisions may depend on:
- pending appointments;
- completed or consumed sessions;
- cancellations;
- replacement entitlement;
- traceable exceptions.
If the applicable plan frequency is already allocated or consumed, Movune must signal that condition.
The behavior that follows that signal remains unresolved until explicitly defined.
Do not invent:
- automatic plan expansion;
- automatic standalone conversion;
- automatic additional billing;
- silent plan-limit override.
Pilates safeguards
Pilates uses one collective occurrence with individual participant reservations.
Do not represent one class as unrelated overlapping appointments for each participant.
For the pilot:
- maximum simultaneous capacity is four;
- duplicate participant reservations are not allowed;
- participant state remains individual;
- existing applicable classes with capacity should be favored over unnecessary duplicates;
- no participant segmentation by gender, age, level or clinical profile is currently defined;
- full classes may use a waiting list;
- a newly available vacancy signals waiting interest for human review;
- V1 does not automatically promote a waiting patient.
Do not add unsupported compatibility rules.
Clinical architecture safeguard
A generic extensible clinical-record architecture has not yet been approved.
Do not assume or implement:
- a universal clinical form engine;
- a generic form builder;
- identical clinical records across specialties;
- a fully generic medical-record system.
Define Physiotherapy clinical workflows from validated Physiotherapy requirements first.
If repeated validated needs later justify a shared abstraction, that abstraction must be an explicit product and architecture decision.
Security and authorization
Never rely on UI visibility as authorization.
Production-sensitive operations must ultimately be enforced by the server according to effective organization, clinic or unit, module and permission scope.
Do not weaken:
- tenant isolation;
- object-level authorization;
- server-side permission enforcement;
- auditability;
- sensitive-data boundaries;
- secret management.
The prototype may simulate authorization states visually, but must not be described as proving production security.
External integrations
WhatsApp, Google Calendar and other optional integrations are not active V1 capabilities unless explicitly promoted into scope.
Do not represent them as already implemented.
When future integrations are implemented:
- local success remains separate from external processing;
- external failure must be visible and recoverable when safe;
- retries must be idempotent where applicable;
- sensitive information must respect effective authorization.
Accessibility
Accessibility is part of product quality, not optional polish.
Preserve:
- semantic structure;
- keyboard navigation;
- visible focus;
- adequate contrast;
- meaningful labels;
- accessible error feedback;
- touch-target usability;
- text enlargement without loss of function;
- state communication that does not depend on color alone.
Responsive behavior
Movune is a responsive web product.
Do not implement mobile as a mechanically compressed desktop layout.
Preserve the same product concepts while adapting:
- density;
- navigation;
- progressive disclosure;
- action placement;
- temporal views;
- detail surfaces.
A native mobile application is not required for the current V1.
Implementation restraint
Prefer reusing existing architecture and components when they still match the approved direction.
Replace or remove existing prototype behavior when it conflicts with current documentation.
Do not preserve obsolete behavior merely because code already exists.
Do not rebuild working patterns unnecessarily when they remain compatible with the current product direction.
When a new decision is made
Propagate it only to documents whose responsibilities are affected.
For example:
new detailed workflow decision
→ operational-flows.md

new high-level domain rule
→ core-flows.md
+ operational-flows.md when detailed behavior is affected

new navigation or surface decision
→ interface-architecture.md

new product-scope decision
→ product-overview.md

new technical principle
→ technical-foundations.md

interesting competitor behavior
→ competitive-backlog.md
Do not update every document mechanically.
Avoid documentation drift by keeping each fact at the appropriate level of abstraction.
Final rule
When behavior is not defined, do not guess.
When an external product does something interesting, do not copy it automatically.
When a prototype feature is not necessary to validate the current V1, do not add it automatically.
When a product decision is explicit, preserve it consistently across the relevant documentation, prototype and future implementation.