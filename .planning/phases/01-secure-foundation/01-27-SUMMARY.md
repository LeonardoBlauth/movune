# Plan 01-27 summary — deterministic toolchain preflight

**Completed:** 2026-11-10  
**Scope:** local toolchain verification only; no dependency resolution

## Observed receipt

| Tool | Approved | Observed | Result |
| --- | --- | --- | --- |
| Node | `v24.20.0` | `v24.20.0` | Match |
| Corepack | `0.35.0` | `0.35.0` | Match |
| pnpm | `11.24.0` | `11.24.0` | Match |
| Docker engine | `29.9.3` | `29.9.3` | Match |
| Testcontainers | `12.2.1` | Approved dependency baseline | Recorded |
| CI Node | `v24.20.0` | Matches local contract | Match |
| CI pnpm | `11.24.0` | Matches local contract | Match |

Docker responds through the `desktop-linux` Linux engine. No container was
started, no dependency was resolved and no AWS operation occurred.

**Verification: passed.**
