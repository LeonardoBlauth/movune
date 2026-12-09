# Movune product overview

## Origin and product direction

Movune started from a real operational need observed in a small physiotherapy and Pilates clinic that struggled to adapt its workflow to the management software it had tried. The initial context was intentionally simple: one clinic operated by one professional across physiotherapy and Pilates activities.

Movune is a modular B2B SaaS clinic management platform, initially designed and validated for physiotherapy and Pilates operations. This validation establishes the initial domain and operational context; it does not mean that every planned workflow, the broader market opportunity or a production implementation has been validated.

The project began under the working name FisioFlow and later became Movune as its product rules and experience evolved. Its current architectural direction avoids permanently coupling the product to the original clinic structure, while preserving physiotherapy and Pilates as the initial market and operational scope. Movune is not presented as a ready-made platform for every healthcare specialty.

## Product documentation boundaries

The product documentation separates different levels of decision:

- `product-overview.md` defines the current product direction, conceptual structure, planned V1 and product boundaries;
- `core-flows.md` defines approved high-level flows, domain rules and cross-flow invariants;
- `operational-flows.md` defines detailed end-to-end operational behavior;
- `interface-architecture.md` defines navigation, product surfaces and contextual interface composition;
- `competitive-backlog.md` records exploratory external references and opportunities that are not approved product behavior.

An idea appearing in the competitive backlog does not become part of Movune's scope, prototype, roadmap or implementation until it is explicitly validated and propagated to the applicable source of truth.

## Conceptual product architecture

The current product direction separates four conceptual areas:

