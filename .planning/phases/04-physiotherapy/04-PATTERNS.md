# Phase 4: Physiotherapy - Pattern Map

**Mapped:** 2026-11-17  
**Files classified:** 22 likely new/modified files  
**Analogs found:** 20 / 22

This map reflects the integrated `movune-api` `dev` Agenda release and `movune-app` `dev` API-client pin (`0.1.8-agenda-scope.0`). All analogs below were verified as tracked in their respective repositories.

## File Classification

| New/Modified File | Role | Data Flow | Closest Analog | Match |
|---|---|---|---|---|
| `movune-api/drizzle/0013_physiotherapy.sql` | migration | CRUD / transactional | `drizzle/0012_agenda_web_contract.sql` | role-match |
| `movune-api/drizzle/0014_physiotherapy_clinical.sql` | separate clinical migration | append-only clinical and scoped document facts | `drizzle/0012_agenda_web_contract.sql` | role-match |
| `movune-api/src/db/schema.ts` | model | CRUD | `src/db/schema.ts` (sessions/audit) | role-match |
| `movune-api/src/modules/access/policy.ts` | policy | request-response | `src/modules/access/policy.ts` Agenda policy | exact extension |
| `movune-api/src/modules/physiotherapy/physiotherapy.schema.ts` | validation | request-response | `src/modules/agenda/agenda.schema.ts` | exact |
| `.../physiotherapy.service.ts` | service | request-response / transform | `src/modules/agenda/agenda.service.ts` | exact |
| `.../physiotherapy.repository.ts` | repository | transactional CRUD | `src/modules/agenda/agenda.repository.ts` | exact |
| `.../physiotherapy-document-storage.ts` | private S3 storage port and adapter | server upload and signed read issuance | `src/adapters/ses-invitation-delivery.ts` SDK injection; S3 is new | role-match |
| `.../physiotherapy.controller.ts` | controller | request-response | `src/modules/agenda/agenda.controller.ts` | exact |
| `.../physiotherapy.module.ts`, `physiotherapy.token.ts` | provider/module | request-response | `src/modules/agenda/agenda.module.ts`, `agenda.token.ts` | exact |
| `movune-api/src/app.module.ts` | module registration | request-response | Agenda registration | exact |
| `movune-api/openapi/openapi.yaml` | API contract | request-response | Agenda operations/schemas | exact |
| `movune-api/packages/api-client/{package.json,src/types.ts}` | generated client/release | transform | generated Agenda client | exact |
| `movune-api/test/physiotherapy-eligibility.test.ts` | unit/integration test | transactional | `test/agenda-joint-confirmation.integration.test.ts` | role-match |
| `movune-api/test/physiotherapy-http.integration.test.ts` | HTTP integration test | request-response | `test/agenda-http.integration.test.ts` | exact |
| `movune-api/test/physiotherapy-contract.test.mjs` | contract test | transform | `test/ai-scheduling-client-release.test.mjs` + API-client check | partial |
| `movune-app/package.json`, `pnpm-lock.yaml` | generated-client pin | package/release | current API client pin | exact |
| `movune-app/src/api/physiotherapy-client.ts` | generated-client adapter | request-response | `src/api/agenda-client.ts` | exact |
| `movune-app/src/physiotherapy/time-zone.ts` | utility | transform | `src/agenda/time-zone.ts` | exact reuse preferred |
| `movune-app/src/components/physiotherapy/physiotherapy-workspace.tsx` | protected UI | request-response | `src/components/agenda/agenda-workspace.tsx` | role-match |
| `.../attendance-panel.tsx`, `eligibility-panel.tsx` | protected component | request-response | `src/components/agenda/occurrence-history.tsx` | role-match |
| `.../clinical-record-panel.tsx`, `replacement-dialog.tsx` | protected component | request-response | `src/components/agenda/booking-dialog.tsx` | role-match |
| `movune-app/src/app.tsx` / route registration | route | request-response | existing protected Agenda route | role-match |
| `movune-app/test/physiotherapy.spec.ts` | Playwright E2E | request-response | `test/agenda.spec.ts` | exact |

