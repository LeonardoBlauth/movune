# Phase 2: Clients and context — research notes

**Date:** 2026-11-13  
**Scope:** Read-only planning evidence for the first persistent client resource.

## Observed baseline

- `movune-api` has organization, unit, membership, role, capability, effective-access, audit and identity-session foundations, but no clients module, client tables or client OpenAPI operations.
- The API resolves organization, accessible-unit IDs, capabilities, permissions and responsibilities from the authenticated subject; it fails closed for zero or ambiguous organization memberships.
- `movune-app` has protected React Router routes, a session provider that keeps the access token only in memory, and TanStack Query for server state. It currently depends on the generated private API client.
- The prototype contains useful deterministic reference rules for CPF validation, document/phone/e-mail normalization and list search, but its state is synthetic and cannot be reused as persistence or authorization.

## Recommended vertical slice

1. Add a server-authorized `clients` module and migration for an organization-owned client plus explicit client-unit association.
2. Define contract-first review and creation operations; the API repeats duplicate evaluation during the final creation transaction so the browser cannot bypass review.
3. Publish the reviewed generated client version from the API repository.
4. Add protected Web routes for client list, quick registration and administrative data, then pin the reviewed client version.

This creates a usable client flow without manufacturing Agenda, clinical or Finance behavior.

## Data and privacy assessment

The quick flow processes name, CPF/RG, telephone and e-mail. CPF/RG is a high-sensitivity identifier for operational handling even though it is not clinical data.

Required controls for the slice:

- collect only the approved quick-registration fields;
- normalize values server-side before duplicate matching;
- scope every read, review and write to the effective organization and requested authorized unit;
- keep a client identity organization-owned and create a unit association only after authorization succeeds;
- return only the minimum candidate data required for a same-scope duplicate review;
- display document values masked by default in the Web;
- avoid personal data in logs, metrics, audit metadata, browser storage, fixtures and error responses;
- use synthetic data only in tests;
- record allowlisted audit metadata for create, denied and duplicate-review outcomes, never raw document, phone or e-mail values.

Before production data, the implementation needs an approved field-protection mechanism for raw document values. The plan uses an explicit encryption port and environment-provided development key for synthetic local execution; a production key-management and rotation design remains a deployment gate, not a claim of legal compliance.

This is a technical Privacy by Design and LGPD-readiness assessment for this slice, not legal advice, certification or a guarantee of regulatory compliance.

## Threat model

| Threat | Control and proof |
| --- | --- |
| Cross-organization client lookup or creation | API derives organization from the bearer subject; integration tests attempt cross-tenant reads and writes and receive no client data. |
| Access to a client from an unauthorized unit | Client-unit association plus accessible-unit check on list, review, create and detail operations; tests deny an unauthorized unit. |
| Browser bypasses possible-duplicate review | Creation re-evaluates duplicates inside the transaction and requires acknowledgement of the current review set. |
| Concurrent duplicate creation | Database uniqueness/fingerprint constraints plus transactional duplicate evaluation; integration test sends competing requests. |
| Personal data leaks through diagnostic surfaces | Allowlisted audit metadata, redaction tests, masked Web display and no client values in analytics/log assertions. |
| Guessing a client identifier | Object-level organization and unit checks run before detail data is returned; unknown/unauthorized IDs do not disclose existence. |
| Raw document exposure at rest | Encryption abstraction with test-only synthetic key; deployment cannot use a committed key. |

## Contract shape to validate during implementation

- `POST /clients/quick-registration/review` — non-persistent validation and duplicate outcome.
- `POST /clients` — creates client identity and current unit association after repeating the server-side review.
- `GET /clients` — authorized unit-scoped search/list with stable pagination.
- `GET /clients/{clientId}` — authorized administrative detail for the requested unit.

The exact OpenAPI object names and status/error codes are implementation details, but the contract must distinguish clear, blocked and review-required outcomes without sending authorization context from the browser.

## Risks and sequencing

- `CLIENT-02` currently maps to Phase 2 even though final joint confirmation requires the authoritative Agenda. The owner approved moving that delivery to Phase 3; roadmap and requirements traceability must be updated before execution.
- Existing identity context exposes unit IDs but not unit names. The client slice must either extend the generated context with authorized unit summaries or introduce a narrowly scoped authorized unit-read operation; it must not invent a browser authority value.
- A generated-client release is a cross-repository boundary. The API contract must be merged to `dev`, published as an immutable version, then explicitly pinned by the Web before the Web feature is integrated.

## Evidence to obtain during execution

- API migration and Testcontainers integration proof.
- Contract-generation and exact package-pin proof.
- API authorization, race and redaction regressions.
- Browser flows for quick registration, blocked duplicate, possible duplicate review, masked document, list search and keyboard-managed dialogs.
- Build, typecheck, frozen-install, dependency/secret scans and PR CI evidence in both repositories.
