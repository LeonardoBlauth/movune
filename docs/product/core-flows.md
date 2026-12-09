# Movune product flows

This document presents Movune's public map of priority product flows and approved high-level product behavior.

Detailed end-to-end operational behavior belongs to [operational flows](./operational-flows.md). This document should remain focused on domain rules, cross-flow behavior and product invariants rather than duplicating every interaction step.

The initial V1 is a real operational pilot for physiotherapy and Pilates. Capabilities outside that cycle are identified as optional, post-V1 or subject to further validation. Shared Core is an architectural boundary behind common capabilities, not a module shown to users.

## Organization activation and access

The organization is the acquisition and subscription unit and contains one or more clinics or units. During acquisition or activation, the initial administrator is associated with that organization; there is no generic user registration disconnected from an organization or clinic context.

New users join through invitations. Within the subscription and their own access scope, an authorized administrator defines:

- the clinics or units the invited user may access;
- the enabled specialty modules and optional integrations relevant to that access;
- the permissions that control what the user may see and do.

Module or integration enablement does not grant user permission automatically. Enablement, operational configuration and user authorization remain separate.

Operational settings are contextual to clinic or unit + module, while personal preferences such as theme, text size and applicable view preferences belong to the user and do not change clinic policy.

## Shared patient identity and registration

A person has one administrative identity within the authorized organization context and may participate in different enabled specialty journeys without duplicate patient records.

Registration is progressive: search first, collect only the information needed for the current task and complete the record as the care relationship requires. Gender is an optional registration field and must not automatically determine any clinical or anatomical representation.

Potential duplicates must be reviewed before a record is created. The patient record must not be repurposed as a CRM lead; CRM remains outside the V1.

A client may have zero or one active offer for each specialty modality — either a plan or a session package — and may have active offers in more than one modality. Offer association does not create another administrative identity and, on its own, must not be treated as a sale, payment, charge, contract, appointment, attendance, session consumption or clinical consequence.

### Contextual registration from Agenda

When patient search from Agenda finds no appropriate record, contextual registration should:

1. preserve the scheduling draft and its entered values;
2. request the minimum information needed at that point;
3. check likely duplicates before creation;
4. attach the validated client draft to the scheduling draft as the selected patient;
5. create both the client and the occurrence only when the user confirms the new appointment.

Abandoning or correcting the scheduling draft must not create the client. If final scheduling validation fails, the interface preserves both drafts for correction and must not present the client as created.

Standalone registration remains available through the Patients area.

Clinical, administrative and financial details must be filtered by effective permission, and relevant corrections or changes must preserve history and recoverable states.

## Shared Agenda infrastructure

Agenda is a shared operational surface.

Its common infrastructure supports:

- temporal views and clinic or unit context;
- availability for professionals, rooms and resources;
- identification of limited-resource conflicts;
- operational history;
- general creation, rescheduling and cancellation actions.

Shared infrastructure does not impose one meaning for an appointment, attendance, cancellation, replacement or credit across every specialty.

Each specialty module defines the lifecycle and consequences of its own occurrences under the operational policy configured for that clinic or unit + module.

Active occurrences must not overlap when they reserve the same limited professional, room or equipment. A conflict should identify the affected resource and preserve the user's draft when possible, while allowing parallel activity when resources are distinct.

Permission cannot override a real resource conflict.

Cancelled events leave the operational grid and availability calculations but remain in history and audit records with their status and contextual reason.

Releasing a time or resource and deciding the session consequence are related but distinct outcomes.

### Agenda view preference

Week is the default Agenda view on first access.

After the user explicitly chooses another supported primary temporal view, such as Day, Movune should remember the user's most recent view and restore it on later visits.

This is a personal view preference rather than a clinic or module scheduling rule.

Persistent demonstration of this preference is not required in the current prototype.

### Agenda creation entry points

Scheduling may begin through an explicit creation action or contextually from an available temporal interval.

When creation begins from an interval, known temporal information may be prefilled while remaining reviewable and editable before creation.

The explicit creation action remains available independently of contextual scheduling shortcuts.

## Physiotherapy V1 flow

Physiotherapy uses individual appointments.

A patient may be served under a session package or plan or through a standalone appointment.

Initial assessment and relevant clinical information may include the patient's conditions, current health status, medications, pathology and medical diagnosis. Each client has one initial Physiotherapy anamnesis, a specialty-specific clinical record separate from administrative registration and documents. It may be completed after the client is created by the professional in Movune, then printed for the client's handwritten signature, or printed blank for the client to complete and sign. When an anamnesis was completed in Movune, the signed printed copy must be uploaded by an authorized user as a PDF; until then, its status is **Signature pending**. When the client completes the printed blank form, uploading its signed PDF creates an **External signed anamnesis** record without requiring transcription into Movune. A successful upload associates the signed copy to that clinical record without claiming electronic signature. A saved anamnesis is not overwritten; an authorized correction is an addendum with justification that preserves the original version. Its absence must not block complete client registration. Any anatomical reference used by the pain map is selected independently when clinically necessary; it must not be inferred from the optional gender field. Access to this information requires explicit clinical permission: secretarial users have no access, and administrative permission alone is insufficient.

