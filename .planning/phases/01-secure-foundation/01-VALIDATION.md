---
phase: "01"
slug: "secure-foundation"
status: draft
nyquist_compliant: false
wave_0_complete: false
created: "2026-11-09"
---

# Phase 01 — Validation Strategy

All accounts, organizations, records, databases and inboxes used below are synthetic. AWS and `sa-east-1` are resolved by D-07; G-01 records configuration prerequisites before provisioning and is not a provider or region decision.

| Plan / task | Wave | Requirement | Automated command | Expected evidence |
|---|---:|---|---|---|
| 01-01-01 | 1 | FOUND-01 | `powershell -NoProfile -Command "$a='docs/architecture/adr/0001-foundation-platform.md'; if(-not(Test-Path $a)){throw 'ADR missing'}; $l=Get-Content $a; if(@($l|?{$_.Trim() -eq '| Role | Allowed actions | Denied actions |'}).Count -ne 1){throw 'header'}; function r($x){$m=@($l|?{$c=@($_.Trim().Trim('|').Split('|')|%{$_.Trim()});$c.Count -eq 3 -and $c[0] -eq $x});if($m.Count-ne 1){throw $x};@($m[0].Trim().Trim('|').Split('|')|%{$_.Trim()})}; function a($x){@($x.Split(',')|%{$_.Trim()}|?{$_ -and $_ -ne '—'})}; foreach($x in @('Profissional','Recepção')){$z=r $x;if(@(Compare-Object @('identity.session.self') (a $z[1])).Count){throw $x};foreach($p in @('foundation.invitation.manage','foundation.audit.read')){if((a $z[2])-notcontains$p){throw $p}}}"` | Criteria-grounded React + Vite/Fastify decision, AWS readiness, required Cognito contract and structural D-04 proof: Profissional and Recepção allow only self-session action and deny both foundation actions |
| 01-01-02 | 1 | FOUND-01 | `powershell -NoProfile -Command "$a='docs/architecture/adr/0001-foundation-platform.md'; if(-not(Test-Path $a)){throw 'ADR missing'}; $t=Get-Content -Raw $a; @('fastify','@aws-sdk/client-cognito-identity-provider','react','vite','@playwright/test')|%{if($t -notmatch ([regex]::Escape($_)+'.*(npmjs\\.com|github\\.com).*(approved|version).*(reviewer).*(date)')){throw $_}}"` | Reviewed official package ledger with exact pins, source, reviewer and date |
| 01-01-03 | 1 | FOUND-01 | `powershell -NoProfile -Command "$e='.env.example'; if(-not(Test-Path $e)){throw 'env missing'}; $t=Get-Content -Raw $e; if($t -match '(?im)^\\s*(AWS_|VITE_|[A-Z0-9_]*(SECRET|PASSWORD|TOKEN))'){throw 'exposed name'}; if([regex]::IsMatch($t,'(?m)^\\s*[A-Z0-9_]+=(.+)$')){throw 'value'}"` | Server-only configuration names without exposed values or browser/AWS credentials |
| 01-11-01 | 2 | FOUND-01 | `pnpm install --frozen-lockfile && pnpm --filter @movune/contracts typecheck` | Reviewed manifests, lockfile and root script forwarding |
| 01-11-02 | 2 | FOUND-01 | `pnpm test:api -- toolchain` | Disposable synthetic PostgreSQL harness and API runner |
| 01-13-01 | 3 | FOUND-01 | `pnpm --filter @movune/web build` | Local React + Vite package with HTML/module entry |
| 01-13-02 | 3 | FOUND-01 | `pnpm --filter @movune/web test -- toolchain` | Local source mount and Playwright runner |
| 01-13-03 | 3 | FOUND-01 | `pnpm install --frozen-lockfile && pnpm test:web -- toolchain && pnpm lint && pnpm typecheck && pnpm build` | Root Web test and quality scripts |
| 01-02-01 | 4 | FOUND-01 | `pnpm test:api -- foundation && pnpm test:web -- foundation` | Routed synthetic Web→API→database tracer |
| 01-02-02 | 4 | FOUND-01 | `pnpm test:api -- foundation && pnpm typecheck` | Tested process entries and server-only config |
| 01-03-01 | 5 | ACCESS-01 | `powershell -NoProfile -Command "$a='docs/architecture/adr/0001-foundation-platform.md'; if(-not(Test-Path $a)){throw 'ADR missing'}; $t=Get-Content -Raw $a; @('organization','accessible unit','enabled module','permission','responsibility')|%{if($t.IndexOf($_,[StringComparison]::OrdinalIgnoreCase)-lt 0){throw $_}}; $l=Get-Content $a; if(@($l|?{$_.Trim() -eq '| Role | Allowed actions | Denied actions |'}).Count -ne 1){throw 'header'}; function r($x){$m=@($l|?{$c=@($_.Trim().Trim('|').Split('|')|%{$_.Trim()});$c.Count -eq 3 -and $c[0] -eq $x});if($m.Count-ne 1){throw $x};@($m[0].Trim().Trim('|').Split('|')|%{$_.Trim()})}; function a($x){@($x.Split(',')|%{$_.Trim()}|?{$_ -and $_ -ne '—'})}; foreach($x in @('Profissional','Recepção')){$z=r $x;if(@(Compare-Object @('identity.session.self') (a $z[1])).Count){throw $x};foreach($p in @('foundation.invitation.manage','foundation.audit.read')){if((a $z[2])-notcontains$p){throw $p}}}"` | Exact D-04 matrix and five-dimension migration contract with structural allowed/denied proof |
| 01-03-02 | 5 | AUTH-01, ACCESS-01, FOUND-01 | `pnpm test:api -- access-policy && pnpm db:migrate:test && pnpm typecheck` | Foundation migration, membership-bound invitations and delivery outbox without durable proof/provider payloads, plus RLS backstop |
| 01-12-01 | 6 | AUTH-01, AUTH-02 | `pnpm test:api -- cognito-adapter && pnpm test:api -- invitation-delivery` | Fakeable identity and invitation-delivery ports prove G-01 Cognito suppression plus a recipient/membership-bound synthetic delivery receipt with redacted outcomes |
| 01-12-02 | 6 | AUTH-01, AUTH-02, FOUND-01 | `pnpm test:api -- cognito-adapter && pnpm test:api -- invitation-delivery && pnpm test:api -- foundation && pnpm typecheck` | Server-only Cognito adapter, `MessageAction: SUPPRESS` command proof, injected synthetic inbox and production composition that never selects the fake transport |
| 01-04-01 | 7 | AUTH-01, ACCESS-01 | `pnpm test:api -- bootstrap && pnpm test:api -- invitations && pnpm test:api -- invitation-delivery` | Bootstrap, authorized invitation/resend, recipient and membership linkage, prior-link invalidation, recoverable delivery failure and negative cases |
| 01-04-02 | 7 | AUTH-01, FOUND-01 | `pnpm test:api -- bootstrap && pnpm test:api -- invitations && pnpm test:api -- invitation-delivery && pnpm typecheck` | Injected Cognito/delivery ports, post-commit invitation outbox, audit-safe delivery outcomes and no delivery secret in logs or API output |
| 01-05-01 | 8 | AUTH-01, AUTH-02 | `pnpm test:api -- identity` | Bound activation and generic recovery contracts |
| 01-05-02 | 8 | AUTH-01, AUTH-02 | `pnpm test:api -- identity && pnpm typecheck` | One-use activation and redacted audited recovery |
| 01-06-01 | 9 | AUTH-02, ACCESS-01 | `pnpm test:api -- sessions` | D-04 personal-session semantics and observable login throttle |
| 01-06-02 | 9 | AUTH-02 | `pnpm test:api -- sessions && pnpm test:api -- identity && pnpm typecheck` | Rotation, replay, revocation, cookie and login-rate-limit controls |
| 01-07-01 | 10 | ACCESS-01 | `pnpm test:api -- access` | Five independent API denials |
| 01-07-02 | 10 | ACCESS-01, ACCESS-02 | `pnpm test:api -- access && pnpm db:migrate:test && pnpm typecheck` | Immutable `/me/access` context |
| 01-08-01 | 11 | AUTH-02 | `pnpm test:web -- identity-routes` | Accessible login route and generic throttle presentation |
| 01-08-02 | 11 | AUTH-01, AUTH-02 | `pnpm test:web -- identity-routes && pnpm typecheck` | Activation/recovery routes without registration |
| 01-09-01 | 12 | ACCESS-02 | `pnpm test:web -- access` | API-derived context and conditional unit selector |
| 01-09-02 | 12 | AUTH-02, ACCESS-02 | `pnpm test:web -- access && pnpm typecheck` | Reachable redacted personal-session page |
| 01-10-01 | 13 | AUTH-01, AUTH-02 | `pnpm test:web -- security` | Browser storage/cookie/CORS/recovery/throttle proof |
| 01-10-02 | 13 | FOUND-01, AUTH-01, AUTH-02, ACCESS-02 | `pnpm test:api -- toolchain && pnpm test:api -- foundation && pnpm test:api -- cognito-adapter && pnpm test:api -- bootstrap && pnpm test:api -- invitations && pnpm test:api -- identity && pnpm test:api -- sessions && pnpm test:api -- access && pnpm test:web -- toolchain && pnpm test:web -- identity-routes && pnpm test:web -- access && pnpm test:web -- security && pnpm db:migrate:test && pnpm lint && pnpm typecheck && pnpm build && pnpm audit:deps && pnpm scan:secrets && powershell -NoProfile -Command "$w='.github/workflows/ci.yml'; if(-not(Test-Path $w)){throw 'workflow'}; $y=Get-Content -Raw $w; if($y-notmatch '(?ms)^\\s*-\\s*name:\\s*Install reviewed lockfile\\s*\\r?\\n\\s*run:\\s*pnpm install --frozen-lockfile\\s*$'){throw 'lockfile'}; $g=[regex]::Match($y,'(?ms)^\\s*-\\s*name:\\s*Run deterministic foundation gates\\s*\\r?\\n\\s*run:\\s*\\|\\s*\\r?\\n(.*?)(?=^\\s*-\\s*name:|\\z)'); if(-not $g.Success){throw 'gates'}; @('pnpm test:api -- toolchain','pnpm test:api -- foundation','pnpm test:api -- cognito-adapter','pnpm test:api -- bootstrap','pnpm test:api -- invitations','pnpm test:api -- identity','pnpm test:api -- sessions','pnpm test:api -- access','pnpm test:web -- toolchain','pnpm test:web -- identity-routes','pnpm test:web -- access','pnpm test:web -- security','pnpm db:migrate:test','pnpm lint','pnpm typecheck','pnpm build','pnpm audit:deps','pnpm scan:secrets')|%{if($g.Groups[1].Value-notmatch('(?m)^\\s*'+[regex]::Escape($_)+'\\s*$')){throw $_}}"` | Deterministic CI finish line with reviewed-lockfile and complete root-gate workflow proof |
| 01-10-03 | 13 | AUTH-01, FOUND-01 | `pnpm test:api -- invitation-delivery && powershell -NoProfile -Command "$workflow='.github/workflows/ci.yml'; if(-not(Test-Path -LiteralPath $workflow)){throw 'CI workflow missing'}; $yaml=Get-Content -Raw -LiteralPath $workflow; $gate=[regex]::Match($yaml,'(?ms)^\\s*-\\s*name:\\s*Run deterministic foundation gates\\s*\\r?\\n\\s*run:\\s*\\|\\s*\\r?\\n(.*?)(?=^\\s*-\\s*name:|\\z)'); if(-not $gate.Success){throw 'CI deterministic gate block missing'}; if($gate.Groups[1].Value-notmatch('(?m)^\\s*pnpm test:api -- invitation-delivery\\s*$')){throw 'CI invitation-delivery gate missing'}"` | CI executes the synthetic invitation-delivery regression gate without SES or AWS state |