## Pattern Assignments

### API module: controller, schema, service and module

**Copy structural shape from:** `movune-api/src/modules/agenda/agenda.controller.ts` lines 1-31 and 75-80.

```ts
@Controller("agenda") @UseGuards(AccessTokenGuard)
export class AgendaController {
  @Post("occurrences") async create(@Body() body: unknown, @Req() request: AuthenticatedFastifyRequest, @Res() reply: FastifyReply) {
    const input = parseAgendaCreate(body);
    if (!input) return reply.status(400).send({ error: "Agenda occurrence request is invalid." });
    const access = await this.access(request, input.unitId, "agenda.manage");
    const result = await this.service.createOccurrence({ organizationId: access.organizationId, actorSubject: request.identitySubject!, ...input });
    if (result.status === "created") return reply.status(201).send(result.occurrence);
    if (result.status === "conflict") throw new ConflictException("Agenda capacity is unavailable.");
    throw new ForbiddenException("Agenda resource is not available.");
  }
  private async access(request: AuthenticatedFastifyRequest, unitId: string | undefined, permission: "agenda.read" | "agenda.manage") {
    const resolved = await this.accessService.resolve(request.identitySubject!);
    if (!unitId || resolved.status !== "resolved" || !canPerformAgendaAction(resolved.access, { organizationId: resolved.access.organizationId, unitId, permission })) throw new ForbiddenException("Agenda access is not available.");
    return resolved.access;
  }
}
```

Apply this to every Physio endpoint: parse strict body/query first, resolve identity server-side, derive organization only from effective access, then call service with `actorSubject`. Add a Physio capability/permission policy; separate operational and clinical permissions so reception cannot reach clinical reads/writes. Do not accept browser-supplied organization, role, responsibility, permission, consequence, or clinical authority.

**Schema analog:** `movune-api/src/modules/agenda/agenda.schema.ts` lines 4-8 and 24-29.

```ts
const uuid = z.uuid();
const instant = z.iso.datetime({ offset: true }).transform((value) => new Date(value));
const create = z.object({ unitId: uuid, ... }).strict();
export function parseAgendaCreate(value: unknown) { const result = create.safeParse(value); return result.success ? result.data : null; }
```

Use `strict()` schemas for eligibility facts, attendance/notice, replacement request, clinical addendum/progress/pain and PDF metadata. Validate pain `0..10`; do not expose generic patch schemas for an append-only record.

**Service and injection analogs:** `agenda.service.ts` lines 50-86 and `agenda.module.ts` lines 1-13. Keep service as a narrow clocked orchestration seam and keep SQL/concurrency decisions in repository. Register only when the database URL and access verifier exist, following `src/app.module.ts` lines 74-79.

### API repository, schema and migration: transactional facts and immutable history

**Migration analog:** `movune-api/drizzle/0012_agenda_web_contract.sql` lines 1-16.

```sql
ALTER TABLE agenda_occurrences ADD COLUMN ...;
ALTER TABLE agenda_occurrences ADD CONSTRAINT ... FOREIGN KEY (...);
CREATE INDEX ... ON ... (organization_id, unit_id, ...)
  WHERE status = 'scheduled';
INSERT INTO movune_schema_migrations (version) VALUES ('0012_agenda_web_contract')
  ON CONFLICT (version) DO NOTHING;
```

Create additive operational tables in `0013_physiotherapy.sql` and separate additive clinical/document tables in `0014_physiotherapy_clinical.sql`. Use scoped immutable eligibility versions and stable chain identity, occurrence linkage, consumption/replacement facts and attendance history. D-20 reads the effective successor under the same organization/unit/client/modality and chain. Occurrence and replacement provenance retain the original version. Phase 6 owns offer writes. Every organization-sensitive FK/query carries organization/unit scope, and indexes match scoped occurrence and effective-time reads.

**Repository transaction, audit and error analog:** `movune-api/src/modules/agenda/agenda.repository.ts` lines 46-69.

