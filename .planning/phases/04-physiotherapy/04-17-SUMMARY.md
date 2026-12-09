---
phase: 04-physiotherapy
plan: '17'
status: complete
completed: 2026-12-08
commits: [bb28c9c]
---

# Phase 04 Plan 17 — Integrated browser gate and durable App promotion

The protected CORS/proxy integration gate and the corrected API gate completed with synthetic, loopback-only data. The verified cumulative App source from 04-16 and 04-18 is now promoted on the durable App branch with the published API client pin.

## Published-client provenance

- Package: `@leonardoblauth/movune-api-client@0.1.11-physiotherapy.0`.
- API release commit/tree: `2064ca931efd310caa08b8776ed3d8ea513c1b8b` / `595774e477a81f05fd57140423078a17c8bbeddc`.
- Registry SRI: `sha512-F/Q5hmFFmcXVqOiBN6TSWgwcgMHbOHJxIa9cCTyGwUEHMbxLXJlINiLeVCuah/dAhsQkTmktVzPYeAgDsHIlKQ==`.
- The raw registry and local `.tgz` gzip bytes differ, but their decompressed TAR payloads and entries match. The approved canonical content evidence is therefore the registry SRI plus the decompressed TAR SHA-256 recorded in [04-15-RELEASE.json](./04-15-RELEASE.json).

## Durable promotion

- Durable App base: `agent-phase4-physiotherapy-app` at `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e` / tree `cc03d58c353c001e1f599f1d810bb5f3367b3c0f`.
- Promoted commit: `bb28c9c` (`feat(physiotherapy): promote protected workspace safeguards`).
- All 20 paths from the 04-18 execution manifest match their approved LF/Git-canonical SHA-256 values. The Windows checkout uses `core.autocrlf=true`; physical CRLF bytes are intentionally not used as the source identity.
- The package manifest, lockfile and pnpm minimum-release-age exception pin the published 0.1.11 client and its registry SRI. No local file/package override remains.

## Observed verification

| Check | Result |
|---|---|
| 04-17 integrated browser | 8 synthetic CORS/proxy cases passed with clean teardown, as recorded in `04-VALIDATION.md`. |
| 04-23 corrected API/browser gate | 303 focused tests, 436 full API tests and 8 Playwright cases passed, as recorded in [04-23-SUMMARY.md](./04-23-SUMMARY.md). |
| Frozen App install | Passed with `@leonardoblauth/movune-api-client@0.1.11-physiotherapy.0` installed. |
| Vite proxy regression | 9 Node tests passed. |
| Agenda, Clients and Physiotherapy regressions | 146 Playwright tests passed. |
| Typecheck and production build | Passed; the pre-existing Vite chunk-size warning remains. |

## Boundaries retained

All test data and integration providers were synthetic and loopback-only. The separately documented clinical, privacy, accessibility and operational manual-review boundaries remain outside this automated gate.
