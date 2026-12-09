# Phase 2: Clients and context - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-11-13
**Phase:** 2-clients-and-context
**Areas discussed:** duplicate review, client workspace scope, registration sequence, administrative access

---

## Duplicate review

| Option | Description | Selected |
|---|---|---|
| Block on any similar client | Uses names or other textual similarity as identity evidence. | |
| Deterministic identity signals with review | CPF/RG, telephone and e-mail can trigger a block or explicit review. | ✓ |

**User's choice:** Approved the distinction between unequivocal and possible duplicate matches.
**Notes:** Unequivocal duplicate directs to the existing client. A possible match keeps the draft, shows the relevant data for human review and never merges automatically.

---

## Client workspace scope

| Option | Description | Selected |
|---|---|---|
| Show all future areas as placeholders | Displays Agenda, Clínico and Financeiro before their real modules exist. | |
| Show only the implemented administrative context | Start with Dados; reveal other areas only with their authoritative modules. | ✓ |

**User's choice:** Show only Dados initially.
**Notes:** Empty or simulated tabs are not acceptable.

---

## Registration sequence

| Option | Description | Selected |
|---|---|---|
| Build complete registration first | Includes optional administrative data before validating quick registration. | |
| Validate quick registration first | Full name, document and phone/e-mail first; optional data later. | ✓ |

**User's choice:** Optional data follows the quick registration.
**Notes:** Date of birth, address and gender are deferred until the quick flow is functional.

---

## Agenda-linked registration

| Option | Description | Selected |
|---|---|---|
| Simulate an Agenda now | Adds a placeholder booking flow in Phase 2. | |
| Couple it to the real Agenda | Implement draft preservation and final joint confirmation in Phase 3. | ✓ |

**User's choice:** Move the effective contextual-registration delivery to Phase 3.
**Notes:** This prevents a simulated booking flow and preserves the rule that client plus occurrence are created only on final confirmation.

---

## Administrative access

| Option | Description | Selected |
|---|---|---|
| Limit quick registration to one role | Restricts basic administrative client work to Administradora. | |
| Authorize basic client data by effective unit scope | Administradora, Profissional and Recepção can create/search/view administrative data; clinical and financial access remains separate. | ✓ |

**User's choice:** Approved authorized administrative access for all three initial roles.
**Notes:** API-derived organization and unit scope remains mandatory.

---

## the agent's Discretion

- Choose the minimal clear list/search/navigation presentation that fits the authenticated Web shell.

## Deferred Ideas

- Complete optional registration fields after the quick flow is proven.
- Agenda-linked registration in Phase 3.
- Client clinical, appointment and financial contexts in their authoritative modules.