```ts
const client = await pool.connect();
try {
  await client.query("BEGIN");
  const actor = await client.query(/* membership for organization + subject */);
  // SELECT required occurrence/eligibility rows FOR UPDATE, decide consequence once
  if (!actor.rows[0] || ...) { await client.query("ROLLBACK"); return { status: "unavailable" as const }; }
  await client.query("INSERT INTO ..._history ...");
  await client.query("INSERT INTO audit_events (...) VALUES (...)");
  await client.query("COMMIT");
  return { status: "created" as const, ... };
} catch (error: unknown) {
  await client.query("ROLLBACK");
  if (typeof error === "object" && error !== null && "code" in error && error.code === "23P01") return { status: "conflict" as const };
  throw error;
} finally { client.release(); await pool.end(); }
```

The Phase-4 decision transaction must load the Agenda occurrence scoped by organization/unit, lock applicable eligibility/replacement/consequence rows, calculate at most one consumption, write operational and audit history, then commit. This is where pending reservation, confirmed consumption, allowed cancellation release, replay/idempotency and late/no-show exception authorization belong. The occurrence remains Agenda-owned; Physio adds facts and links only.

**Append-only historical pattern:** `agenda.repository.ts` lines 60-62 writes both occurrence history and `audit_events` in the same transaction. Use new rows/addendum records for corrections, retaining prior text/value, actor, timestamp and reason—never SQL `UPDATE` that overwrites clinical content.

### Effective access, Agenda linkage and unit time zone

**Authorization policy analog:** `movune-api/src/modules/access/policy.ts` lines 47-64.

```ts
return access.organizationId === request.organizationId &&
  access.accessibleUnitIds.includes(request.unitId) &&
  access.enabledCapabilities.includes("core.agenda") &&
  access.grantedPermissions.includes(request.permission);
```

Implement equivalent `canPerformPhysiotherapyAction` checks. Clinical permissions additionally need the effective clinical grant, not administrative status alone. The repository must re-scope the linked `agenda_occurrences` row by the authorized organization and unit rather than trusting `occurrenceId`.

**Agenda temporal boundary:** `agenda.repository.ts` lines 104-118 rejects rescheduling when `startsAt <= now`; `agenda.controller.ts` lines 66-73 maps its typed result. Use an equivalent server-time occurrence boundary for the Phase-4 rule “normal reschedule only before start”; an end-time pending state becomes operational attention, never auto no-show.

**Web unit-zone analog:** `movune-app/src/agenda/time-zone.ts` lines 30-47 and 50-67.

```ts
const candidates = [...candidateOffsets]
  .map((offset) => new Date(localTimestamp - offset))
  .filter((candidate) => /* formats back to precisely requested local unit time */);
return candidates.length === 1 ? candidates[0]!.toISOString() : null;
```

Reuse this utility rather than converting dates with browser-local `Date` math. Time zone is sourced from authorized unit context/API facts; the browser may display it but cannot select an authoritative zone. Queries and mutations must retain the Agenda occurrence ID and unit ID, never reconstruct an appointment by a local time string.

### OpenAPI, generated client and release handoff

**Contract analog:** `movune-api/openapi/openapi.yaml` lines 448-515 and 550-648. It defines protected operations with `security: [{ bearerAuth: [] }]`, strict `additionalProperties: false`, explicit `201/400/401/403/409` outcomes, and operation-specific result schemas.

Use separately named Physio operations/schemas for eligibility, occurrence detail/actions, replacement drafts, attendance, clinical append/addendum, pain and the protected D-21 PDF upload and temporary-read response. Represent denied/exhausted/attention/replay/concurrency outcomes explicitly. Keep clinical/PDF content out of Agenda contracts.

**Generated-client discipline:** `scripts/generate-api-client.mjs` lines 5-24 and `scripts/check-api-client.mjs` lines 1-7 generate `packages/api-client/src/types.ts` solely from `openapi/openapi.yaml` and fail stale output. Bump `openapi.info.version` and `packages/api-client/package.json` together, regenerate, then pass `pnpm run api-client:check`.

