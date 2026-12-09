# Phase 4: Physiotherapy - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-11-17
**Phase:** 04-physiotherapy
**Areas discussed:** Attendance and replacement, Plan eligibility, Clinical record safeguards, Daily care flow

---

## Attendance and replacement

| Option | Selected |
|---|---|
| Create a future appointment automatically | |
| Keep a pending replacement and offer explicit scheduling | ✓ |
| Allow any staff member to grant exceptions | |
| Restrict exceptions to professional/administrator with justification | ✓ |

**Notes:** Reception may record absence and real notice time. Corrections are bounded and historically preserved. One approved consumption path is enforced.

---

## Plan eligibility

| Option | Selected |
|---|---|
| Wait for complete Phase 6 offers | |
| Establish minimum Phase 4 eligibility facts | ✓ |
| Automatically offer an alternative when the limit is reached | |
| Block without automatic conversion or exception | ✓ |

**Notes:** Frequency is consequence-based in unit time; standalone care is explicit and server-authorized.

---

## Clinical record safeguards

| Option | Selected |
|---|---|
| System-only anamnesis | |
| System-completed or externally signed PDF | ✓ |
| Administrative access to clinical data | |
| Explicit clinical permission | ✓ |
| Overwrite saved clinical data | |
| Create justified addenda and retain originals | ✓ |

**Notes:** Pain uses dated 0–10 and anatomical snapshots; gender never determines anatomy.

---

## Daily care flow

| Option | Selected |
|---|---|
| Separate unrelated screens | |
| One contextual attendance surface | ✓ |
| Retroactive normal rescheduling | |
| Attendance/absence flow after start | ✓ |
| Automatically mark no-show | |
| Create a review-required attention | ✓ |

**Notes:** Progress may be completed later and never creates payment automatically.

---

## the agent's Discretion

- Minimal accessible layout and minimal eligibility schema/API surface consistent with the locked decisions.

## Deferred Ideas

- Offers/payment administration belongs to Phase 6.
- Pilates reservations and waiting-list work belongs to Phase 5.
