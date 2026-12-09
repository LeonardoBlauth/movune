# Phase 1: Secure foundation - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-11-09
**Phase:** 01-secure-foundation
**Areas discussed:** Initial access, initial roles, organization and unit context, technical foundation

---

## Initial access

| Option | Description | Selected |
|--------|-------------|----------|
| Organization-bound email activation | The initial user receives a temporary invitation link and sets their own password; there is no public sign-up. | ✓ |
| Public self-registration | Anyone could create an account directly in the product. | |

**User's choice:** Agreed with organization-bound activation.
**Notes:** Matches the documented acquisition and first-access model.

---

## Initial roles

| Option | Description | Selected |
|--------|-------------|----------|
| Three simple roles | Support Administradora, Profissional and Recepção from the beginning. | ✓ |
| Single operational role | Delay role distinctions until after the pilot. | |

**User's choice:** Agreed with the three-role model.
**Notes:** The pilot may activate only the roles it needs.

---

## Organization and unit context

| Option | Description | Selected |
|--------|-------------|----------|
| One unit initially, modeled from day one | Keep organization and unit as data/access boundaries; only reveal a selector when useful. | ✓ |
| Treat the pilot as permanently single-unit | Add unit boundaries later if the clinic grows. | |

**User's choice:** Agreed with first-class organization and unit context.
**Notes:** Avoids a later cross-tenant or cross-unit migration of operational data.

---

## Technical foundation

| Option | Description | Selected |
|--------|-------------|----------|
| Managed services with Movune-owned API | Use managed capabilities for operational infrastructure while the API owns rules and authorization. | ✓ |
| Extend the prototype directly | Add persistence and access controls around local prototype state. | |

**User's choice:** Agreed with managed services and an independent API.
**Notes:** The owner subsequently approved AWS as the V1 managed foundation: RDS PostgreSQL in `sa-east-1`, Cognito, S3 private storage and SES. Framework choices remain subject to the technical criteria.

---

## Managed-provider selection

| Option | Description | Selected |
|--------|-------------|----------|
| AWS foundation | Amazon RDS PostgreSQL in São Paulo, Cognito, S3 private storage and SES, with a Movune-owned API. | ✓ |
| Rejected managed-platform alternative | An earlier managed Auth/PostgreSQL/Storage recommendation. | |

**User's choice:** AWS; the earlier managed-platform alternative is explicitly rejected.
**Notes:** This changes the Phase 1 architecture selection only. It does not authorize provisioning, real data storage or a claim of privacy/legal compliance.

---

## the agent's Discretion

- Evaluate concrete frameworks and managed providers during Phase 1 research against the documented security, maintainability and operational criteria.

## Deferred Ideas

None.