**Publication gate:** `.github/workflows/publish-api-client.yml` lines 22-47 requires an `api-client-v*` tag matching package version and already merged into `dev`, then frozen install/check/build/publish. Phase ordering is: API implementation and contract -> generated client/version -> merge API to `dev` -> explicit authorized release tag/publication -> update Web's exact package pin/lockfile. No Web manual DTOs or dependency on unpublished API types.

### Web adapter and protected user interface

**Typed adapter analog:** `movune-app/src/api/agenda-client.ts` lines 1-22 and 30-50.

```ts
import { createMovuneApiClient, type components } from "@leonardoblauth/movune-api-client";
export type AgendaOccurrence = components["schemas"]["AgendaOccurrence"];
function client() { return createMovuneApiClient(apiOrigin, (input, init) => fetch(input, { ...init, credentials: "include" })); }
function headers(accessToken: string) { return { Authorization: `Bearer ${accessToken}` }; }
const { data, response } = await client().POST("/agenda/occurrences", { headers: headers(accessToken), body });
```

Create `physiotherapy-client.ts` in this shape. Re-export generated `components` types, strip only access token/route IDs locally, convert documented status responses to narrow UI errors, and fail missing data with a Portuguese safe message. Keep all business authority on API responses.

**Protected workspace/query pattern:** `agenda-workspace.tsx` lines 19-32 and 41-49.

```tsx
const { context, getAccessToken } = useSession();
const unitId = context?.accessibleUnitIds[0];
const physiotherapy = useQuery({ queryKey: ["physiotherapy", unitId, ...], enabled: Boolean(unitId), queryFn: () => load...({ accessToken: getAccessToken(), unitId: unitId!, ... }) });
if (!unitId) return <main>...unavailable...</main>;
// after a mutation: queryClient.invalidateQueries({ queryKey: ["physiotherapy", unitId] })
```

The Physio workspace is a contextual surface linked to Agenda; it must not infer eligibility, payment, attendance authority, unit or clinical access from editable fields. Show a clear pending/exhausted/attention/replacement state returned by the API. Preserve dialog draft and show `role="alert"` on errors; do not clear a clinical/addendum draft on a 409/forbidden response.

**Accessible irreversible-action dialog analog:** `occurrence-history.tsx` lines 6-14. It uses `useMutation`, explicit confirmation state, `role="dialog" aria-modal`, disabled confirmation until required scope is selected, and a mutation error that says persisted Agenda state remains unchanged. Copy that mechanics for absence/late exception/replacement/explicit consumption/addendum confirmation, with required justification and server result displayed.

### Tests

**API HTTP/transaction test analog:** `movune-api/test/agenda-http.integration.test.ts` lines 10-47 and 50-81, plus `test/agenda-joint-confirmation.integration.test.ts` lines 22-34 and 79-103. Use Testcontainers, apply the real migration, create scoped fixtures, inject a token verifier, assert HTTP outcome and direct persisted facts after commit/rollback. Required RED cases:

- pending reservation -> confirmed single consumption; repeated present/progress/pain does not create a second consumption;
- full frequency/exhausted credits blocks final schedule with no financial fallback;
- the actual Agenda single/contextual create, recurrence and pre-start reschedule enforce Physiotherapy policy on the same transaction; denied requests preserve the original slot, client linkage and history; pending at end becomes attention;
- cancellation/replacement changes only allowed scoped consequence and preserves prior history;
- D-20 active successor keeps a clinic/professional entitlement available with null expiry; absent renewal permits one calendar month from effective offer expiry and then denies even previously opened drafts;
- D-22 tracked standalone origin and server cancellation instant yield one entitlement through the same cancellation transition. It expires one calendar month from cancellation, with final confirmation denied at cutoff even for an open draft;
- a justified late absence/no-show does not grant a replacement by itself. An admin-only consumption reversal appends history and preserves the original movement inside the seven-calendar-day window;
- a registered client can have one authorized fixed initial anamnesis, filled/blank print data, optional Movune pain baseline or first-session timeline for an external PDF, and one primary progress per session;
- reception can record absence/notice but cannot grant exception or view/write clinical material;
- responsible professional/creator vs admin seven-day correction boundary; append-only addendum evidence;
- concurrent/replayed action commits one fact or rolls back all linked Physio writes.
- isolated fake storage proves the authorized signed-PDF lifecycle, and local AWS SDK doubles verify the actual adapter sends a private put and configures an exact 300-second signed GET.

