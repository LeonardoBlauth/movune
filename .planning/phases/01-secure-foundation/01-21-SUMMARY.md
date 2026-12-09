# Plan 01-21 summary — immutable API client publication

**Completed:** 2026-11-10  
**Package:** `@leonardoblauth/movune-api-client@0.1.0`

## Publication receipt

- Immutable tag: `api-client-v0.1.0`.
- Tag commit and reviewed `dev` commit:
  `2672e7b19ec272757b90fd644939629c7ef6271e`.
- API master baseline recorded in Plan 01 and observed after publication:
  `87585f6b00143fe14a47d6ddb9c505badfbf0ed5`.
- GitHub Actions publication run:
  https://github.com/LeonardoBlauth/movune-api/actions/runs/42850636480
- Registry receipt:
  https://github.com/users/LeonardoBlauth/packages/npm/movune-api-client/1537180982
- The package is private and linked to `LeonardoBlauth/movune-api`.

## Consumer boundary

- The owner configured `LeonardoBlauth/movune-app` with package-read access
  through the package settings after publication.
- No local-source fallback, Git URL dependency, floating version, committed
  credential, API master mutation, or AWS operation was introduced.

## Verification

- Fetched `origin/dev`, `origin/master`, and tags from the API repository.
- Confirmed the release tag matches the reviewed `dev` SHA byte-for-byte.
- Confirmed `origin/master` still matches the recorded API master baseline.
- Confirmed the release tag is an ancestor of `origin/dev`.
- `pnpm --dir ../movune-api run api-client:check` passed.

**Verification status: passed**
