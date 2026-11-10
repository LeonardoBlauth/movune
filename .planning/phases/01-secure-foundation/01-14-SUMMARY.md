# Plan 01-14 summary — Canonical API contract

**Completed:** 2026-11-10  
**Branch:** `feature/secure-foundation-api-bootstrap`

## Delivered

- One local, canonical OpenAPI 3.1 source at `movune-api/openapi/openapi.yaml`.
- Deterministic generation and stale-output verification for committed client types.
- The browser-safe `@leonardoblauth/movune-api-client` release candidate at
  version `0.1.0`, configured only for GitHub Packages.
- One typed `openapi-fetch` client factory with caller-provided API base URL.

## Observed verification

- `pnpm run api-client:generate` succeeded.
- `pnpm run api-client:check` succeeded.
- The API root type check and the client-package build succeeded.
- A frozen-lockfile installation succeeded.
- `git diff --check` succeeded before the local commit.

**Commit:** `8affc45`  
**Verification: passed.**

No package was published, no remote schema was fetched and no server, cloud or
credential dependency was added to the client artifact.
