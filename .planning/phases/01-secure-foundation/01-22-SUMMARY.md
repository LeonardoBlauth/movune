# Plan 01-22 summary — Web consumption of immutable API client

**Completed:** 2026-11-10  
**Web branch:** `feature/secure-foundation-app`  
**Web feature head:** `dbebec3`

## Branch receipt

- Web `origin/master` remains the recorded G-01 baseline:
  `9e3dc03aff8195a62c04ca80feb55b81adf36d61`.
- Web `origin/dev` is
  `9e3dc03aff8195a62c04ca80feb55b81adf36d61`.
- The feature branch remains based on that Web `origin/dev`; no rebase was
  needed because the Web development branch had not advanced.
- The API reviewed `dev` commit is consumed through its immutable package
  release, not as a Git base across repositories.

## Implemented consumer boundary

- The app pins `@leonardoblauth/movune-api-client` to exact version `0.1.0`.
- `src/api/foundation-client.ts` calls the released typed client for
  `GET /foundation/status`; no DTO is copied into the Web repository.
- The accessible foundation control reports typed readiness or a recoverable
  unavailable state.
- Browser regression now covers the API-ready result, the unavailable result,
  and keyboard activation. CI runs the complete browser suite with only
  `packages: read` access.

## Verification

- `pnpm --dir ../movune-app test` passed: 3 browser tests.
- `pnpm --dir ../movune-app install --frozen-lockfile` passed.
- `pnpm --dir ../movune-app run typecheck` passed.
- `pnpm --dir ../movune-app run build` passed.
- `git diff --check` passed before the local feature commit.

**Verification status: passed**

No branch was pushed, no pull request was opened, no release was published and
no `master` branch changed.

## Owner-approved review receipt

- Pull request: https://github.com/LeonardoBlauth/movune-app/pull/1
- Base branch: `dev`
- Head branch: `feature/secure-foundation-app`
- Published head SHA: `dbebec3b6840f2d9d19a4be6af0fd616d6433b80`
- Observed Web `origin/master` before publication:
  `9e3dc03aff8195a62c04ca80feb55b81adf36d61`.

At creation, the pull request was open for review. No tag, package publication,
infrastructure operation, or `master` mutation occurred.

## Integration receipt

- PR #1 was merged by squash into `dev`.
- Integration commit: `5fa67a98d7df816bffc1a4b74834e571ec894b97`.
- Observed Web `origin/dev` after the merge:
  `5fa67a98d7df816bffc1a4b74834e571ec894b97`.
- Observed Web `origin/master` after the merge:
  `9e3dc03aff8195a62c04ca80feb55b81adf36d61`.

The GitHub PR state is `MERGED`, its base is `dev`, and the integration commit
is an ancestor of `origin/dev`. It is not an ancestor of `origin/master`.
