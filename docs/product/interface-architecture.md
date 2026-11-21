# Movune interface architecture

## Purpose

This document defines the planned interface architecture for Movune: how navigation, shared surfaces, specialty modules, contextual actions and user workspaces are composed.

It does not define every operational rule or domain consequence.

Use the product documentation according to the following responsibilities:

- `product-overview.md` defines product direction, conceptual structure and scope;
- `core-flows.md` defines approved high-level product behavior and domain invariants;
- `operational-flows.md` defines detailed end-to-end operational workflows;
- this document defines interface composition, navigation and interaction architecture.

The interface must expose approved product behavior without becoming the source of truth for domain rules.

---

# 1. Interface model

Movune should behave as one coherent product rather than a collection of disconnected modules.

The effective workspace is composed from:

```text
organization
+ selected clinic / unit
+ enabled modules
+ effective permissions
+ operational responsibilities
+ personal preferences
The Shared Core remains an architectural boundary and must not appear as a user-facing "Core" navigation item.
Shared operational surfaces may expose information originating from multiple enabled specialty modules when the user is authorized to access it.
Specialty-specific behavior should remain identifiable without forcing unnecessary navigation layers.
2. Primary navigation
When accessible, shared operational destinations should appear directly in navigation.
Examples include:
- Dashboard;
- Agenda;
- Patients;
- Finance;
- Settings or administration where authorized.
Do not place these areas under a user-facing "Core" section.
Specialty areas such as Physiotherapy and Pilates may appear according to the organization's enabled modules and the user's effective access.
Modules that are not enabled or not authorized should generally be absent from operational navigation rather than displayed as permanently disabled destinations.
3. Module navigation behavior
The interface must avoid unnecessary intermediate navigation.
If only one specialty module is effectively available to the user, its relevant operational areas may be exposed directly.
If multiple specialty modules are available, the interface may introduce module context where it helps distinguish specialty-owned workflows.
Any module-context layer must provide a clear path back to shared product surfaces.
The interface must not imply that a professional belongs to only one specialty.
4. Clinic and unit context
Users with access to only one clinic or unit should not be forced through unnecessary context selection.
Users with access to multiple clinics or units require a clear indication of the currently active operational context and an understandable way to change it.
Changing clinic or unit context may affect:
- Dashboard content;
- Agenda occurrences;
- available professionals;
- patients visible within the authorized organization model;
- specialty configuration;
- financial information;
- operational actions;
- administration surfaces.
The interface must never visually imply access to information outside the user's effective authorization.
5. Shared operational surfaces
Shared surfaces are not neutral empty shells.
They adapt to:
- clinic or unit context;
- enabled specialty modules;
- effective permission;
- user responsibilities;
- relevant operational state.
The same Dashboard or Agenda may therefore present different information and actions to different authorized users without becoming separate products or rigid role-specific clones.
5.1 Header quick actions
When authorized, header quick actions are available independently of the current product surface.

**Schedule appointment** opens the scheduling modal over the current context rather than forcing navigation to Agenda.

**Register client** opens a standalone quick-registration modal without the complete-registration stepper. It collects only full name, one CPF-or-RG document field, phone and e-mail, following the same validation and duplicate-review rules as the quick client-registration flow.

Closing either modal returns the user to the original context. Availability of these actions remains subject to the user's effective permission and current clinic or unit context.
6. Dashboard
Dashboard is a shared operational surface.
Its purpose is to help the user understand what requires attention and move quickly to the relevant workflow.
It may surface information such as:
- current and upcoming appointments;
- relevant attendance or absence states;
- pending clinical actions;
- cancellations or rescheduling requiring attention;
- waiting-list attention;
- relevant financial pending items;
- other validated operational priorities.
Dashboard should favor actionable information over decorative analytics.
An item presented on Dashboard should lead to the appropriate operational context rather than duplicating an entire workspace inside Dashboard.
Dashboard composition may vary according to effective access and operational responsibility.
7. Agenda
Agenda is a shared temporal workspace.
It combines occurrences from the specialty modules available in the current operational context while preserving the meaning and state of each occurrence.
Agenda owns the interface for:
- temporal navigation;
- scheduling context;
- availability visualization;
- professionals;
- rooms;
- reservable resources;
- applicable filters;
- creation entry points;
- occurrence inspection;
- access to rescheduling and cancellation actions;
- conflict feedback.
Agenda does not own universal rules for:
- attendance;
- session consumption;
- replacement entitlement;
- specialty eligibility;
- clinical completion;
- payment.
Those consequences belong to the applicable operational and specialty flows.
The Agenda filter panel remains intentionally small: **Escopo** (my schedule, team or unit), **Modalidade**, **Profissional** when more than one is visible, and **Sala ou recurso**. Payment, attendance and clinical state remain in their respective contexts rather than becoming persistent Agenda filters. A temporary **Requer atenção** shortcut may expose relevant operational work without becoming a general state filter.
7.1 Initial Agenda view
On first access, the primary Agenda view is Week.
When the user explicitly switches between supported primary temporal views such as Day and Week, the product should remember the user's latest choice and restore it on future visits.
This is a personal view preference.
The interface architecture therefore permits persistent user-level Agenda view state, but the current prototype is not required to simulate that persistence.
The prototype may consistently open in Week while the persistence behavior remains documented for later implementation.
7.2 Agenda creation entry points
Agenda supports both explicit and contextual creation.
Explicit creation
A visible creation action such as:
+ Schedule
starts a scheduling flow without requiring the user to select an empty interval first.
Contextual creation
Selecting an available interval may start the same scheduling flow with known temporal information prefilled.
Example:
select Tuesday, 14:00
        ↓
new scheduling flow
        ↓
Tuesday + 14:00 already filled
Prefilled values remain reviewable and editable.
The contextual shortcut must not remove the explicit creation path.
7.3 Agenda occurrence presentation
Occurrences should communicate the minimum information necessary for temporal scanning.
The exact visual density may vary according to available space and view.
Potential visible information includes:
- patient or class identity;
- specialty or activity;
- time;
- relevant operational state;
- capacity for collective occurrences where useful.
The interface must not depend on color alone to communicate specialty or state.
Detailed information should be progressively disclosed rather than forcing every occurrence to contain all available data.
7.4 Occurrence inspection
Selecting an occurrence should favor contextual inspection before unnecessary full-page navigation.
The interaction hierarchy is:
Inline
→ Popover
→ Drawer
→ Page
Use the smallest surface that safely supports the task.
A lightweight occurrence inspection may expose:
- patient or class;
- date and time;
- professional;
- room or applicable resources;
- relevant status;
- plan or participation context where authorized;
- contextual actions.
For an applicable physiotherapy appointment, the drawer may show the active offer and remaining session or credit context, and expose the permitted consumption action. It must not become the primary surface for managing an offer, its payments or its credit history.
More complex workflows may escalate to a drawer or dedicated page.
Clinical or financial details must not be exposed merely because the occurrence itself is visible.
7.5 Conflict feedback
When scheduling information creates an apparent conflict, the interface should communicate it as early as reasonably possible.
Conflict feedback should:
- identify the affected professional, room or resource;
- explain what needs attention;
- preserve entered information whenever possible;
- keep correction close to the conflicting field or context.
The interface may anticipate conflicts, but production acceptance remains subject to authoritative server-side validation.
The UI must not offer a permission-based override for a real physical-resource conflict.
8. Contextual patient registration
Patient creation may begin from Agenda when search does not find an appropriate existing record.
This flow should remain contextual rather than forcing the user to abandon scheduling and navigate through the standalone Patients area.
The interface should:
1. preserve the scheduling draft;
2. collect only the minimum patient information needed at that moment;
3. expose likely duplicate matches before creation;
4. attach the validated client draft as the selected patient in that scheduling draft;
5. create the client only together with final confirmation of the appointment.
If final appointment validation fails, the interface must preserve both drafts for correction and must not display the client as created.
The standalone Patients creation flow remains available independently.
9. Physiotherapy scheduling presentation
Physiotherapy appointments are individual occurrences.
When the selected patient has an applicable physiotherapy offer, the scheduling interface should expose relevant offer context necessary for the scheduling decision.
This may include information such as:
- applicable frequency;
- relevant completed or consumed sessions for the period;
- pending appointments already allocating frequency;
- replacement availability when applicable.
- financial-pending state when an expected payment is overdue.
The same financial-pending indicator appears in the related individual appointment. It informs the user without blocking creation or changing clinical, attendance or session-consumption behavior.
The interface must not determine plan availability through a simple visual count of appointments.
When the applicable frequency is already allocated or consumed, or the applicable package has no available credits, the interface must signal that condition and keep final scheduling unavailable. It must not offer an inferred alternative appointment, an exception confirmation or a charge. When an expired offer is renewed by payment, the client context keeps paid standalone appointments independent and begins the renewed offer on the payment date. It may let an authorized user explicitly select unpaid prior standalone appointments instead, restart the offer from its previous expiry date and apply them against its allowance; this action must be traceable.
10. Pilates occurrence presentation
Pilates uses collective class occurrences with participant-level reservations.
Agenda should present one class rather than unrelated overlapping appointment cards for every participant.
The class drawer distinguishes Reserved participants from Waiting interest without conflating either state with attendance. A cancelled reservation and removed interest remain visible only through authorized history, while attendance continues to use its separate participant-level status.
Example:
Pilates
10:00–11:00
3 / 4 participants
Inspecting the occurrence may progressively expose its participants and their individual states.
Participant-level actions must remain scoped to the selected participant unless the user explicitly performs a class-level action.
10.1 Adding a participant to an existing class
When a Pilates class already exists in the applicable interval and has capacity, the interface should favor adding the patient to that class rather than suggesting an unnecessary duplicate class.
At the current stage, the UI must not introduce unsupported compatibility categories such as:
- men / women;
- age groups;
- beginner / advanced;
- clinical-condition grouping.
Capacity and applicable participant eligibility remain the relevant validated constraints.
The same patient must not be selectable twice for the same occurrence.
10.2 Full class and waiting list
When capacity is reached, normal participant addition is unavailable and the interface should expose the applicable waiting-list path.
A waiting patient must be visually distinguishable from a confirmed class participant.
Interested patients are listed from oldest to newest and show their entry date and time. This ordering guides the authorized user's review but never prevents a documented manual choice of another interested patient.
When a vacancy later becomes available and interested patients exist, the interface should signal that attention is required.
Example:
Pilates
3 / 4 participants

Waiting list
2 interested

[Review waiting list]
The initial V1 must not imply automatic promotion.
An authorized user reviews the interested patients and decides the next action.
Future automated vacancy offers or communication must not be simulated as current V1 behavior.
11. Recurrence interface
Recurring scheduling must be finite and reviewable before creation.
The interface should expose enough information to understand the resulting series before confirmation.
For Pilates, the review permits a planned series with no initial participants. Its future occurrences remain visible as available classes with zero occupancy, so that reservations can be made later without recreating the operational schedule.
Depending on the applicable flow, this may include:
- start and end;
- selected weekdays;
- different times per weekday;
- occurrence count;
- conflicts;
- capacity;
- participant eligibility;
- plan or contract boundaries.
When multiple weekdays use different times, the interface must represent that structure directly rather than forcing one universal time.
Example:
Monday     09:00
Wednesday  14:00
Friday     10:30
Editing or cancelling recurring occurrences must request explicit scope when applicable:
This occurrence
This and future occurrences
Entire series
The selected scope must be understandable before confirmation. Past occurrences remain unchanged. When a Pilates series is ended, only future zero-occupancy classes are removed automatically. Any future class with participants is identified separately and must enter its explicit cancellation flow; the interface must never imply that those participants were silently removed.
12. Cancellation and rescheduling interface
Cancellation and rescheduling should preserve the distinction between:
Agenda consequence
and
session / replacement consequence
For example, cancellation may release the temporal slot immediately while the participant's session consequence follows the applicable specialty policy.
The interface should communicate both when relevant rather than collapsing them into one ambiguous status. Before its start, ordinary rescheduling preserves one occurrence and its history, and confirms the new date and time only after revalidating resources and eligibility; a failed validation leaves the original intact. After the start, the rescheduling action is unavailable and the applicable attendance, absence, no-show or cancellation flow remains available instead. A replacement uses its own linked scheduling draft and is consumed only after that draft is confirmed.
Cancelled occurrences should leave the active operational grid while remaining accessible through appropriate history.
Actions with meaningful consequences should request confirmation proportional to risk and communicate the consequence before final confirmation when it is already known.

### 12.1 Attendance and absence interface

The appointment drawer is the primary operational surface for the client's or participant's single operational status. The current value remains a compact, status-colored badge and opens its dropdown when selected. A small disclosure chevron inside the badge signals this affordance and changes direction while the dropdown is open. For Physiotherapy, the badge belongs to the client card; for Pilates, it belongs to each participant card within the collective-occurrence drawer. It must not be presented as one state for the whole class, as a separate "Client status" row, or as a large Attendance section. The status options are Pending, Confirmed, Absent, No-show and Present. The separate occurrence status appears only at the appointment level and is limited to Pending, In progress, Cancelled and Closed; it must not appear as a client or participant status. Except for explicit cancellation, the occurrence status follows its scheduled start and end automatically and never changes a client or participant status.

Agenda cards communicate compact status signals and pending records, but do not expose direct status-changing actions. Cancellation of an occurrence remains visually and operationally distinct from client or participant status. Selecting Absent asks for the actual notice time and communicates the resulting replacement path before confirmation. Selecting No-show requests confirmation and may capture a justification regardless of whether a replacement is granted. Authorized client and occurrence history must identify this record as a no-show, rather than an absence, and retain its justification when provided. Every pending replacement exposes its originating reason and applicable deadline in the client context and Dashboard. Client-originated replacements require an end-of-month decision to remove or extend them; extension requires the user to select a new expiry date manually. For Physiotherapy replacements after cancellation by the clinic or responsible professional, show the effective deadline in the unit time zone. For offer-backed appointments, indicate availability without a deadline while the related offer or an effective renewal in the same chain is active. The deadline uses offer expiry for an unrenewed offer and the effective cancellation instant for standalone appointments, as defined in Operational Flows §3.4. For an applicable physiotherapy appointment, the clinical-progress flow, linked pain-record flow and a separate explicit consumption action are available only while the client's status is Pending, Confirmed or Present. Each records Present if necessary and must make clear that it consumes one applicable session or credit; none consumes a second session when the client is already Present. A late administrative correction is initiated from the drawer, requires a justification and exposes the correction through authorized history.

The drawer uses the server's available actions. When an effective administrator records a first absence after the scheduled end, it requires a justification before confirmation. Formal correction remains a separate action.

13. Patients
Patients is a shared product area for administrative identity and authorized patient context.
The interface should support:
- search;
- progressive registration;
- patient overview;
- access to relevant specialty journeys;
- authorized historical context;
- contextual actions.
A client-list overview may expose four selectable summary filters in this order: **All**, **New**, **With active plan** and **Without active plan**. Selecting one filters the table and communicates the selected state. **New** filters client identities created in the current calendar month; the other plan filters describe plan association, not the administrative status of the client record. Each card compares the current month to date with the same number of days in the previous month. A compact five-month trend is permitted only when it communicates actual represented data rather than decorative bars.
A client's context uses the following tab order: **Details**, authorized **Clinical**, **Activities**, **Appointments** and authorized **Finance**. On narrow screens, the tab strip scrolls horizontally as its own accessible surface; labels remain intact and the selected tab is brought into view. Details contains only administrative information and documents. Appointments groups upcoming appointments first, then appointment history, and remains the primary context to view and act on pending replacements. Dashboard may surface the same replacement as an operational pending item that leads to that client context; a pending replacement must not be displayed as a dated Agenda occurrence.
The authorized **Finance** tab is the primary surface to manage that client's active physiotherapy offer, its balance, validity, payment records and credit history. Its primary offer card exposes the offer name and type, current state, validity and next payment; when payment is pending, the exact due date is visible and the card itself provides **Register payment**. When the client has no active offer, an authorized user starts **Assign plan or package** there; the flow selects a predefined catalog offer, permits an editable start date and confirms activation. For users with delegated client-offer-management permission, this modal must not expose a create-offer option: only the administrative catalog can create new plans or packages. The Finance tab keeps the client's financial history in context, with **Paid** and **Open** filters, rather than redirecting to the general Finance list.
A patient should not receive duplicate administrative identities merely because they participate in multiple enabled specialty modules.
The patient area must not expose every specialty or clinical section to every user.
Visible information and actions depend on effective access.
Detailed patient workspace behavior remains defined through operational discovery rather than inferred from this interface architecture.
14. Clinical surfaces
Clinical interfaces must preserve the distinction between shared patient context and specialty-owned clinical behavior.
The final architecture of a potentially shared extensible clinical workspace has not yet been approved.
Therefore, the interface must not prematurely assume:
- one universal clinical form;
- a generic form builder;
- identical clinical records across specialties;
- a fully generic medical-record engine.
Physiotherapy clinical workflows should be defined from validated physiotherapy needs first. The authorized client clinical context is organized into **Anamnesis**, **Progress** and **Pain level**. It is visible only to users with explicit clinical permission; secretarial users cannot access it, and administrative permission alone is insufficient. Each client has one initial Physiotherapy anamnesis, a separate clinical record rather than an administrative-document card: it remains available from the authorized client context after registration and does not block the complete-registration flow. The professional may complete it in Movune then print it for the client's handwritten signature, or print it blank for the client to complete and sign; the interface must not imply electronic signature. When completed in Movune, the record visibly remains **Signature pending** until an authorized user uploads the signed printed copy as a PDF no larger than 10 MB. Uploading the client-completed blank form instead creates an **External signed anamnesis** record; the interface must not ask the professional to transcribe its contents. Correcting a saved anamnesis opens an addendum flow with a required justification; it never silently replaces the original. Each Physiotherapy session presents one primary clinical-progress entry with the date of its referenced session clearly beside a free-text field. Correcting a saved entry opens an addendum flow with a required justification; it never silently replaces the original. The Pain level area uses a baseline recorded during a platform-completed anamnesis, or begins its timeline at the first registered session when the anamnesis is external. It then combines dated 0–10 intensity records linked to their respective sessions and progress entries. It displays a simple intensity graph beside a chronological timeline of two-dimensional front-and-back body-map snapshots, allowing an authorized professional to compare intensity, affected regions and progression without replacing prior records. Its anatomical reference is selected separately when needed, rather than inferred from the optional gender field. A three-dimensional body map remains outside this first clinical validation and must not change the underlying clinical history when considered later.

The initial Anamnesis form is an intentionally fixed Physiotherapy form. It presents name, date of birth and telephone as pre-filled client context; profession remains editable. Its analysis uses structured objective questions with conditional detail fields where appropriate. Body-region and pain-intensity controls belong only to **Pain level**, avoiding duplicated clinical inputs across tabs.
Any later shared clinical abstraction must emerge from explicit product validation.
15. Finance
Finance is accessible as a direct operational area when authorized. Its compact view selector exposes **Visão geral** by default and **Planos** as the catalog view. Visão geral uses the available workspace width for Faturamento, Custos and Margem de lucro, followed by one operational ledger. The ledger orders Details, contextual Action, Name, Category, Due date, Situation, Value, Payment date and Cancellation date; headers are sortable with a compact stacked-direction indicator and filters remain in the header row. Selection filters open a compact multi-select surface and monetary values use a separate condition-and-value surface. Details opens the complete entry context. A client revenue name opens that client's authorized Finance tab with a clear return path; an expense name opens the entry's own history and upcoming-event context. The available situation labels are **Em aberto**, **Pago**, **Atrasado**, **Cancelado** and **Debitado**. Contextual actions must show only when applicable and authorized.
**Plans and packages** is a dedicated screen within the Finance hierarchy, rather than a primary navigation destination. It manages the predefined offer catalog and is accessible only to users with effective administrative permission. Each offer is scoped to one specialty modality, and the catalog separates Physiotherapy offers from Pilates offers. Creating an offer belongs only to this catalog; client assignment and renewal flows select from it.
Editing a catalog offer affects only future assignments; the screen archives offers instead of deleting them when they should no longer be assigned.
In the client Finance tab, the active-offer header uses an icon-only **Adicionar plano** action. Its selection flow lists only unit-offered modalities for which that client has no active offer. An active-offer card keeps its own Register payment action, shows validity separately from **Próximo vencimento: DD/MM/AAAA**, exposes **Renovar** only during its final month, and exposes **Reativar** after expiry. The local Paid/Open financial-history filters retain a visible empty state when no records match.

Basic V1 finance should prioritize operational visibility into:
- payments;
- pending amounts;
- relevant origin or context;
- relationships to applicable plans, activities or services where defined.
A centralized authorized list distinguishes pending from recorded payments so that collection work does not require opening each client context. Pending payments are grouped as **Due today**, **Overdue** and **Upcoming due dates**, alongside a view of recorded payments. Each pending item exposes **Register payment**, which opens a short modal to select one or more complete upcoming periods, then capture the resulting amount, payment method and actual payment date; it must not accept partial payment of a period. The authorized client Finance tab retains the same client's payment history in place, with local **Paid** and **Open** views, and supports the relevant contextual action from the applicable offer card.
An overdue expected payment leaves its related offer active and produces a non-blocking financial-pending indicator in the client and scheduling contexts.
Finance must not visually imply that payment is automatically equivalent to:
- attendance;
- session consumption;
- appointment completion;
- clinical completion.
Financial information must remain filtered by effective authorization and clinic or unit context.
Advanced finance remains outside the mandatory V1.
16. Settings and administration
Configuration should be separated according to ownership.
Relevant categories may include:
Organization
Clinic / unit
Specialty module
Integrations
Team and permissions
Plan and subscription
Personal preferences
The interface should not mix personal presentation preferences with clinic operational policy.
Only authorized users may administer organization-level, subscription, team or permission settings.
A user may control their own supported personal preferences without changing the experience of other users.

Personal preferences are reached from the account control through a compact modal, not a full settings screen. It contains language, text-size and theme controls; theme is limited to light and dark icon-only choices, with no system option.
17. Integrations
Optional integrations should normally be configured through Settings or another appropriate administrative surface.
An integration should receive a dedicated primary operational area only if frequent operational use later justifies one.
External processing state should be communicated where relevant without changing the result of an already successful local action.
The interface must distinguish:
local action succeeded
external processing pending
external processing failed
external retry available
WhatsApp, Google Calendar and other optional integrations must not be presented as active V1 capabilities merely because future interface locations are anticipated.
18. Responsive architecture
Movune is a responsive web application.
Desktop and mobile should preserve the same product concepts while adapting interaction and information density to available space.
Responsive behavior should not be achieved by simply shrinking desktop layouts.
On smaller screens:
- prioritize the current task;
- reduce simultaneous information when necessary;
- preserve access to important context;
- move secondary actions into appropriate progressive surfaces;
- maintain touch-target accessibility;
- avoid horizontal structures that become unusable when a more appropriate mobile representation exists.
A future native mobile application is not required by this architecture.
19. Progressive disclosure
Movune uses progressive disclosure to control complexity.
The preferred interaction hierarchy is:
Inline
→ Popover
→ Drawer
→ Page
Inline
Use when information or action belongs directly to the current context.
Popover
Use for lightweight inspection or a small set of contextual actions.
Drawer
Use when the user needs more detail or a contained workflow without losing the surrounding workspace.
Page
Use for workflows that require substantial space, navigation, history or focused work.
Do not open a full page when a smaller surface safely completes the task.
Do not force a complex workflow into a popover merely to avoid navigation.
20. Prototype boundary
The prototype should validate product and interaction decisions, not simulate every eventual persisted or infrastructure-backed behavior.
A documented behavior does not automatically require prototype implementation.
Examples include:
- persisted personal Agenda view preference;
- production-grade permission enforcement;
- authoritative concurrent conflict validation;
- live external integration processing.
The prototype should demonstrate the visible states and interactions necessary to validate the product decision when those states materially affect usability.
Global or infrastructural behavior may remain documented when simulating it provides little validation value.
21. Relationship with operational flows
Detailed workflow decisions belong to operational-flows.md.
When operational discovery establishes a behavior that changes how a surface is composed or how the user reaches an action, this document should be updated accordingly.
When the discovery only changes domain consequences, this document does not need to duplicate them.
The interface must never resolve an open domain question by inventing a convenient UI behavior.
22. Interface invariants
The interface architecture must preserve:
- direct access to shared operational surfaces when authorized;
- no user-facing "Core" navigation layer;
- contextual composition based on clinic or unit, modules and permissions;
- separation between module enablement and user authorization;
- separation between clinic policy and personal preference;
- progressive disclosure;
- preservation of user context and entered data whenever possible;
- clear distinction between collective occurrences and participant-level state;
- clear distinction between Agenda consequences and session, clinical or financial consequences;
- absence of unsupported specialty or participant rules;
- accessibility across navigation and interaction surfaces;
- responsive behavior appropriate to the available space;
- no representation of future integrations or capabilities as already operational.