A Physiotherapy session has one primary clinical progress record describing the activity performed and the patient's response in relation to their condition. It provides a free-text field and clearly identifies the date of the session to which the entry relates. A saved progress record is not overwritten: an authorized correction is recorded as an addendum with justification while preserving the original content. Physiotherapy also maintains dated pain-map snapshots and pain-level records in the authorized client context. A platform-completed anamnesis may establish the initial pain baseline; when the anamnesis is external, the timeline begins at the first registered session. Later records link to their respective sessions and progress entries. Pain level uses a numeric 0–10 scale, from no pain to unbearable pain. These records preserve the affected regions, their extent and progression over time, rather than overwriting a prior record when the affected area is reduced or changed.

The appointment, attendance, clinical progress record, pain record, session consumption, replacement entitlement and payment are independent facts. One must not be silently inferred from another unless an explicitly approved rule establishes the consequence. For an applicable physiotherapy appointment, recording Present, saving clinical progress, saving a pain record or explicitly consuming a session are approved consumption paths. The latter three paths also record Present when the client's current status is Pending or Confirmed; none creates an additional consumption when the client is already Present.

Scheduling, rescheduling, cancellation and session consequences follow the operational policy configured for the applicable clinic or unit + physiotherapy module. Before its scheduled start, an ordinary rescheduling moves the same occurrence after revalidating the target time, professional, room, resource, eligibility and plan allowance; it never creates a second appointment, charge or consumption. If the target cannot be confirmed, the original occurrence remains unchanged. After the scheduled start, the applicable attendance, absence, no-show or cancellation flow applies instead of retroactive rescheduling. Scheduling from an existing replacement entitlement is distinct: it creates a new occurrence linked to that entitlement and consumes it only after the new occurrence is confirmed.

Versioned treatment plans and explicit draft/finalization states remain clinical directions to refine. Corrections to saved Physiotherapy clinical progress use the approved addendum flow and preserve history.

### Plan frequency and scheduling eligibility

A physiotherapy plan may define a treatment frequency for an applicable period.

Examples include:

```text
2 sessions / week
3 sessions / week
1 session / month
When another appointment is requested, Movune must consider the patient's applicable plan frequency together with relevant occurrences and their effective consequences in that period.
The system must not enforce frequency through a naive count of appointment records.
Pending appointments reserve scheduling availability against the applicable frequency.
Completed or otherwise consumed sessions count according to their effective session consequence.
A cancellation that preserves or grants a replacement entitlement must not permanently consume the patient's opportunity to receive the corresponding treatment under the applicable replacement rules.
For example:
Plan
2 sessions / week

Current week
├── completed appointment
└── cancelled appointment
    └── replacement allowed

Result
→ another applicable appointment may be scheduled
When completed, consumed and pending occurrences already allocate the applicable plan frequency, or the applicable package has no available credits, Movune must signal that condition during scheduling and block final creation against that offer. The system must not infer an alternative appointment, create an additional charge automatically, or override the offer limit. The operational behavior after this signal remains a product decision and must not be inferred by the interface. After payment for an expired offer is recorded, paid standalone appointments remain independent and the renewed offer begins on the payment date. An authorized user may instead explicitly apply unpaid prior standalone appointments to the offer's sessions or credits; the offer then restarts from its previous expiry date and the selected appointments consume its allowance. This retrospective application must be traceable and never happen automatically.
Pilates V1 flow
Pilates supports fixed recurring classes as well as standalone classes.
The pilot operation allows up to four simultaneous participants.
A group class is one shared occurrence with individual reservations.
Capacity belongs to the class and its applicable resources, while each participant's reservation, confirmation, attendance, absence, contract or plan, cancellation, replacement and session consequence remain individual.
Each participant has one reservation state that is separate from attendance: **Reserved** occupies capacity and starts with attendance Pending; **Waiting interest** does not occupy capacity; **Reservation cancelled** releases capacity while preserving history; and **Interest removed** ends only waiting interest while preserving history.
- the same patient cannot be added twice to one occurrence;
- an existing class at the applicable interval should be reused to add a participant when appropriate instead of creating a duplicate occurrence;
- a waiting-list path applies when capacity is reached;
- cancelling or recording the absence of one participant does not remove the class or change the other participants' records;
- each participant's eligibility and plan validity are evaluated independently.
At the current stage, Pilates does not define participant-profile compatibility restrictions such as gender, age group, skill level or clinical profile.
When an applicable existing class has capacity and the participant satisfies the normal eligibility and scheduling requirements, the flow should favor adding that participant to the existing class.
Pilates uses monthly billing in the pilot scenario and may also support standalone classes.
Billing does not replace participant-level attendance, plan or session-consequence records.
Pilates waiting list
The waiting list represents interest in a Pilates time whose applicable class has reached capacity.
A waiting patient is not a confirmed participant in the class.
Waiting interests are displayed in chronological order of entry, with their recorded date and time, as a fair operational reference. This order does not select or promote a patient automatically: an authorized user may reserve the available place for any interested patient, and Movune preserves that manual decision in history.
When capacity later becomes available, Movune should signal to the authorized user that interested patients are waiting for that time.
The initial V1 does not automatically promote or select a waiting patient.
The authorized user reviews the waiting interest and decides the appropriate next action.
Automatic vacancy offers, messaging, response deadlines and promotion rules remain possible future enhancements and are not part of the current V1 behavior.
Validated V1 cancellation and replacement policy
Client absence communicated at least three hours before the appointment
→ eligible for a replacement within the same calendar month.

Late client absence or no-show
→ session is consumed by default.

Exception for a late absence or no-show
→ the professional may manually approve a replacement after evaluating the reason and preserving a justification.

At the end of that calendar month, any client-originated replacement still pending must be presented for an authorized user to remove or extend. An extension requires a manually chosen new expiry date.

For offer-backed Physiotherapy, this replacement rule applies only when the clinic or responsible professional causes the cancellation. The replacement has no deadline while the related offer or an effective renewal in the same chain is active. If the offer expires without renewal, the replacement expires one calendar month after offer expiry. For standalone Physiotherapy cancelled by the clinic or responsible professional, the replacement retains the standalone origin and expires exactly one calendar month after the effective cancellation. Calculate both deadlines in the unit time zone and deny final booking confirmation at or after the applicable cutoff.
The system must not automatically decide whether a reason deserves a replacement.
The policy applies to each participant individually, including within Pilates group classes.
The configured policy may vary by clinic or unit + module; Movune must not assume that every clinic operates identically.
Cancellation still releases the relevant time, capacity and resources immediately, while the replacement or consumption decision follows the applicable policy and any traceable professional exception.
Finite recurrence direction
Movune preserves the direction of finite recurring schedules with review before creation.
A preview should expose the date range, occurrence count, resource conflicts, capacity and participant eligibility.
- physiotherapy recurrence may depend on the patient's plan or package and clinic rules;
- Pilates recurrence may start from a fixed class with individual participant reservations;
- participants in one class may have different eligibility periods or plan validity;
- a Pilates series may create planned future classes with zero participants so they can receive later reservations;
- editing or cancelling a recurring series requires an explicit scope, such as one occurrence, this and future occurrences, or the entire series, followed by revalidation.
A collective series may extend through the latest eligible participant period, but each occurrence should include only participants eligible on that date.
A series may use multiple weekdays with different times.
Scope changes must be revalidated against resources, capacity, plans and contracts.
The detailed recurrence policy remains subject to validation in the pilot operation and must not be treated as completely closed V1 behavior.
Plans, sessions and basic finance
Editing a predefined plan or package affects only future assignments; existing client associations retain their original conditions. An offer that should no longer be assigned is archived rather than deleted.
Physiotherapy has distinct time-bound plans and finite session packages. Each catalog offer belongs to one specialty modality only; it must not be shared across Physiotherapy and Pilates. Only users with effective administrative permission create or configure the predefined offer catalog. Users granted the delegated permission to manage client offers — such as an authorized secretary or the responsible professional — may assign or renew only a predefined offer and record its payment; they cannot create a new offer from the client flow. Every offer defines a name, price, validity and payment format. Validity may be monthly, quarterly, semiannual, annual or custom. An offer may require one upfront payment or permit instalments; when instalments are permitted, their cadence is weekly or monthly and remains independent from the session allowance. Monthly billing uses a configured due day of the 5th, 10th, 15th, 20th or 25th. Weekly billing uses a configured weekday; when assigning it to a client, the user chooses the first payment date, after which the weekly charge repeats on that weekday without automatic prorating. The number of expected instalments derives from the configured validity and cadence: an annual offer billed monthly has twelve expected payments. The user may record payment for one or more complete upcoming periods at once, but no partial payment of an individual instalment is accepted; a multi-period prepayment receives no upfront-payment discount. The administrator may configure a discount only for full upfront settlement of the entire offer, as either a fixed monetary amount or a percentage. Plans additionally define a weekly or monthly session allowance. Packages additionally define a finite credit balance. Their end date is calculated from the assigned start date and configured term. Either offer becomes active independently from later payment registration and defaults its start date to the current date. A monthly package renews when payment for the following month is recorded. An annual package expires only at the end of its annual term and renews automatically when payment is recorded after expiry, whether its configured payment format is upfront or instalments. At package expiry, an authorized user explicitly chooses whether remaining credits expire or become separately tracked replacement entitlements with their origin recorded; preserved credits never increase the renewed package allowance. When payment renews an expired offer, paid standalone appointments do not reduce its allowance and the renewed offer starts on the payment date; an authorized user may explicitly apply unpaid standalone appointments instead, restarting the offer from its previous expiry date and consuming its allowance. Physiotherapy may also operate through standalone appointments, where one individual session is paid independently.
When an expected payment has not been recorded, the related offer remains active but is marked as financially pending. That financial pending state must be visible in the current appointment and while creating a new appointment; it does not block scheduling or silently change attendance, session consumption or clinical behavior.
Pilates uses monthly billing in the pilot scenario and may also support standalone classes.
Basic finance records payments and makes paid and pending amounts visible through a centralized authorized list of pending and recorded payments, while retaining their history in the client context. Each payment record uses one of the initial operational methods: Pix, cash or card, and preserves its actual payment date even when it is recorded later; this does not imply a payment-provider integration. Only an administrator may correct or reverse a recorded payment, with a required justification and preservation of the original record in history.

An authorized user may register a monthly recurring expense. It creates one expense on the selected day of each calendar month until cancelled; when that day does not exist in a shorter month, the occurrence uses that month's final calendar day.
Financial records must preserve their clinic or unit origin and, where applicable, the related module or activity.
Future financial views may combine clinics and modules only within the user's authorized scope.
Payment, balance, appointment creation, attendance, session consumption and clinical completion must never be coupled silently.
A replacement entitlement must also remain distinguishable from the appointment that originated it and from the future appointment in which it may eventually be used.
Versioned offers, balances derived from traceable credit movements rather than editable counters, reversals and closing activities remain product directions to validate as finance matures. A credit-consumption reversal is restricted to effective administrative permission, is available for up to seven calendar days after the related scheduled occurrence ends, requires a justification and preserves the original movement in history.
Receipts, advanced reconciliation, advanced reports and financial automation are not V1 commitments.
Daily operational view
The daily view should help authorized users act on:
- relevant clinical progress records;
- attendance and absences;
- cancellations and rescheduling;
- the current agenda and upcoming appointments;
- waiting-list attention where operationally relevant;
- outstanding financial items.
Dashboard, Agenda and other shared surfaces may vary in content, priorities and actions according to accessible clinics or units, enabled modules, effective permissions and the user's operational responsibilities.
They should adapt to context rather than become rigid clones for each job title.
Optional and post-V1 integrations
Transactional communication, external calendar synchronization and automation are optional or post-V1 capabilities, not requirements for the initial operation.
After acquisition and authorized configuration, integrations may complement local workflows, but must not block a local save.
When an external operation is available, its flow should expose requested, processing, failed and safe retry states.
External failure remains separate from the result of the local domain action.
Messages, notifications and integration status must not reveal clinical or financial details to users without permission.
WhatsApp and Google Calendar must not be represented as active V1 integrations.
Advanced reporting, broader automation and future specialty flows remain subject to separate discovery and validation.
If sensitive automation is introduced later, it must remain traceable, pausable and limited by effective authorization.
Relationship with detailed operational flows
This document intentionally does not define every interaction and state transition.
Detailed end-to-end behavior is maintained in [operational flows](./operational-flows.md).
When the detailed discovery process identifies a new high-level domain rule or invariant:
1. validate the rule explicitly;
2. record the operational detail in operational-flows.md;
3. propagate the high-level rule here when it affects product behavior across the flow.
The two documents must not contradict each other.
An unresolved question in the operational specification must not be silently converted into an approved rule here.
Flow invariants
Every flow must preserve:
- isolation by organization;
- unambiguous clinic or unit context;
- separation of module and integration enablement, operational configuration and user permission;
- history and auditability for sensitive facts and traceable exceptions;
- recoverable failure states and preservation of entered data when possible;
- data and actions filtered by effective access;
- independence from optional external integrations;
- separation of appointment, attendance, clinical progress, session or credit consumption, replacement entitlement and payment;
- specialty ownership of specialty-specific occurrence behavior;
- restraint against anticipating specialties or operational rules that have not been validated.
This remains a product blueprint.
It does not assert production implementation, completed integrations or a finalized technical architecture.