```text
Movune
├── Shared Core
├── Specialty modules
├── Optional integrations / cross-cutting capabilities
└── Subscription and access management
The Shared Core contains capabilities that are genuinely common across the product, such as patients, clinic and unit context, professionals and team members, rooms and resources, permissions, notifications and shared operational surfaces. A person keeps one shared patient identity across the enabled specialty journeys instead of receiving duplicate records for each module. The Core is an architectural boundary, not a module exposed in product navigation.
Specialty modules own domain-specific behavior. Physiotherapy and Pilates are the initial modules. Any future specialty is only an architectural possibility and requires dedicated domain discovery before it can be included in the product. Extensibility is not a roadmap commitment.
Optional integrations and cross-cutting capabilities may extend more than one module without necessarily belonging to the Shared Core. WhatsApp and Google Calendar integrations, for example, may be separately contracted and configured. Automations, advanced reporting and other integrations may also be evaluated as cross-cutting capabilities, but their final classification can evolve as the product is validated.
Subscription and access management governs which modules and optional capabilities are available to an organization or clinic and who may administer them. This conceptual structure does not define a technical implementation, billing interface or commercial policy.
Organization and access model
The product uses the following conceptual model:
Organization
├── one or more clinics / units
├── enabled modules and integrations
├── subscription configuration
└── invited users with scoped access
The same product must support a professional working alone in one clinic, a clinic with several employees, and an organization with multiple clinics or units whose users have different scopes. It must not assume either a permanently single-user structure or an unnecessarily complex multi-unit operation.
Users join through an organization invitation rather than through generic registration disconnected from a clinic. An owner or authorized administrator can define the clinics, modules and permissions available to an invited user, within the subscription and the administrator's own access scope.
Four concerns remain separate:
- Enablement: whether a module or integration is available to the organization or clinic;
- Operational configuration: how that capability works in a specific clinic or unit;
- Permission: whether a user may view information or perform an action;
- Personal preference: how an authorized user's own experience is presented.
Enabling a module does not automatically grant access to every user. Operational rules may vary by clinic or unit and by module; two clinics using physiotherapy or Pilates do not necessarily operate in the same way. Personal preferences such as light, dark or system theme, text size and applicable view preferences remain separate from clinic policies.
Shared scheduling and specialty rules
The Shared Core provides common scheduling infrastructure, including calendar context, availability, professionals, rooms and resources.
Agenda is a shared operational surface, but each specialty module defines the lifecycle and rules of its own occurrences, including participant structure, capacity, recurrence, attendance, cancellation, replacement sessions, session or credit consumption and related consequences.
There is no single Core rule for attendance, cancellation or credit consumption. Shared concepts should remain neutral, while validated specialty behavior remains within the responsible module. Professionals must not be assumed to belong to only one specialty.
Recurring schedules are finite and bounded by the applicable treatment or participation plan. A series may use multiple weekdays with a different time for each day and must be previewed before creation rather than generating an open-ended sequence.
Scheduling availability, attendance, clinical progress, session or credit consequences, replacement entitlement and payment remain distinguishable facts. The existence or completion of one must not silently imply the others unless an explicitly approved domain rule establishes that consequence.
Initial operational V1
The V1 is intended to replace manual controls in the pilot operation without attempting to implement the entire product vision.
It is a planned operational product, not a superficial demonstration, and must support the real cycle of a physiotherapy and Pilates clinic:
- patient registration and consultation;
- relevant initial clinical information;
- scheduling and daily operational visibility;
- individual physiotherapy appointments;
- recurring group and occasional Pilates classes;
- assessments and clinical progress records;
- plans, packages, sessions and standalone appointments;
- attendance, absence, cancellation, rescheduling and replacement sessions;
- basic finance and visibility into payments and pending amounts.
These capabilities define the planned V1 and must not be represented as already implemented.
Detailed workflow behavior is maintained in operational-flows.md as discovery progresses. An operational question remaining open there must not be interpreted as implicitly resolved by this overview.
Validated operational rules
- Physiotherapy uses individual appointments, either under a session package or plan or as standalone appointments.
- A physiotherapy plan may establish an applicable treatment frequency, while scheduling eligibility must consider relevant occurrence and session consequences rather than simply counting appointment records.
- Pilates uses fixed recurring classes, may support standalone classes and allows up to four simultaneous participants in the pilot operation.
- A collective occurrence preserves reservation, confirmation, attendance, absence, contract or plan status and consequences separately for each participant.
- A full Pilates class may have interested patients on a waiting list; when capacity becomes available, the initial V1 signals that interest for human review rather than automatically promoting a participant.
- Client absence communicated at least three hours in advance allows a replacement session within the same month.
- Late client absence or no-show consumes the session by default; a professional may manually and traceably grant a replacement session as an exception.
- When the clinic or responsible professional causes a Physiotherapy cancellation, the replacement follows the appointment's origin. For offer-backed care it has no deadline while the related offer or an effective renewal in the same chain is active. It expires one calendar month after an unrenewed offer expires. For standalone care it retains the standalone origin and expires exactly one calendar month after the effective cancellation. Both deadlines follow the unit time zone.
- A clinical progress record describes the activity performed and the patient's response in relation to their condition.
- The appointment, attendance, clinical progress record, session or credit consumption, replacement entitlement and payment remain distinct events.
Detailed rules around plan frequency, replacement effects, recurrence and specialty-specific scheduling belong to the flow documentation rather than being duplicated completely here.
Product principles
Movune should:
1. Let users complete an objective with the fewest reasonable actions and keep the next action close to its context.
2. Start with sensible defaults instead of requiring excessive configuration, while revealing broad configuration progressively and in context.
3. Adapt shared surfaces to the user's clinic or unit context, responsibilities, modules and permissions.
4. Keep personal preferences separate from clinic policies.
5. Preserve accessibility through clear semantics, keyboard access, visible focus, adequate contrast and text enlargement without loss of function.
6. Preserve organization and scope isolation, effective permissions, auditability and recoverable failure states.
7. Keep clinical, operational, session-consumption, replacement and financial events distinct rather than silently deriving one from another.
8. Avoid turning competitive references, speculative extensibility or future possibilities into current product requirements without explicit validation.
Subscription, modules and integrations
An organization may initially contract modules and integrations through the acquisition journey. Authorized users may later administer the plan and subscription within Movune.
Modules and integrations may be added, changed or removed under future commercial policies, but removal must not silently erase operational history.
Integrations are optional and must not block local operation. A successful local action remains distinct from external processing; external failures must be explicit and recoverable when recovery is safe.
Detailed commercial flows, billing screens, pricing, retention rules and payment providers remain undefined.
Capabilities that create variable third-party costs require dedicated product and commercial decisions before unlimited or bundled usage is promised.
Beyond V1
WhatsApp, Google Calendar, automations, receipts, advanced reports, CRM, a native mobile application and additional specialties are not mandatory V1 scope.
AI-assisted clinical documentation, Home Care support, advanced finance, public integration APIs and other capabilities recorded in exploratory research are also not V1 commitments merely because they have been identified as possible opportunities.
They may be evaluated after the initial operation is validated, but are not approved implementation commitments.
The web application is intended to be responsive. A future Android or iOS application is a post-validation direction that may complement, rather than replace, the responsive web product.
Current stage
Movune remains in product definition and prototyping.
The current prototype represents earlier decisions and will serve as a reference, but it is expected to be rebuilt after the public documentation is updated.
The prototype exists to validate essential product and interaction decisions. Documented global, persistent or infrastructure-backed behavior does not automatically need to be simulated when doing so provides little additional validation value.
The technical architecture and production implementation have not yet been defined.
The planned V1 must be validated in the pilot operation before the product scope expands.
Nothing in this document should be interpreted as proof of:
- production readiness;
- completed implementation;
- completed legal compliance;
- active external integrations;
- validated future specialties;
- approved competitive-backlog capabilities.