**Web Playwright analog:** `movune-app/test/agenda.spec.ts` lines 7-27, 43-83 and 85-99. Route API calls, inspect outgoing request query/body to prove no `organizationId` authority claim, exercise accessible labels/dialogs, and assert retained draft plus rendered API error. Phase-4 tests must cover authorized unit/role UI, API-derived eligible vs blocked state, explicit replacement draft, clinical isolation from reception, unit-zone preserved Agenda linkage, and conflict/attention outcomes.

## Shared Patterns

### Request-to-fact data flow

`AccessTokenGuard` -> effective access resolution -> strict parser -> service clock/orchestration -> single DB transaction -> scoped Agenda occurrence/eligibility locks -> immutable domain/audit history -> typed OpenAPI result -> generated package -> exact Web pin -> React Query invalidation. The browser supplies only user input and identifiers subject to server scoping.

### Audit and privacy boundary

Follow Agenda's same-transaction `audit_events` write (`agenda.repository.ts` lines 61-62). Audit action, decision, actor, unit and opaque IDs. Keep clinical text, PDF bytes, tokens and object keys out of application audit/log payloads. Per D-18 and D-21, use the installed AWS SDK on the server with scoped opaque keys and private S3. Authorize and audit upload and five-minute read issuance; configured S3 object-level data events record actual access. Inject only synthetic, isolated storage from tests.

### Cross-module ownership

Agenda owns occurrence timing/capacity/status and invokes the required Physiotherapy policy on the existing write transaction. Physiotherapy owns eligibility, reservations, attendance, reversal and replacement consequences and links clinical facts to a registered client or occurrence according to record type. D-20 reads immutable offer eligibility; D-22 derives expiry from the standalone cancellation instant. Phase 6 owns offer creation, assignment, renewal and Finance. The Web uses generated operations from the released contract and links the protected client and Agenda contexts.

## Anti-Patterns to Avoid

- Do not treat `agenda_occurrences.status` alone as attendance, consumption, payment, or clinical record.
- Do not use naive appointment counts: calculate validity/frequency/credit/replacement consequence under row locks and unit-effective time.
- Do not add browser `organizationId`, role, permission, unit, time-zone, “late exception”, or `consume=true` fields as authority; strict schemas should reject excess claims.
- Do not overwrite clinical notes/pain/progress/anamnese; append addendum/history with actor/time/reason.
- Do not make an admin grant automatically clinical access, or let reception access clinical endpoints/data.
- Do not auto-create standalone treatment, payment, plan expansion, charge, exception, or no-show from scheduling/attendance.
- Do not publish or hand-code a stale client. Generate/check/version/release API client first, then exact-pin Web.
- Do not rely on browser-local time or re-create an occurrence from a displayed local date; retain unit zone and occurrence ID.
- Keep S3 private and signed GET limited to 300 seconds. Open the issued URL on an authorized action and exclude it from app persistence, logs and nonclinical results.

## No Direct Analog Found

| File / concern | Why | Planner direction |
|---|---|---|
| Clinical append-only/addendum model | Existing API has operational history, not clinical correction rules. | Use Agenda transaction/history mechanics plus Phase-4 decision matrix; test immutability directly. |
| Eligibility frequency/credit consequence engine | No Finance or specialty entitlement engine exists by design. | Keep Phase-4 facts minimal and server-authoritative; no catalog/payment assumptions. |
| S3 PDF access | Existing AWS adapters target Cognito and SES. | Reuse server injection and configuration patterns. Implement D-21 with AWS S3 SDK, a test-only fake, and audited temporary access. |

## Metadata

**Analog search scope:** `movune-api` Agenda/access/schema/OpenAPI/client workflow/tests and `movune-app` Agenda adapter/components/time-zone/Playwright.  
**Files scanned:** 20 tracked source, test, contract, migration and workflow files.  
**Pattern extraction date:** 2026-11-17.
