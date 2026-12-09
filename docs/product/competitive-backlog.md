# Movune competitive backlog

## Purpose and status

This document records product ideas, workflow patterns and opportunities identified through competitive research and external product references.

It is an exploratory backlog.

Nothing in this document becomes approved Movune behavior merely because it:

- exists in another product;
- appears useful;
- solves a similar problem;
- could become a competitive differentiator;
- fits the current architecture;
- is technically feasible.

This document is deliberately non-normative.

Approved Movune behavior belongs in the appropriate product source of truth only after explicit validation.

---

## Relationship with product documentation

The documentation flow is:

```text
External reference
        ↓
Competitive backlog
        ↓
Product discussion and validation
        ↓
Explicit decision
        ↓
Applicable source of truth
        ├── product-overview.md
        ├── core-flows.md
        ├── operational-flows.md
        └── interface-architecture.md
        ↓
Prototype, when validation requires it
        ↓
Production implementation, when in scope
An item remaining in this backlog must not be interpreted as:
- approved scope;
- V1 scope;
- roadmap commitment;
- prototype requirement;
- architectural requirement;
- commercial commitment.
References are evidence and inspiration, not requirements.
1. Classification
Items in this backlog use the following classifications.
Structural candidate
An external reference has exposed a concept that may affect an important product or architectural boundary.
It requires explicit evaluation before being incorporated into Movune.
A structural candidate is not automatically approved merely because changing the architecture later could be expensive.
Future candidate
The capability appears potentially useful for validated Movune users or workflows but is not necessary to the current V1.
It may be revisited after the initial operational cycle is validated.
Future exploration
The idea may represent a longer-term expansion, integration or differentiator.
There is currently insufficient evidence to treat it as planned functionality.
Already covered
Competitive research independently reinforces behavior or a concept already present in Movune's approved documentation.
No new product decision is created.
The reference may remain recorded as market evidence.
2. Clinical workspace extensibility
Classification: Structural candidate
Reference observed: Feegow Clinic
Some clinical-management products support configurable or specialty-specific clinical records and forms.
This raises a relevant question for Movune:
Should Movune provide a shared clinical workspace or record infrastructure that specialty modules extend with their own clinical record types, forms and behavior?

A possible conceptual direction would be:
Shared patient context
        ↓
Clinical workspace
        ↓
Specialty-owned clinical capabilities
        ├── Physiotherapy assessment
        ├── Physiotherapy progress record
        ├── specialty-specific tests
        └── future validated specialty records
This direction appears compatible with Movune's existing distinction between shared capabilities and specialty-owned behavior, but it has not yet been explicitly approved as the clinical-record architecture.
Current status
Do not implement a generic form builder, generic medical-record engine or speculative specialty framework.
The question should be resolved while detailing the Physiotherapy clinical workflow.
3. Reservable rooms and resources
Classification: Already covered
Reference observed: Feegow Clinic
Competitive research showed scheduling systems that reserve not only professionals but also rooms and equipment.
Movune already defines this direction.
Existing approved product behavior includes:
- professional availability;
- rooms;
- reservable resources;
- limited-resource conflict detection;
- resource context within Agenda.
Therefore, the competitive reference does not create a new requirement.
It provides additional market evidence that the existing Movune scheduling direction addresses a real operational pattern.
4. Body pain map
Classification: Future candidate
Reference observed: Fisioware
A physiotherapy assessment may benefit from a visual body representation through which the professional records pain or discomfort.
Potential information could include:
- anatomical location;
- laterality;
- pain intensity;
- observations;
- changes across assessments.
A future implementation could relate this information to an appropriate pain scale where clinically validated.
Potential value
- faster clinical recording;
- clearer visualization;
- easier comparison across treatment;
- physiotherapy-specific product depth.
Current status
Not part of the approved V1.
This capability should be evaluated during detailed discovery of the Physiotherapy assessment workflow rather than added because a competitor provides it.
5. Pain scales and assessment instruments
Classification: Future candidate
Reference observed: Fisioware
Competitive research identified structured physiotherapy assessment capabilities including pain scales and tests associated with clinical evaluation.
Movune may eventually provide appropriate structured assessment instruments.
Possible future directions include:
- pain scales;
- region-specific tests;
- condition-specific tests;
- reusable assessment structures;
- comparison between assessments.
Current status
No specific scale, clinical test library or assessment protocol is approved by this backlog.
Clinical content requires dedicated validation before becoming product behavior.
6. Region-specific or condition-specific physiotherapy tests
Classification: Future candidate
Reference observed: Fisioware
A future Physiotherapy module could provide relevant assessment tools according to the patient's condition or anatomical region rather than presenting every possible field in one large assessment form.
Potential benefits include:
- progressive disclosure;
- reduced form complexity;
- better clinical relevance;
- more structured longitudinal information.
Current status
Not V1 scope.
The product must not invent clinical protocols or assume that all physiotherapists use the same assessment methodology.
7. Waiting-list vacancy assistance
Classification: Already partially covered / future enhancement
Reference observed: SinapSYS and similar scheduling products
Movune already has an approved Pilates waiting-list path.
Current V1 behavior is intentionally human-controlled:
Full class
→ interested patient enters waiting list
→ vacancy becomes available
→ Movune signals waiting interest
→ authorized user decides what to do
No automatic promotion is currently approved.
Competitive research suggests possible future enhancements such as:
- automatic vacancy notification;
- offering the vacancy to an interested patient;
- response deadlines;
- progression to another interested patient after refusal or expiration.
Current status
Only the signaling and human-decision behavior belongs to the current operational direction.
Automation remains future exploration.
8. Operational check-in and check-out
Classification: Future candidate
Reference observed: Feegow Clinic
Some clinic systems explicitly record operational arrival and departure states.
Potential events could include:
patient arrived
→ waiting
→ care started
→ care completed
→ patient left
Potential future uses include:
- waiting-time visibility;
- delays;
- actual care duration;
- operational occupancy;
- reception workflows;
- service metrics.
Current status
Movune already distinguishes appointment, attendance, clinical progress, session consequence and payment.
Check-in and check-out are not currently approved as additional V1 domain events.
Before adoption, the product must establish whether the pilot operation benefits from this additional operational detail.
9. Professional revenue sharing
Classification: Future candidate
Reference observed: Feegow Clinic
Organizations with multiple professionals may need to calculate professional compensation or revenue sharing.
Possible rule dimensions include:
- professional;
- service;
- specialty module;
- clinic or unit;
- percentage;
- fixed amount;
- other validated compensation rules.
Example:
Service revenue
R$ 150

Clinic
60%

Professional
40%
Potential value
This may become relevant when Movune expands from a solo professional to clinics with teams.
Current status
Not required by the initial pilot operation and not part of V1.
Do not add compensation rules to basic Finance until dedicated discovery validates the need and expected behavior.
10. Advanced finance
Classification: Future exploration
Reference observed: Feegow Clinic and broader management-software market
Potential future financial capabilities observed in the market include:
- accounts payable;
- accounts receivable;
- cash flow;
- cost centers;
- revenue sharing;
- financial projections;
- reconciliation;
- income statements;
- advanced financial reporting.
Current status
Movune V1 requires basic operational finance and visibility into payments and pending amounts.
Movune must not become a general ERP merely because advanced financial capabilities exist in competing products.
Each future capability should be validated against the operational needs of the target customer.
11. AI-assisted clinical documentation
Classification: Future exploration / potential differentiator
Reference observed: DataPronto
AI may eventually reduce the administrative effort involved in clinical documentation.
A possible workflow is:
professional starts assisted capture
        ↓
care occurs
        ↓
authorized content is processed
        ↓
AI proposes structured documentation
        ↓
professional reviews
        ↓
professional edits when necessary
        ↓
professional explicitly confirms
        ↓
approved content becomes part of the clinical record
Potential applications include:
- draft progress records;
- draft anamnesis;
- structured summaries;
- extraction of relevant information into appropriate fields.
Human-review principle
AI-generated clinical content must not silently become a finalized clinical fact.
The responsible professional must remain able to:
- review;
- correct;
- reject;
- explicitly confirm
the proposed content before it becomes an authoritative clinical record.
Additional concerns requiring future discovery
Any implementation would require evaluation of:
- privacy;
- consent where applicable;
- sensitive-data processing;
- retention;
- audio handling;
- model/provider selection;
- auditability;
- accuracy;
- failure states;
- cost;
- applicable legal and professional requirements.
Current status
Not V1 scope.
No AI clinical feature is approved for implementation.
12. Home care and travel support
Classification: Future exploration
Reference observed: Fisioware
Professionals who provide care outside a clinic may have scheduling needs that include physical travel.
Potential future capabilities include:
- appointment address;
- travel time;
- distance;
- route context;
- travel cost;
- geographic service areas;
- scheduling availability that considers travel.
Current status
Not part of the initial pilot scope.
If validated later, Home Care should be explored as an operational context with its own real requirements rather than adding speculative location fields throughout the current product.
13. Public API and integration ecosystem
Classification: Future exploration
Reference observed: Feegow Clinic and broader SaaS market
As Movune matures, external systems may need controlled access to product capabilities.
Potential directions include:
- public API;
- webhooks;
- official integrations;
- import and export;
- integration partners;
- authorized external automation.
Current status
Movune already intends to use an independent API internally, but this does not imply that the API will be public.
A public developer platform is not a V1 commitment.
External access would require dedicated decisions around:
- authorization;
- tenant isolation;
- scopes;
- rate limits;
- versioning;
- auditability;
- data protection;
- developer experience.
14. Third-party integrations with variable cost
Classification: Future commercial and product consideration
Reference observed: broader SaaS market and current Movune integration direction
Some optional capabilities may create recurring or usage-based third-party costs.
Examples may include:
- WhatsApp;
- SMS;
- AI processing;
- electronic signatures;
- payment processing;
- fiscal services;
- additional storage;
- communication providers.
Potential commercial models include:
fixed add-on
usage allowance
usage-based billing
provider cost pass-through
subscription + usage
Current status
No pricing model is approved by this document.
The relevant principle is that Movune should not promise unlimited externally priced consumption without understanding the cost and commercial consequences.
Detailed pricing belongs to future commercial definition rather than operational V1 behavior.
15. Competitive-reference rules
When a new competitor or adjacent product is studied, the following questions should be asked before changing Movune:
1. What real user problem does the referenced capability solve?
2. Does that problem exist in Movune's validated operating context?
3. Is the capability already covered by an approved Movune concept?
4. Does it expose a structural limitation that should be discussed now?
5. Is it necessary for the current V1?
6. Is it necessary for the current prototype to validate a decision?
7. Could it remain here safely until there is real user evidence?
8. Would adding it increase complexity without improving the initial operational cycle?
The default outcome of discovering an interesting capability is:
record
→ classify
→ preserve for future evaluation
not:
discover
→ add to V1
→ add to prototype
→ implement
16. Prototype protection
The competitive backlog must not be used as a checklist for prototype completeness.
A competitive idea belongs in the prototype only when an explicit product decision determines that the prototype needs to validate it.
This is especially important during the current reconstruction phase, where the prototype should remain focused on the smallest set of surfaces, states and interactions necessary to validate the planned operational V1.
Visual completeness and competitive feature parity are not prototype objectives.
17. Current reference register
Fisioware
Observed primarily as a reference for:
- physiotherapy workflows;
- structured assessments;
- body pain mapping;
- clinical tests;
- Home Care support.
SinapSYS
Observed primarily as a reference for:
- scheduling;
- waiting-list behavior;
- communication;
- operational automation.
Feegow Clinic
Observed primarily as a reference for:
- larger clinic operations;
- scheduling resources;
- configurable clinical records;
- professional revenue sharing;
- advanced finance;
- integration ecosystem.
DataPronto
Observed primarily as a reference for:
- AI-assisted clinical documentation;
- reduction of manual documentation effort.
The presence of a product in this register does not endorse the product, validate every advertised capability or establish it as a direct Movune competitor.
18. Promotion from backlog to approved product behavior
An item may leave this exploratory state only after explicit validation.
When approved:
1. record the decision in the appropriate normative document;
2. update related operational flows where applicable;
3. update interface architecture only if product surfaces or navigation change;
4. update technical foundations only if an architectural principle changes;
5. determine independently whether prototype validation is necessary;
6. keep this backlog entry as historical/reference context or mark it as incorporated.
Approval must be based on the Movune product decision itself, not merely on the external reference.