## Human gates before installation or provisioning

1. G-01 configuration review: criteria-grounded React + Vite/Fastify decision; AWS account/IAM/network/encryption, RDS backup/PITR/restore ownership, retention/deletion, S3 private posture, SES sender/sandbox, CORS/cookie/CSRF and secret delivery; `AllowAdminCreateUserOnly`, client `PreventUserExistenceErrors`, API-only administration and `AdminCreateUser` with `MessageAction: SUPPRESS`. This creates no resource.
2. Package reviewer confirmation of the official registry/repository and exact pin for every installed package.

## Phase sign-off

- [ ] All listed commands have observed green evidence against synthetic infrastructure.
- [ ] G-01 content checks prove the framework decision, AWS/Cognito configuration controls and exact D-04 matrix before any installation or provisioning; it does not claim legal compliance.
- [ ] API tests cover first bootstrap, authorized post-bootstrap invite/resend, membership-bound synthetic delivery, old-link invalidation, recoverable delivery failure, activation, recovery, five-dimensional authorization and personal-session semantics.
- [ ] Session tests and browser security tests observe the configured login rate-limit behavior without account enumeration.
- [ ] Browser tests prove real routes, no credential storage and API-derived access UI.
- [ ] CI executes the Plan 10 final command or its constituent deterministic gates, including the separated API harness, complete Web runner and Cognito-adapter seams.
- [ ] Set `nyquist_compliant: true` only after evidence is observed.
