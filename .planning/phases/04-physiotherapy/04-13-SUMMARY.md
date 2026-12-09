---
phase: 04-physiotherapy
plan: '13'
subsystem: private physiotherapy attachments
tags: [physiotherapy, pdf, xref, s3, tdd]
requires:
  - phase: 04-09
    provides: Authorized private PDF upload, scoped storage and temporary read access
  - phase: 04-12
    provides: Verified API worktree for the next gap-closure plan
provides:
  - Bounded structural PDF admission on both signed-anamnesis upload routes
  - Synthetic regression fixtures for classic, stream-based, hybrid and incremental cross-reference formats
affects: [04-14, 04-15, 04-17]
actuals:
  tokens: 13974
  tasks: 2
  commits: 4
tech-stack:
  added: []
  patterns: [Byte-level PDF framing, Bounded structural Flate decode with node:zlib, Real HTTP tests with disposable PostgreSQL and isolated storage]
key-files:
  created:
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy-pdf-structure.ts
    - ../movune-api-phase3/test/physiotherapy-pdf-structure.test.ts
    - ../movune-api-phase3/test/support/synthetic-pdf.ts
  modified:
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.schema.ts
    - ../movune-api-phase3/src/modules/physiotherapy/physiotherapy.service.ts
    - ../movune-api-phase3/test/physiotherapy-http.integration.test.ts
key-decisions:
  - PDF admission verifies indexed object frames and decodes only the cross-reference streams and required object streams within cumulative budgets.
requirements-completed: [PHYSIO-04]
coverage:
  - id: D1
    description: Authorized signed PDF uploads accept supported document indexes and reject malformed bytes before creating an attempt or writing to storage.
    requirement: PHYSIO-04
    verification:
      - kind: integration
        ref: pnpm test -- physiotherapy-http physiotherapy-contract
        status: pass
      - kind: integration
        ref: pnpm test -- physiotherapy-pdf-structure physiotherapy-storage physiotherapy-http physiotherapy-contract
        status: pass
    human_judgment: false
duration: 15min
completed: 2026-11-20
status: complete
---

# Phase 04 Plan 13 — Structural admission for private signed PDFs

**Both signed-anamnesis upload routes check PDF framing and resolve the indexed document catalog after clinical authorization and before hashing, reserving an attempt or calling private storage.**

## Execution worktrees

Preflight confirmed both repositories, clean topic worktrees, the recorded Phase 3 and Phase 4 ancestors, Node 24.20.0, pnpm 11.24.0, Docker Engine 29.9.3, an available loopback port and the installed Playwright headless Chromium. Integration tests used disposable migrated PostgreSQL, synthetic identities and isolated storage.

| Repository | Worktree | Branch | Phase 3 ancestor | Phase 4 ancestor | Starting head | Verified head |
|---|---|---|---|---|---|---|
| API | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-api-phase3` | `agent-phase4-physiotherapy-api` | `ee6c9a5` | `55d908744669562f3bd06828492fb2b519632b2d` | `9ab0b505a64b7c31b1807f7a12286e1d3b583117` | `156609c1675b4c068edfd4ec2b057483610d1892` |
| App | `C:/Users/Leo/Desktop/Leo/Personal/Projects/movune-all/movune-app-phase3` | `agent-phase4-physiotherapy-app` | `f094f1e` | `97feaa7f4c5a0fe1a81f9ae6b4eead6ad45257ea` | `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e` | `7b7bf67b3d396f29bb35bb7536d3de1fbf0e881e` |

## Task commits

| Task | RED | GREEN |
|---|---|---|
| 1. Enforce classic PDF structure through both upload routes | `1f53692` | `b0e6365` |
| 2. Verify cross-reference streams, revisions and structural budgets | `a799480` | `156609c` |

## Verification

| Check | Observed result |
|---|---|
| `pnpm test -- physiotherapy-http physiotherapy-contract` | Task 1 RED reproduced six malformed uploads returning 200 on the existing record attachment route, with 107 tests passing. GREEN and the committed tracer rerun each passed all 113 tests. |
| `pnpm test -- physiotherapy-pdf-structure physiotherapy-storage physiotherapy-http physiotherapy-contract` | Task 2 RED observed seven unsupported valid PDF variants and rejected real external signed creation, with 149 tests passing. GREEN passed all 158 tests. |
| `pnpm test -- baseline-pdf-admission -t rejects` | A temporary copy of the 27 independent rejection cases failed against the original header-only validator from `9ab0b50`. The committed suite passed all 27 against the structural validator. |
| `pnpm test` | 289 tests passed across 61 files. |
| `pnpm typecheck`, `pnpm build`, `pnpm api-client:check`, `git diff --check 9ab0b50..HEAD` | Passed on the final API commit. Package manifest, dependency lock, OpenAPI and generated types matched the starting commit. |

## Admission and privacy

- Fixtures cover classic cross-reference tables, unfiltered cross-reference streams, Flate streams with and without an 8-bit PNG predictor, sparse indexes, indexed indirect stream length, compressed catalog objects, hybrid updates and backward incremental revisions. The terminal offsets, fixed-width entries, ordered Index ranges and effective catalog references are verified using the file's byte positions. [PDF 32000-1, §§7.3.8 and 7.5.4–7.5.8](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/PDF32000_2008.pdf)
- Structural work is capped at 10,000,000 decoded bytes, 100,000 examined entries and 64 cross-reference sections. The parser also bounds compressed input, syntax bytes, parsed values and nesting. The supported structural stream encodings are unfiltered and Flate. Malformed or unsupported structures receive the existing typed 422. [Node.js zlib options](https://nodejs.org/docs/latest-v24.x/api/zlib.html)
- The exact-boundary fixture uses opaque padding inside a document stream. The real attachment endpoint accepted 10,000,000 bytes and rejected 10,000,001 with typed 413 before reserving an attempt or calling storage. Both upload modes rejected malformed Index, decoded length and Root inputs with typed 422 and zero attempts, associations, successful audits or storage writes. Rejected external creation left the client without an anamnesis.
- HTTP and storage tests verified authorization, the existing metadata-only denial audit, scoped private writes, signed HTTPS read issuance after a successful audit and the 300-second expiration. The validator skips ordinary stream payloads using their indexed byte boundaries. PDF conformance, signature authenticity and malware handling remain separate from structural admission.

## Deviations from plan

- **Task 2, Rule 1.** A correctly indexed file with a damaged ordinary stream closing marker initially passed because the offsets and catalog still resolved. A directed test reproduced the acceptance. The final validator checks indexed object frames and skips ordinary stream payloads without decoding them. The regression passed in `156609c`.

## Remaining gate

Plan 04-14 continues the singleton anamnesis gap. Plan 04-17 covers the integrated Chromium upload with real API validation. PHYSIO-04 remains pending aggregate phase sign-off, and live AWS evidence requires a separately authorized environment.

## Self-Check: PASSED

All six API paths and all four task commits were confirmed. The API worktree was clean and the committed diff passed the whitespace check.
