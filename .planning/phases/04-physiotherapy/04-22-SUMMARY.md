---
phase: 04-physiotherapy
plan: '22'
status: complete
completed: 2026-12-08
commits: [0366a3a]
---

# Phase 04 Plan 22 — Linearized PDF admission

The signed-PDF reader now accepts only bounded, structurally validated Annex F linearized bases: classic xref tables and supported xref streams, optionally followed by ordinary backward-linked incremental revisions.

## Verified controls

- Linearized `/Linearized`, `/L`, `/O`, `/E`, `/N`, `/T` and `/H` fields are typed and bounded.
- The first-page xref may point forward only to the validated main xref of the same base revision; ordinary forward or cyclic `/Prev` remains denied.
- Classic and xref-stream bases, plus a later ordinary incremental revision, preserve the existing indexed object, decode and byte budgets.
- Malformed section pairs, false bounds, unsupported codecs/predictors, invalid roots and oversized/truncated input return the existing invalid-PDF result before storage, attempts or clinical state changes.

## Observed verification

`pnpm test -- physiotherapy-pdf-structure physiotherapy-storage physiotherapy-http physiotherapy-contract` passed with 303 focused tests. The API typecheck and build also passed. All fixtures used synthetic PDF data and isolated storage.
