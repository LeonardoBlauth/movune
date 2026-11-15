# Movune

Movune is a modular B2B SaaS clinic management platform, initially designed and validated for physiotherapy and Pilates operations.

The project is currently in **product definition and prototyping**. The repository contains the current product documentation and the prototype used to validate essential workflows, interface architecture and interaction decisions.

The current prototype must not be interpreted as a production implementation or as proof that every documented capability has already been built.

---

## Product direction

Movune separates four conceptual areas:

```text
Movune
├── Shared Core
├── Specialty modules
├── Optional integrations / cross-cutting capabilities
└── Subscription and access management
The Shared Core contains capabilities that are genuinely common across the product, while specialty modules own domain-specific behavior.
Physiotherapy and Pilates are the initial operational modules.
Architectural extensibility does not imply validated support or roadmap commitment for additional specialties.
Current stage
The current objective is to define and validate the smallest coherent V1 capable of supporting the real operational cycle of the initial physiotherapy and Pilates pilot.
The prototype exists to validate essential:
- product flows;
- operational behavior;
- interface architecture;
- interaction patterns;
- responsive behavior;
- accessibility direction.
It is intentionally not a checklist of every possible Movune capability.
Documented behavior does not automatically need to be simulated in the prototype when doing so provides little additional validation value.
Documentation
The repository documentation is organized by responsibility.
Product
[`docs/product/product-overview.md`](docs/product/product-overview.md)
Defines:
- what Movune is;
- conceptual product structure;
- organization and access model;
- planned V1 scope;
- validated high-level operational direction;
- product boundaries;
- post-V1 direction.
Start here for the overall product definition.
[`docs/product/core-flows.md`](docs/product/core-flows.md)
Defines:
- approved high-level product flows;
- domain rules;
- cross-flow behavior;
- specialty ownership;
- product invariants.
Use this document for the rules that govern how major product concepts relate.
[`docs/product/operational-flows.md`](docs/product/operational-flows.md)
Defines:
- detailed end-to-end workflows;
- workflow entry points;
- state transitions;
- operational consequences;
- relationships between product areas;
- explicitly unresolved workflow decisions.
This document is progressively completed as operational discovery advances.
An open question in this document is intentionally unresolved and must not be silently filled through implementation assumptions.
[`docs/product/interface-architecture.md`](docs/product/interface-architecture.md)
Defines:
- navigation;
- shared operational surfaces;
- specialty surfaces;
- contextual workspace composition;
- interaction hierarchy;
- progressive disclosure;
- responsive interface architecture.
Use this document to understand how approved product behavior is exposed through the interface.
[`docs/product/competitive-backlog.md`](docs/product/competitive-backlog.md)
Records:
- external product references;
- competitive observations;
- possible future capabilities;
- structural questions;
- exploratory opportunities.
This document is non-normative.
Its contents are not approved requirements, V1 scope, roadmap commitments or prototype requirements.
A competitive idea becomes part of Movune only after explicit product validation and propagation to the appropriate normative documentation.
Design
[`docs/design/design-principles.md`](docs/design/design-principles.md)
Defines:
- UX principles;
- interaction behavior;
- progressive disclosure;
- accessibility;
- responsive design principles;
- external-reference usage.
[`docs/design/visual-direction.pdf`](docs/design/visual-direction.pdf)
Defines the canonical visual direction for the prototype, including:
- visual hierarchy;
- shape language;
- typography;
- spacing;
- responsive composition;
- reference patterns.
Architecture
[`docs/architecture/technical-foundations.md`](docs/architecture/technical-foundations.md)
Defines the current technical direction and production principles, including:
- API authority;
- tenant isolation;
- authorization;
- security boundaries;
- auditability;
- integration behavior;
- concurrency;
- sensitive-data handling.
It is a technical blueprint, not proof of completed production implementation.
Prototype
[`docs/prototype/prototype-evolution.md`](docs/prototype/prototype-evolution.md)
Records:
- prototype history;
- previous interaction patterns;
- reconstruction decisions;
- lessons learned;
- current reconstruction direction.
Prototype history is context and evidence, not an independent source of current product requirements.
Brand
[`docs/brand/brand-foundations.md`](docs/brand/brand-foundations.md)
Defines:
- Movune brand identity;
- naming;
- positioning;
- visual brand foundations.
Documentation hierarchy
Use each document according to its responsibility:
product-overview.md
→ what Movune is and what belongs to its scope

core-flows.md
→ approved high-level domain behavior

operational-flows.md
→ detailed end-to-end operational behavior

interface-architecture.md
→ where and how the product exposes that behavior

design-principles.md
+ visual-direction.pdf
→ how the experience should behave and feel

technical-foundations.md
→ how production architecture must preserve product and security rules

competitive-backlog.md
→ ideas and references that are not approved behavior
Do not use a lower-authority exploratory source to silently redefine approved product behavior.
In particular:
competitive reference
≠ product requirement

documented product behavior
≠ mandatory prototype simulation

prototype behavior
≠ production implementation
From external reference to product behavior
External ideas should follow this path:
External product / reference
        ↓
Competitive backlog
        ↓
Product discussion
        ↓
Explicit validation
        ↓
Normative documentation
        ↓
Prototype, when validation requires it
        ↓
Production implementation, when in scope
Finding a useful feature in another product is not enough to add it to Movune.
Prototype scope discipline
The prototype should remain focused on the smallest coherent set of surfaces, states and interactions necessary to validate the planned operational V1.
It should not expand merely to:
- match competitors;
- appear feature-complete;
- demonstrate every documented behavior;
- simulate infrastructure unnecessarily;
- anticipate future specialties;
- implement speculative integrations;
- polish areas that are not currently needed for validation.
When a behavior matters to the product but does not need prototype validation, documentation may be sufficient at the current stage.
Current V1 direction
The initial operational V1 focuses on the real cycle of a physiotherapy and Pilates clinic.
The planned scope includes:
- patient registration and consultation;
- scheduling;
- daily operational visibility;
- physiotherapy appointments;
- Pilates classes;
- relevant clinical information;
- assessments and clinical progress;
- plans, packages and sessions;
- attendance and absence;
- cancellation;
- rescheduling;
- replacement sessions;
- basic finance;
- payment and pending-amount visibility.
Detailed operational behavior is defined progressively in docs/product/operational-flows.md.
The existence of an item in this list does not imply that every rule within that area has already been finalized.
Explicitly non-mandatory V1 capabilities
The following are not mandatory V1 commitments unless later promoted through explicit product decisions:
- WhatsApp integration;
- Google Calendar integration;
- advanced automation;
- advanced reporting;
- CRM;
- native mobile applications;
- future specialties;
- AI-assisted clinical documentation;
- Home Care support;
- advanced financial management;
- public integration APIs.
Exploratory capabilities may be recorded in competitive-backlog.md without changing V1 scope.
Working in this repository
Before changing product behavior, prototype flows, interface architecture or technical direction, read the relevant source-of-truth documents.
Repository-wide agent instructions are defined in:
[`AGENTS.md`](AGENTS.md)
Those instructions define:
- documentation responsibilities;
- prototype scope discipline;
- product invariants;
- handling of unresolved decisions;
- competitive-backlog restrictions;
- implementation safeguards.
When a behavior is undefined, do not guess.
When a competitive reference is interesting, do not automatically implement it.
When a documented behavior does not need prototype validation, do not automatically add it to the prototype.