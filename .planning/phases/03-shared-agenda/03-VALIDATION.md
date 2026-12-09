---
phase: "03"
slug: "shared-agenda"
status: draft
nyquist_compliant: false
wave_0_complete: false
created: "2026-11-15"
---

# Phase 03 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | API: Vitest with disposable PostgreSQL/Testcontainers; Web: Playwright with TypeScript checks |
| **Config file** | `../movune-api/package.json`, `../movune-app/package.json` |
| **Quick run command** | `pnpm --dir ../movune-api test -- agenda` / `pnpm --dir ../movune-app test -- agenda` |
| **Full suite command** | API and Web frozen install, tests, disposable migration, generated-client check, typecheck and build |
| **Estimated runtime** | ~180 seconds with a warm Docker image cache |

## Sampling Rate

- **After every API task commit:** Run the focused API Agenda tests; a non-zero exit or zero matching tests is a failure.
- **After every Web task commit:** Run the focused Playwright Agenda tests; a non-zero exit or a missing expected visible state is a failure.
- **After every migration/API-contract wave:** Run `pnpm --dir ../movune-api run db:migrate:test`, `pnpm --dir ../movune-api run api-client:check` and API typecheck.
- **Before `$gsd-verify-work`:** Run frozen installs, complete API and Web suites, migration test, client check, typecheck and builds.
- **Max feedback latency:** 180 seconds.

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 03-01-01 | 01 | 1 | AGENDA-03 | T-03-01 | The human checkpoint selects and records one server-owned collective-capacity invariant with a simultaneous-write proof, without participant reservations. | Decision checkpoint + source assertion | `rg -n "capacity|collective|participant|waiting" .planning/phases/03-shared-agenda/03-RESEARCH.md .planning/phases/03-shared-agenda/03-PATTERNS.md` | ✅ | ⬜ pending |
| 03-01-02 | 01 | 1 | AGENDA-01, AGENDA-02, AGENDA-03 | T-03-02 | Unit-scoped constrained occurrence writes reject simultaneous professional, room, resource or capacity conflicts through the API/database. | API integration | `pnpm --dir ../movune-api test -- agenda` | ❌ Wave 0 | ⬜ pending |
| 03-02-01 | 02 | 2 | AGENDA-04 | T-03-03 | Preview and final finite recurrence confirmation are all-or-nothing and retain weekday-specific times. | API integration | `pnpm --dir ../movune-api test -- agenda-recurrence agenda-contract` | ❌ Wave 0 | ⬜ pending |
| 03-02-02 | 02 | 2 | AGENDA-02, AGENDA-04 | T-03-04 | Explicit recurrence scopes preserve past occurrences; a failed reschedule retains the original occurrence identity and interval. | API HTTP/integration | `pnpm --dir ../movune-api test -- agenda-http agenda-recurrence` | ❌ Wave 0 | ⬜ pending |
| 03-03-01 | 03 | 3 | CLIENT-02 | T-03-05 | Duplicate recheck, client/unit link and occurrence commit together; a conflict or duplicate failure creates neither record. | API integration | `pnpm --dir ../movune-api test -- agenda-joint-confirmation clients` | ❌ Wave 0 | ⬜ pending |
| 03-03-02 | 03 | 3 | AGENDA-05 | T-03-06 | Cancellation releases active availability and keeps authorized history without deletion or specialty consequence. | API HTTP/integration | `pnpm --dir ../movune-api test -- agenda-http agenda-contract` | ❌ Wave 0 | ⬜ pending |
| 03-03-03 | 03 | 3 | AGENDA-01, AGENDA-02, AGENDA-03, AGENDA-04, AGENDA-05, CLIENT-02 | T-03-07 | Disposable migration, generated contract and full API suite protect every delivered Agenda invariant. | API safety gate | `pnpm --dir ../movune-api test && pnpm --dir ../movune-api run db:migrate:test && pnpm --dir ../movune-api run api-client:check && pnpm --dir ../movune-api run typecheck && pnpm --dir ../movune-api run build` | ❌ Wave 0 | ⬜ pending |
| 03-04-02 | 04 | 4 | AGENDA-01 | T-03-09 | Protected Week/Day navigation and unit-scoped filters consume only the generated client. | Playwright | `pnpm --dir ../movune-app test -- agenda` | ❌ Wave 0 | ⬜ pending |
| 03-04-03 | 04 | 4 | CLIENT-02, AGENDA-02, AGENDA-04, AGENDA-05 | T-03-10 | The Web retains booking/client drafts, exposes explicit recurrence/cancellation scopes and shows authorized history without specialty controls. | Playwright | `pnpm --dir ../movune-app test -- agenda` | ❌ Wave 0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

## Wave 0 Requirements

- [ ] API contract, migration, HTTP and simultaneous-write Agenda test coverage using only synthetic users, clients and resources.
- [ ] API test helpers proving no cross-organization/unit result, no sensitive client document/contact value in Agenda/audit response and no partial write after an expected conflict.
- [ ] Playwright Agenda fixtures for Week/Day, filters, preserved draft, contextual registration, conflict feedback, recurrence scope and cancellation history.
- [ ] Canonical OpenAPI schemas and generated client types for Agenda operations before Web integration.

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Responsive temporal density and keyboard usability across the supported Agenda surfaces | AGENDA-01, AGENDA-02 | Screen-reader clarity, enlarged text and touch ergonomics need human assessment beyond synthetic browser assertions. | Verify Week/Day, filter controls, booking flow, conflict text and occurrence history with keyboard-only, enlarged text and narrow viewport. |
| Cancellation/history copy distinguishes released availability from specialty consequence | AGENDA-05 | The wording must be operationally unambiguous to the clinic. | Review a cancelled occurrence detail with an authorized operator and confirm it does not imply consumption, replacement or payment. |

## Validation Sign-Off

- [ ] All tasks have `<automated>` verification or Wave 0 dependencies.
- [ ] Sampling continuity: no 3 consecutive tasks without automated verification.
- [ ] Wave 0 covers every missing Agenda/contract/Playwright reference.
- [ ] No watch-mode flags are used.
- [ ] Feedback latency is at most 180 seconds.
- [ ] `nyquist_compliant: true` is set in frontmatter after the plan validates its Wave 0 coverage.

**Approval:** pending
