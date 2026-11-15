# Phase 2: Clients and context - Context

**Gathered:** 2026-11-13
**Status:** Ready for planning

<domain>
## Phase Boundary

Establish the first persistent operational resource: one shared administrative client identity within the effective organization and unit context. This phase delivers quick registration, deterministic duplicate review, authorized search/listing and a focused administrative client workspace. It does not simulate Agenda, clinical or financial workflows that have not yet been implemented.

</domain>

<decisions>
## Implementation Decisions

### Progressive registration
- **D-01:** The first production slice is the quick registration only: full name, a single document field and at least one contact channel (telephone or e-mail). Date of birth, gender and structured address follow only after the quick flow is functional.
- **D-02:** The client workspace initially exposes only **Dados**. Agenda, Clínico and Financeiro must remain absent until their authoritative modules exist; the interface must not use empty or simulated tabs as placeholders.

### Duplicate review
- **D-03:** Duplicate evaluation is limited to normalized CPF/RG, telephone and e-mail in the same organization. The same document, or the combination of the same telephone and e-mail on one existing client, is unequivocal and blocks creation. A match on only one contact channel is possible and requires review. Name, date of birth, address and text similarity cannot independently block creation. — **Reversibility:** costly — changing the identity match rules after records exist changes duplicate-review behavior and data-quality expectations.
- **D-04:** An unequivocal duplicate blocks creation and directs the user to the existing client. A possible, non-conclusive match requires explicit human review; the user may correct the draft or continue with a new client. No automatic merge, overwrite or inferred identity is permitted. — **Reversibility:** costly — relaxing the explicit review after records are created risks duplicate identities or unintended changes to existing data.

### Authorization and context
- **D-05:** Administradora, Profissional and Recepção may create, search and view administrative client data only inside their effective organization and authorized unit scope. Clinical and financial information stay outside this phase and require their own later permission boundaries. — **Reversibility:** one-way — client data is the first persistent organization-owned resource, so weakening scope enforcement later would require data and authorization remediation.
- **D-06:** The effective organization, accessible unit scope and permissions are derived only by the API from the authenticated identity. The browser never supplies tenant or authority values.

### Phase sequence
- **D-07:** Contextual registration from Agenda is implemented with the authoritative Agenda in Phase 3. It must preserve the booking draft and create client plus occurrence only on final confirmation; Phase 2 must not introduce a fake Agenda solely to demonstrate this behavior.
- **D-08:** A client has one administrative identity per organization, but is linked explicitly to each unit where it is used. Quick registration creates the link only for the current authorized unit; visibility in another unit requires a later explicit association. — **Reversibility:** one-way — changing unit association after client data is in use requires a tenancy and authorization migration.

### Privacy by default
- **D-09:** The stored document remains available for authorized administrative work, but the client workspace displays CPF/RG masked by default. An explicit, accessible reveal action is required to see the full value. — **Reversibility:** costly — changing default exposure later would alter the privacy expectation of an already-used client workspace.

### the agent's Discretion
- Choose the minimal clear navigation and search presentation consistent with the current Web shell, provided registration remains easy to find and the client workspace opens immediately after a successful quick registration.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Product scope and operational rules
- `.planning/PROJECT.md` — V1 purpose, pilot constraints and vertical-slice delivery direction.
- `.planning/REQUIREMENTS.md` — CLIENT-01 through CLIENT-03 and their phase mapping; CLIENT-02 sequencing is refined by D-07 in this context.
- `.planning/ROADMAP.md` §Phase 2 — approved phase goal and success criteria.
- `docs/product/core-flows.md` §§Shared patient identity and registration; Contextual registration from Agenda — shared identity and deferred coupled-confirmation rule.
- `docs/product/operational-flows.md` §0.1 — exact quick-registration fields, document behavior, duplicate semantics and draft rule.
- `docs/product/interface-architecture.md` — navigation, progressive disclosure and authorized workspace composition.

### Architecture, security and privacy
- `docs/architecture/technical-foundations.md` §§Modular application shape; Multi-tenancy and authorization; Identity and account lifecycle — API authority and effective access context.
- `docs/design/design-principles.md` — accessible, low-friction operational interface direction.
- `docs/privacy/privacy-decisions.md` — existing engineering-oriented privacy constraints and project privacy-review boundary.
- `AGENTS.md` — repository-wide product invariants, access rules and scope restraints.

### Existing implementation references
- `.planning/phases/01-secure-foundation/01-CONTEXT.md` — locked foundation decisions to preserve.
- `.planning/codebase/ARCHITECTURE.md` — prototype/reference separation and relevant client-rule helpers.
- `.planning/codebase/CONVENTIONS.md` — testable rule extraction and interface conventions.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `movune-dashboard/app/client-registration.mjs`, `client-list.mjs` and adjacent tests — behavioral reference for the prototype only; not a persistence or authorization implementation.
- `movune-app/src/session/session-provider.tsx` and protected-router pattern — existing authenticated Web boundary for the new client surfaces.
- `movune-api-activation-work/src/modules/access` and identity context — server-derived access context to be reused rather than recreated by the clients module.

### Established Patterns
- The API owns OpenAPI 3.1, generated typed client publication, persistence, authorization and auditability.
- The Web consumes the pinned generated client, keeps interaction state locally and uses Portuguese, semantic controls and visible focus.
- Rules that determine state transitions are isolated and covered by deterministic tests before interface integration.

### Integration Points
- A new API clients module, schema migration and canonical OpenAPI operations are required before the Web can persist a client.
- The Web needs protected client list, quick-registration and client-data routes integrated with the existing authenticated shell.
- Agenda integration is deliberately deferred to Phase 3.

</code_context>

<specifics>
## Specific Ideas

- The first real operator is one clinic professional; the interaction must be understandable with minimal steps while the API already preserves multi-organization and multi-unit boundaries.
- Do not display unavailable future areas merely to make the client workspace look complete.

</specifics>

<deferred>
## Deferred Ideas

- Optional date of birth, gender and structured address — follow the completed quick-registration flow.
- Contextual client registration coupled to Agenda confirmation — Phase 3, with an authoritative booking draft.
- Client clinical, appointment and financial contexts — their respective operational phases; do not simulate them now.

</deferred>

---

*Phase: 02-clients-and-context*
*Context gathered: 2026-11-13*
