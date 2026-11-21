# Movune operational flows

## Purpose and status

This document is the detailed operational source of truth for how work happens inside Movune.

It complements:

- `product-overview.md`, which defines the product direction, conceptual structure and scope;
- `core-flows.md`, which records approved high-level product flows, domain rules and cross-flow invariants;
- `interface-architecture.md`, which defines product surfaces, navigation and contextual workspace composition.

This document describes operational workflows in enough detail to answer questions such as:

- how a workflow starts;
- which information and decisions are required;
- which states may occur;
- what happens after each action;
- which consequences belong to the current operation;
- which consequences remain separate;
- how one product area connects to another.

A behavior must not be added here merely because it appears reasonable or exists in another product. Undefined behavior remains explicitly open until validated.

Prototype behavior may demonstrate an approved flow, but simulation by itself does not establish a production rule.

---

## Documentation boundaries

The following distinction must be preserved:

```text
Product overview
→ what Movune is and what belongs to its approved scope

Core flows
→ approved high-level behavior and domain invariants

Operational flows
→ detailed end-to-end operational behavior

Interface architecture
→ where and how authorized product surfaces are composed

Competitive backlog
→ ideas and references that are not approved product behavior
A competitive reference becomes part of this document only after explicit product validation.

## 0. Shared client registration

### 0.1 Progressive registration and duplicate review

Client registration creates one shared administrative identity within the authorized organization context. The initial quick-registration step requires the client's full name, one document field and at least one contact channel: phone or e-mail. The quick form contains only these four fields; name and document are required, while the contact requirement applies jointly to phone and e-mail. Date of birth and structured address remain optional in the subsequent complete-registration step. Administrative notes are not part of registration and may be added later in the individual client context.

The document field accepts CPF or RG without requiring a prior type selection. A value formatted as CPF is validated as CPF; RG remains a flexible administrative identifier. Before identity creation, duplicate evaluation uses only normalized document, phone and e-mail values; it must not infer duplicate identity from name, date of birth, address or textual similarity. An unequivocal duplicate blocks creation and directs the user to the existing client record. A possible, non-conclusive match requires review while preserving the entered draft.

After quick-registration validation, the user may either confirm the quick registration and conclude the flow or continue to the complete-registration step. Until a final confirmation action occurs, all entered data belongs to one registration draft. Continuing to a later step must not create a client, add a row to the client list, open an individual client context or create a second administrative identity. Completing optional administrative data or documents must not remove the data already entered.

### 0.2 Complete-registration step in the prototype

The complete-registration step may collect optional date of birth, gender and a structured administrative address, then present applicable administrative documents and terms with their signature status. The prototype may demonstrate viewing a base template, a printable representation, applicable fillable fields and a temporarily selected signed file. It must not imply persistent upload, document storage, electronic signature, retention policy or PDF editing for administrative documents. Each client has one initial Physiotherapy anamnesis, an authorized, modality-specific clinical record rather than an administrative document. It may be started from the resulting client context and completed after registration: the professional may fill it in Movune then print it for the client's handwritten signature, or print a blank form for the client to complete and sign. When completed in Movune, the signed printed copy must be uploaded by an authorized user as a PDF no larger than 10 MB and is **Signature pending** until that upload succeeds. When the client completes the printed blank form, the authorized PDF upload creates an **External signed anamnesis** record and does not require the professional to transcribe its contents. The upload belongs to the clinical record and does not claim electronic signature. A saved anamnesis is corrected only through an authorized addendum with a required justification; its original version remains in history. This flow must not block complete client registration. Clinical access requires explicit permission: secretarial users do not view or act on anamnesis, progress or pain records, and administrative permission alone does not grant access. Gender must not select the anatomical reference for the clinical pain map automatically.

The initial Physiotherapy anamnesis follows the currently validated reference structure rather than a generic clinical-form engine. It pre-fills the client's name, date of birth and telephone from the administrative record; profession remains an editable clinical field. Its structured analysis asks about duration and onset of pain, headache, radiating pain and affected destination, medical follow-up, continuous medication and whether medication relieves pain, computer or notebook use, prolonged head-down posture, cervical-spine injury with specification, and sleeping-pillow use and quantity. The body-region marking and pain-intensity tracking are not duplicated in this form; they remain in the separate authorized Pain level area.

### 0.3 Optional plan selection during complete registration

After the client identity has passed quick-registration validation, the complete-registration flow may include an optional plan-selection step. Available plans are grouped by specialty modality. The user may leave any modality without a selected plan, select one plan in one or more different modalities, and select at most one plan within each modality group.

A selection made during the registration flow belongs only to that registration draft until the user confirms completion. Changing the selection within a modality replaces the previous draft selection for that same modality and must not create another client identity.

Only final confirmation of the complete registration creates the client and any selected active-offer associations. A client may then have zero or one active offer per modality, either a plan or session package. Associating an offer in this flow must not by itself create or imply a sale, payment, charge, contract, attendance, session consumption, replacement entitlement, appointment, clinical assessment or other clinical consequence. Those facts remain governed by their respective authorized operational flows.

1. Shared Agenda
1.1 Purpose
Agenda is a shared operational workspace for temporal organization and availability.
Its shared responsibilities include:
- clinic or unit context;
- date and period navigation;
- professional availability;
- rooms;
- reservable resources;
- operational occurrences;
- conflict identification;
- creation;
- rescheduling;
- cancellation;
- recurrence;
- operational history.
Agenda provides shared scheduling infrastructure but does not define one universal lifecycle for every specialty.
Physiotherapy and Pilates remain responsible for the meaning and consequences of their own occurrences.
Its V1 filter panel remains intentionally small: scope (my schedule, team or unit), modality, professional when more than one is visible, and room or resource. Payment, attendance and clinical state do not become persistent Agenda filters; they remain in their respective operational contexts. A temporary Requires attention shortcut may surface relevant operational work without becoming a broad status filter.
1.2 Effective context
Agenda operates within the user's effective workspace:
organization
+ selected clinic / unit
+ enabled modules
+ effective permissions
+ operational responsibilities
+ personal view preferences
If the user has access to only one clinic or unit, that context is used directly without requiring an unnecessary selection step.
If the user has access to multiple clinics or units, the currently selected operational context determines the Agenda data and actions.
No Agenda view may expose occurrences, patients, professionals, financial information or clinical information outside the user's effective access.
1.3 Initial temporal view
On the user's first access to Agenda, the default temporal view is:
Week
After the user explicitly changes between supported primary temporal views such as Day and Week, Movune should remember that user's most recent choice and restore it on later visits.
This is a personal view preference.
It is not:
- a clinic policy;
- a module configuration;
- a scheduling domain rule.
The current prototype is not required to demonstrate persistence of this preference. The behavior belongs to the documented product direction and may be implemented when persistent user preferences exist.
1.4 Starting a new scheduling flow
A new scheduling flow can begin through at least two explicit interaction paths.
Explicit creation
Agenda
→ + Schedule
→ scheduling flow
Contextual creation
Agenda
→ select an available temporal interval
→ scheduling flow
→ selected date and time are prefilled
Contextual creation is an efficiency shortcut and does not replace the explicit creation action.
The user must remain able to review and change prefilled information before creation.
1.5 Patient selection
When an occurrence requires a patient, the user searches the organization's authorized patient records before creating a new person.
Search patient
        ↓
Appropriate record found?
   ┌────┴────┐
  Yes        No
   │          ↓
   │    contextual registration
   │          ↓
   │    minimum required data
   │          ↓
   │    duplicate evaluation
   │          ↓
   │   attach client draft
   │          ↓
   └────→ select patient
              ↓
       continue scheduling
Contextual patient registration must preserve the scheduling draft and already entered values.
The validated client draft is the selected patient for the remainder of that scheduling draft, but it is not yet a persisted client and must not appear in client search, the client list or an individual client context.
Only the final confirmation of the new appointment creates both the client and the occurrence. If the user abandons the flow or final scheduling validation fails, Movune must preserve the entered client and scheduling values for correction when possible without creating the client.
2. Shared scheduling validation
2.1 Limited-resource conflicts
Before an active occurrence is accepted, applicable limited resources must be validated.
These may include:
- professional;
- room;
- equipment;
- other reservable resources applicable to the occurrence.
Two active occurrences cannot reserve the same limited resource for overlapping incompatible intervals.
A detected conflict should identify the affected resource and preserve the scheduling draft whenever possible.
Permission does not allow a user to override a real physical-resource conflict.
2.2 Local preview and final authority
The interface may detect and communicate apparent conflicts early to improve the experience.
The production API remains the final authority for accepting the operation.
This distinction prevents concurrent activity or stale interface state from bypassing scheduling rules.
3. Physiotherapy scheduling
3.1 Occurrence structure
Physiotherapy uses individual appointments.
A physiotherapy appointment belongs to one patient and may operate under an applicable plan or package or as an authorized standalone appointment.
The following remain distinct facts:
appointment
attendance
clinical progress
session consequence
replacement entitlement
payment
Creating or completing one of these facts must not silently create or infer the others unless an explicitly approved rule defines that consequence.
3.2 Plan frequency
Editing a predefined offer affects only future client assignments; a client already assigned to it retains the original conditions. Offers are archived rather than deleted when they should no longer be assigned.
Only a user with effective administrative permission configures the predefined catalog of physiotherapy offers. A user with delegated client-offer-management permission — for example, an authorized secretary or the responsible professional — may assign or renew only a predefined offer and record its payment; the client flow must not let that user create a new offer. Each catalog offer belongs to one specialty modality only, so Physiotherapy and Pilates have distinct offers and rules. Every catalog offer has a name, price, validity and payment format. Validity is selected as monthly, quarterly, semiannual, annual or custom. An offer may require one upfront payment or permit instalments; when instalments are permitted, payment cadence is selected independently as weekly or monthly. A monthly cadence uses a configured due day of the 5th, 10th, 15th, 20th or 25th. A weekly cadence uses a configured weekday; when assigning the offer, the user selects the client's first payment date and later payments repeat on that weekday. Movune must not calculate a prorated initial weekly payment automatically. The expected number of instalments follows the selected validity and cadence, so an annual offer billed monthly has twelve expected payments. A user may record payment for one or more complete upcoming periods at once; Movune does not accept partial payment of an individual instalment. A multi-period prepayment receives no upfront-payment discount. The administrator may configure a discount only for full upfront settlement of the entire offer, choosing either a fixed monetary amount or a percentage. Each payment record uses Pix, cash or card and preserves the actual payment date, which may differ from the date of system entry; recording it must not imply an active payment-provider integration. Only an administrator may correct or reverse a recorded payment; both actions require a justification and preserve the original payment in history. A time-bound plan additionally has an allowed treatment frequency for a week or month. A session package additionally has a finite number of credits; its remaining credits may be scheduled as agreed between the client and clinic while it is active. The association may become active before its payment is recorded. Recording a pending monthly payment settles only that pending obligation of the current association; it does not by itself create, renew or reactivate another association. Renewal or reactivation remains a separate authorized action that starts the next association when the applicable validity rule permits it. Its start date defaults to the current date but may be adjusted to an earlier date; its end date is calculated from that start date and configured term. A monthly package renews when payment for the following month is recorded. An annual package expires only at the end of its annual term and renews automatically when payment is recorded after expiry, whether its configured payment format is upfront or instalments. At package expiry, an authorized user decides whether its remaining credits expire or become separately tracked replacement entitlements; preserved credits must not increase the renewed package balance. A missed expected payment does not suspend the active offer, but creates a financial-pending indicator in the related appointment and in subsequent scheduling drafts. A standalone appointment is a single paid session outside a plan or package.
Examples include:
2 sessions / week
3 sessions / week
1 session / month
When creating another physiotherapy appointment for a patient with an applicable plan, Movune must evaluate that plan's frequency against relevant appointments and session consequences in the applicable period.
The system must not determine plan usage merely by counting appointment records.
3.3 Pending appointments and frequency availability
An existing pending appointment reserves one of the patient's available scheduling opportunities for the applicable plan period.
Example:
Plan
2 sessions / week

Current week
├── Tuesday
│   └── pending
│
└── Thursday
    └── pending

Result
→ the planned weekly frequency is currently fully allocated
When the planned frequency is already allocated through applicable completed or pending occurrences, or the applicable package has no available credits, Movune must signal this condition during scheduling and block final creation against that offer. The interface must not infer an alternative appointment, convert the record silently, or create an additional charge automatically. The operational behavior after this signal remains a product decision and must not be inferred by the interface. When payment renews an expired offer, paid standalone appointments remain independent and the renewed offer starts on the payment date. An authorized user may explicitly apply unpaid prior standalone appointments to the offer's sessions or credits instead; the offer then restarts from its previous expiry date and the selected appointments consume its allowance. This retrospective application remains traceable and is never automatic.
#### 3.3.1 Rescheduling an unstarted occurrence

Before its scheduled start, ordinary rescheduling moves the same occurrence rather than creating another appointment. Movune revalidates the target date and time, professional, room, resource, participant or client eligibility, and applicable plan frequency or credits as one operation. The original allocation is considered released only for that validation; if the target cannot be confirmed, the original occurrence remains unchanged. A successful rescheduling creates no additional charge, payment, clinical record or session consumption and preserves its rescheduling history. After the scheduled start, the user must use the applicable attendance, absence, no-show or cancellation flow; retrospective rescheduling is not available. Scheduling from a replacement entitlement is different: its draft creates a new future occurrence linked to that entitlement, and the entitlement is consumed only when that new occurrence is confirmed.

3.4 Cancellation and replacement effect on frequency
A cancellation that preserves or grants a replacement entitlement must not permanently consume the patient's opportunity to receive the corresponding treatment within the applicable replacement rules.
Example:
Plan
2 sessions / week

Current week
├── Tuesday
│   └── completed
│
└── Thursday
    └── cancelled
        └── replacement allowed

Result
→ another applicable appointment may be scheduled
This must not be implemented as a naive count of appointments for the period.
Movune must consider the effective consequence of each occurrence.
The validated cancellation policy remains:
Client absence with at least three hours of notice
→ replacement allowed within the same calendar month

Late client absence or no-show
→ session consumed by default

Traceable professional exception for a late absence or no-show
→ replacement may be granted with justification

Offer-backed Physiotherapy cancellation
→ a replacement under this rule is granted only when the cancellation is attributable to the clinic or the professional responsible for the appointment. The replacement has no deadline while the related offer or an effective renewal in the same chain is active. If the offer expires without renewal, the replacement expires one calendar month after the offer expires in the unit time zone.

Standalone Physiotherapy cancellation attributable to the clinic or responsible professional
→ one replacement that retains the standalone origin, original occurrence, recorded cause and effective cancellation instant. It expires exactly one calendar month after that instant in the unit time zone.

For both origins, deny final confirmation at or after the applicable cutoff, including for a draft opened earlier.

A replacement entitlement and an appointment are distinct records or domain facts conceptually, even if the final technical model represents them differently. Every replacement entitlement preserves its originating reason, including early client absence, approved no-show, clinic or responsible-professional cause, or preserved unused package credit.
Every session or credit consumption must remain traceable. Reversing a consumption is restricted to a user with effective administrative permission, is available for up to seven calendar days after the scheduled end of its occurrence, requires a justification and preserves the original consumption in history rather than deleting it.
### 3.5 Monthly recurring expenses

An authorized user may mark a financial expense as monthly recurring. The recurrence starts on the selected date and creates one expense on the same calendar day of every following month until an authorized cancellation ends it. For a selected day 29, 30 or 31 that does not exist in a given month, that month's occurrence is created on its final calendar day. Cancelling the recurrence must not remove expense records already created.

4. Pilates scheduling
4.1 Collective occurrence
Pilates does not represent every participant as an unrelated individual appointment.
One Pilates class is a collective occurrence containing individual participant reservations.
Pilates class
│
├── participant A
├── participant B
├── participant C
└── participant D
Each participant has one reservation state, separate from attendance: **Reserved** occupies capacity and begins with attendance Pending; **Waiting interest** does not occupy capacity; **Reservation cancelled** releases capacity while preserving its history; and **Interest removed** ends only the waiting interest while preserving its history. Attendance values such as Confirmed, Absent, No-show and Present must not duplicate or replace these reservation states.
For the pilot operation, the maximum simultaneous capacity is four participants.
Each participant independently preserves relevant state and consequences, including:
- reservation;
- confirmation;
- attendance;
- absence;
- cancellation;
- plan or contract eligibility;
- replacement;
- session consequence.
Changing one participant must not silently change the others or remove the collective occurrence.
4.2 Reusing an existing class
When scheduling Pilates for an interval that already contains an applicable Pilates class, Movune should favor adding the patient to that class rather than creating an unnecessary duplicate occurrence.
At the current stage, there are no participant-profile compatibility rules such as:
- gender;
- age group;
- skill level;
- condition;
- clinical profile.
The primary participant-level availability condition currently defined is capacity, together with the normal eligibility and scheduling constraints applicable to that participant and occurrence.
The system must not invent participant segmentation rules that have not been validated.
4.3 Available capacity
When the existing class has available capacity:
Existing Pilates class
        ↓
capacity available
        ↓
evaluate participant eligibility
        ↓
prevent duplicate participant
        ↓
add participant reservation
The same patient cannot be added twice to the same occurrence.
4.4 Full capacity
When the class has reached its applicable capacity:
Existing Pilates class
        ↓
capacity reached
        ↓
participant cannot be added normally
        ↓
waiting-list path
Capacity belongs to the collective class and its applicable resources.
5. Pilates waiting list
5.1 Purpose
The waiting list records interest in a Pilates time whose applicable class is currently full.
It must not be treated as a confirmed participant reservation.
Waiting interests are shown oldest first, with their entry date and time. The chronological order is an operational reference, not an automatic promotion rule: an authorized user may reserve the available place for any interested patient, and that manual decision remains in the authorized history.
5.2 Vacancy after cancellation or removal
When a participant leaves an occurrence and a place becomes available, Movune does not automatically promote a waiting patient in the initial V1 behavior.
Instead:
Class full
+ interested patients waiting
        ↓
participant leaves / cancels
        ↓
capacity becomes available
        ↓
Movune signals that interested patients are waiting
        ↓
authorized user reviews waiting list
        ↓
human decision
The initial behavior therefore remains assisted rather than automated.
Movune must not automatically choose who receives the vacancy.
5.3 Manual waiting-list decisions
An authorized user reviews each interested patient in the context of the same collective occurrence. The visible manual decisions are:

- **Reserve spot**, available only while the class has capacity. It moves the selected interested patient into that same class with participant status **Pending**, updates capacity and removes that person from the waiting list. It does not create another class or an individual overlapping appointment.
- **Keep waiting**, which preserves the interest without occupying the vacancy or changing any reservation.
- **Remove interest**, which ends only the interest in that class. A reason is optional and the action remains visible in the occurrence's authorized history.

The same person cannot remain both a participant and an interested patient for the same occurrence. Reaching the pilot maximum of four participants prevents further reservation. When a vacancy exists while interests remain, Movune must continue signaling that human review is required; it must never promote a person automatically.
5.4 Future automation boundary
Future integrations or automations may support actions such as:
- notifying interested patients;
- offering a newly available place;
- handling an acceptance window;
- selecting the next eligible interested patient according to an approved policy.
None of these behaviors are part of the current V1 decision.
They must not be implemented merely because the waiting list exists.
6. Cancellation and operational history
The occurrence itself has one separate operational status: **pending**, **in progress**, **cancelled** or **closed**. This status is distinct from the client or participant status and from its clinical, session or financial consequences. Except for cancellation, it follows the scheduled interval automatically: it is Pending before its start, In progress from its start until its end, and Closed after its end. Cancellation is always an explicit authorized action. Closing an occurrence does not record attendance, consume a session or credit, create clinical progress, or create a financial effect. When an occurrence reaches its end with a client or participant still Pending, Movune creates operational attention for review.

Cancelling an occurrence has at least two distinct dimensions:
Cancellation
├── releases applicable time / capacity / resources
└── determines participant-specific session consequence
Releasing Agenda availability does not by itself determine whether a session was consumed or whether a replacement is available.
Cancelled occurrences leave the active operational grid and availability calculation when applicable but remain available through authorized history and audit context.
A reason or justification must be preserved where required by the applicable cancellation or exception flow.

### 6.1 Attendance, absence and replacement handling

For the client or participant, Movune exposes one operational status field rather than separate reservation and attendance fields. Its values are **pending**, **confirmed**, **absent**, **no-show** and **present**. Pending means that the client has neither confirmed attendance nor communicated absence, or has not yet attended. Confirmed means that the client communicated intent to attend. Absent means that the client communicated that they will not attend. No-show means that the client did not attend and gave no notice. Present records attendance. At the scheduled end time, a still-pending status requires operational attention.

This client or participant status remains independent from cancellation of the collective occurrence and payment. For an applicable physiotherapy appointment, recording Present consumes the corresponding session or credit. Saving its clinical progress, saving its linked pain record or using a separate explicit consumption action are equivalent approved consumption paths: when the client is Pending or Confirmed, each path also records Present; when the client is already Present, none creates another consumption. Those paths are unavailable while the client's status is Absent or No-show. Each Physiotherapy session has one primary clinical-progress entry, with free text and the clearly shown date of the session to which it relates. A saved entry is not edited in place: an authorized correction creates an addendum with a required justification and retains the original content in history. The same authorized client context maintains dated pain-map snapshots and pain-level records using a numeric 0–10 scale, from no pain to unbearable pain. A platform-completed anamnesis may establish the initial baseline; if the anamnesis is an external signed PDF, the pain timeline begins at the first registered session. Each later pain record is linked to its respective session and progress entry. A change to the marked affected region creates a new historical record, preserving the prior region and extent so pain progression can be reviewed over time. Recording Present never creates clinical progress or a financial record automatically.

Before, during or after the scheduled period, an authorized user may report an absence. When the client communicated the absence, the relevant time is the actual date and time of that communication, not the later time at which staff entered it in Movune. The interface may default that timestamp to the current time, but it must be reviewable and editable.

For an individual Physiotherapy appointment in Pending or Confirmed, authorized reception, the responsible professional, the occurrence creator and users with effective administrative permission may preview and make the first absence record up to and including the scheduled end. After that instant, only a user with effective administrative permission in the occurrence's unit may preview and make the first absence record, through seven calendar days after the scheduled end, inclusive, in the unit time zone. Saving the post-end record requires a justification. Store the actual notice time, recording time, actor and justification separately. After the cutoff the ordinary absence action and its preview close. Changing an existing Absent, No-show or Present record follows the formal correction rules below.

- If the actual notice occurred at least three hours before the scheduled start, the status is Absent and the applicable replacement is available within the same calendar month. The user chooses either to start rescheduling immediately or to leave the replacement pending.
- If the notice occurred less than three hours before the scheduled start, during or after the appointment, the status is Absent and the session consequence remains consumed by default. The authorized user may approve a replacement as a traceable exception, with a required justification; after approval, the same immediate-or-pending choice applies.
- If no notice was received, the status is No-show. Its session consequence remains consumed by default and a replacement can only be granted as the same traceable exception. The authorized history of the client and occurrence records the no-show, never an absence. A user may add a justification to that no-show even when no replacement is granted; the justification remains part of the history.

At the end of the calendar month, every pending replacement caused by a client absence or no-show must ask an authorized user whether to remove it or extend it. An extension requires a manually chosen new expiry date. For Physiotherapy cancellations attributable to the clinic or responsible professional, the replacement follows the offer-backed or standalone origin and the unit time zone as defined in §3.4.

Starting rescheduling from this flow opens a new scheduling draft associated with the replacement; it does not automatically create a future appointment. Leaving it pending creates a replacement entitlement visible in the authorized client context and, when relevant, as an actionable Dashboard pending item. A pending replacement does not appear as an Agenda occurrence because it has no date or time.

For Pilates, attendance, absence, notice time, replacement and exception decisions are individual to each participant. Changing one participant must not alter the collective occurrence or the records of other participants.

The occurrence's responsible user, its creator and users with effective administrative permission may record or correct attendance under the applicable action's rules. The responsible user and creator may do so through the scheduled end. An administrator may correct a record for up to seven calendar days after that end time. Every post-end correction requires a justification and preserves the prior value, actor, timestamp and reason in history.
7. Recurrence
Movune uses finite recurrence.
A recurring scheduling flow must provide review before creation and may need to evaluate:
- date range;
- total occurrences;
- weekday-specific times;
- professional availability;
- room availability;
- resource conflicts;
- Pilates capacity;
- patient or participant eligibility;
- applicable plan or contract period.

For Pilates, an authorized user may create a planned collective series without initial participants. Its finite setup requires the modality, start and end dates, selected weekday and time, responsible professional, room or applicable resource, and capacity. Each future occurrence in that series remains visible as an available class with zero occupancy until a participant is reserved; it is not an attendance, clinical or financial record merely because it exists.
Editing or cancelling a recurring series requires explicit scope when applicable:
this occurrence
this and future occurrences
entire series
Past occurrences remain unchanged in all cases. An edit to this and future occurrences revalidates only the affected future occurrences against availability, resources, capacity and eligibility before confirmation. Ending a Pilates series removes only its future planned occurrences with no participants. Future occurrences that already have participants are never cancelled silently: Movune identifies them and requires the authorized user to use the explicit cancellation flow for each affected occurrence, preserving each participant's applicable consequence and history.
8. Decisions still open for Agenda
The following operational questions remain intentionally open and must be resolved before this document is considered a complete Agenda specification:
1. Which Agenda interactions belong in the prototype versus documentation only?
These questions are not permission to invent behavior during implementation.
They are explicit discovery work.
9. Prototype boundary
The prototype exists to validate essential product behavior and interaction decisions, not to simulate every persisted preference or future system capability.
For Agenda specifically, the prototype may demonstrate approved high-value interactions such as:
- explicit appointment creation;
- contextual creation from an available interval;
- contextual patient registration;
- individual physiotherapy occurrences;
- collective Pilates occurrences;
- capacity;
- conflict feedback;
- cancellation;
- recurrence where needed for validation;
- waiting-list states where needed for validation.
It does not need to demonstrate every global or persisted state merely because that state is documented.
In particular, persistence of the user's Day/Week Agenda preference is a documented product behavior but is not required for the current prototype unless needed for another validation objective.
