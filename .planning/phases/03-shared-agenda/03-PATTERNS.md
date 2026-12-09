# Phase 3: Shared Agenda - Pattern Map

**Mapped:** 2026-11-15  
**Files analyzed:** 15 planned API/Web files  
**Analogs found:** 13 / 15

> The Agenda branches below are tracked references on `origin/feature/shared-agenda-foundation-api` and `origin/feature/shared-agenda-web`. They are not integrated into `dev` and are not merge-ready Phase 3 completion. Reuse only their verified patterns, extending them for the locked recurrence, capacity, history and joint-confirmation requirements.

## File Classification

| New/Modified File | Role | Data flow | Closest analog | Match quality |
|---|---|---|---|---|
| `../movune-api/drizzle/0008_shared_agenda_foundation.sql` or successor | migration | transactional persistence | `origin/feature/shared-agenda-foundation-api:drizzle/0008_shared_agenda_foundation.sql` | partial — individual-only |
| `../movune-api/openapi/openapi.yaml` | contract | request-response | current `openapi/openapi.yaml` plus Agenda branch contract test | role match |
| `../movune-api/src/modules/agenda/agenda.schema.ts` | validator | request-response | `origin/feature/shared-agenda-foundation-api:src/modules/agenda/agenda.schema.ts` | partial |
| `../movune-api/src/modules/agenda/agenda.controller.ts` | controller | request-response | `src/modules/clients/clients.controller.ts`; Agenda branch controller | exact role |
| `../movune-api/src/modules/agenda/agenda.service.ts` | service | transactional CRUD | `src/modules/clients/clients.service.ts`; Agenda branch service | role match |
| `../movune-api/src/modules/agenda/agenda.repository.ts` | repository | transactional CRUD | `src/modules/clients/clients.repository.ts`; Agenda branch repository | exact role |
| `../movune-api/src/modules/agenda/agenda.module.ts` and `agenda.token.ts` | module/DI | request-response | `src/modules/clients/clients.module.ts` | exact role |
| `../movune-api/test/agenda-*.{test.ts,test.mjs}` | contract/integration test | HTTP + concurrent transaction | `origin/feature/shared-agenda-foundation-api:test/agenda-http.integration.test.ts` | partial — add recurrence/capacity/client joint write |
| `../movune-app/src/api/agenda-client.ts` | generated-client adapter | request-response | `src/api/clients-client.ts`; Agenda Web branch adapter | exact role |
| `../movune-app/src/agenda/time-zone.ts` and test | utility | transform | current `src/agenda/time-zone.ts` | exact |
| `../movune-app/src/components/agenda/agenda-workspace.tsx` | protected workspace | request-response | `src/components/clients/clients-workspace.tsx` | role match |
| `../movune-app/src/components/agenda/booking-dialog.tsx` | dialog/component | local draft + request-response | `src/components/clients/clients-workspace.tsx`; Agenda Web Playwright coverage | role match |
| `../movune-app/src/components/agenda/occurrence-history.tsx` | detail component | request-response | no close completed analog | none |
| `../movune-app/src/app-router.tsx` | route composition | request-response | current `src/app-router.tsx` | exact |
| `../movune-app/test/agenda.spec.ts` | browser test | request-response | `origin/feature/shared-agenda-web:test/agenda.spec.ts`; `test/clients.spec.ts` | exact test style |

## Pattern Assignments

### `../movune-api/src/modules/agenda/agenda.controller.ts` (controller, request-response)

**Primary analogs:**

- `../movune-api/src/modules/clients/clients.controller.ts` — current integrated controller/access pattern.
- `../movune-api` `origin/feature/shared-agenda-foundation-api:src/modules/agenda/agenda.controller.ts` — Agenda route shape only.

**Guard, DI and validation pattern** (`clients.controller.ts:1-24`):

```ts
@Controller("clients")
@UseGuards(AccessTokenGuard)
export class ClientsController {
  constructor(
    @Inject(CLIENTS_SERVICE) private readonly service: ClientsService,
    @Inject(EFFECTIVE_ACCESS_SERVICE) private readonly accessService: EffectiveAccessService,
  ) {}

  @Post("quick-registration/review")
  async review(@Body() body: unknown, @Req() request: AuthenticatedFastifyRequest, @Res() reply: FastifyReply) {
    const input = parseQuickClientRegistration(body);
    if (!input) return reply.status(400).send({ error: "Client registration request is invalid." });
    const access = await this.requireUnitAccess(request, input.unitId, "clients.manage");
```

**Agenda access helper pattern** (Agenda branch `agenda.controller.ts:102-106`):

```ts
private async requireUnitAccess(request: AuthenticatedFastifyRequest, unitId: string | null, permission: "agenda.read" | "agenda.manage" | "agenda.resource.manage") {
  const resolved = await this.accessService.resolve(request.identitySubject!);
  if (!unitId || resolved.status !== "resolved" || !canPerformAgendaAction(resolved.access, { organizationId: resolved.access.organizationId, unitId, permission })) {
    throw new ForbiddenException("Agenda access is not available.");
  }
  return resolved.access;
}
```

**Apply:** every route parses untrusted body/query first, resolves the authenticated subject to effective access, uses the resolved organization only, and maps expected domain conflicts to structured `409` responses. Do not preserve the old route’s individual-physiotherapy-only input or accept browser-supplied organization/role/permission.

### `../movune-api/src/modules/agenda/agenda.service.ts` and `agenda.repository.ts` (service/repository, transactional CRUD)

**Primary analogs:**

- `../movune-api/src/modules/clients/clients.service.ts` — pure service policy and duplicate recheck.
- `../movune-api/src/modules/clients/clients.repository.ts` — transaction/rollback/audit pattern.
- Agenda branch `agenda.repository.ts` — resource validation and expected exclusion-conflict mapping.

**Service checks its semantic outcome before delegating persistence** (`clients.service.ts:45-87`):

```ts
async function duplicateReview(input: ReviewInput) {
  const registration = parseQuickClientRegistration(input);
  if (!registration) return { state: "invalid" as const, candidates: [] as readonly ClientDuplicateCandidate[] };
  const protectedDocument = options.protector.protect({ organizationId: input.organizationId, document: registration.document });
  const candidates = await options.repository.findDuplicates({ /* normalized values */ });
  return { registration, protectedDocument, candidates, state: reviewState(candidates) };
}
```

**Repository transaction and allowlisted audit pattern** (`clients.repository.ts:44-67`):

```ts
const client = await pool.connect();
try {
  await client.query("BEGIN");
  // validate scope/actor and write the complete aggregate through this client
  await client.query(`INSERT INTO audit_events (organization_id, unit_id, actor_membership_id, action, outcome, metadata)
                      VALUES ($1, $2, $3, 'clients.created', 'allowed', $4::jsonb)`,
                     [input.organizationId, input.unitId, actor.rows[0].id, JSON.stringify({ clientId })]);
  await client.query("COMMIT");
} catch (error) {
  await client.query("ROLLBACK");
  throw error;
} finally { client.release(); await pool.end(); }
```

**Expected availability conflict mapping** (Agenda branch `agenda.repository.ts:69-100`, continuing through its `23P01` handler): use the same one-client transaction for resource checks and insertion; catch only the known PostgreSQL exclusion conflict and return a domain conflict result. Unexpected database errors must roll back and propagate.

**Apply:** the final contextual confirmation must invoke the existing duplicate policy/recheck and write client/unit link, occurrence, series/history/audit records in one transaction. Never compose an HTTP client-registration call with a later booking call. Keep audit metadata to identifiers/action/outcome, never CPF/RG/contact values.

### `../movune-api/drizzle/0008_shared_agenda_foundation.sql` or successor (migration, transactional persistence)

**Primary analog:** Agenda branch `drizzle/0008_shared_agenda_foundation.sql:77-100`.

```sql
ALTER TABLE agenda_occurrences
  ADD CONSTRAINT agenda_occurrences_professional_no_overlap
  EXCLUDE USING gist (
    organization_id WITH =,
    unit_id WITH =,
    professional_id WITH =,
    tstzrange(starts_at, ends_at, '[)') WITH &&
  ) WHERE (status = 'scheduled');
```

**Apply:** preserve half-open intervals and active-only predicates for resource exclusion. Extend with an explicit, server-owned capacity invariant and generic resource representation, rather than representing a Pilates class as unrelated client appointments. The plan must first establish the minimal capacity model without implementing Phase 5 participant reservation/waiting-list behavior.

### `../movune-api/test/agenda-*.{test.ts,test.mjs}` (contract and integration tests)

**Primary analog:** Agenda branch `test/agenda-http.integration.test.ts:10-112`.

```ts
beforeAll(async () => {
  container = await new PostgreSqlContainer("postgres:16-alpine").start();
  databaseUrl = container.getConnectionUri();
  await applyFoundationMigration(databaseUrl);
});

const created = await app.inject({ method: "POST", url: "/agenda/occurrences", headers: { authorization: "Bearer signed-access-token" }, payload });
expect(created.statusCode).toBe(201);

const overlap = await app.inject({ method: "POST", url: "/agenda/occurrences", headers: { authorization: "Bearer signed-access-token" }, payload: { ...first, startsAt: "2026-11-17T14:30:00.000Z", endsAt: "2026-11-17T15:20:00.000Z" } });
expect(overlap.statusCode).toBe(409);
```

**Contract negative assertions** (Agenda branch `test/agenda-contract.test.mjs:20-40`): generated client types must omit organization, permission and protected client document fields. Add analogous assertions for recurrence/conflict/history/contextual-confirmation schema types.

**Apply:** write RED tests first for simultaneous writes (not merely sequential overlap), all-or-nothing recurrence/scope edits, original preservation on failed remarcação, cancellation/history separation, and no orphan client after an expected final conflict.

### `../movune-app/src/api/agenda-client.ts` (generated-client adapter, request-response)

**Primary analogs:**

- `../movune-app/src/api/clients-client.ts` — current generated-client boundary.
- Agenda Web branch `src/api/agenda-client.ts:1-69` — Agenda operation/409 mapping.

```ts
function client() {
  return createMovuneApiClient(apiOrigin, (input, init) => fetch(input, { ...init, credentials: "include" }));
}

function requireData<T>(data: T | undefined, message: string): T {
  if (!data) throw new Error(message);
  return data;
}

const { data, response } = await client().POST("/agenda/occurrences", { headers: headers(accessToken), body });
if (response.status === 409) throw new AgendaConflictError();
return requireData(data, "Não foi possível criar o atendimento agora.");
```

**Apply:** expose only types generated by `@leonardoblauth/movune-api-client`; turn the API’s structured conflict response into a typed local error suitable for field-level feedback, while leaving the draft intact. Do not copy DTOs, send tenant/access authority or persist tokens/drafts.

### `../movune-app/src/agenda/time-zone.ts` (utility, transform)

**Primary analog:** current `src/agenda/time-zone.ts:39-68`.

```ts
export function localDateTimeToIso(input: Readonly<{ date: string; time: string; timeZone: string }>) {
  // enumerate candidates and accept only one exact local-time match
  return uniqueCandidates.length === 1 ? new Date(uniqueCandidates[0]!).toISOString() : null;
}

export function weekRangeForTimeZone(reference: Date, timeZone: string) {
  // derive Monday-to-Monday in the unit time zone, never browser-local midnight
  if (!from || !to) throw new Error("Não foi possível definir os limites da semana da unidade.");
  return { from, to };
}
```

**Apply:** reuse and extend this pure, tested conversion layer for Week/Day range and form input. Reject invalid/ambiguous local time explicitly; never silently choose a browser-local interpretation.

### `../movune-app/src/components/agenda/*` and `src/app-router.tsx` (protected workspace/dialog/detail)

**Primary analogs:**

- `../movune-app/src/app-router.tsx:45-53` — protected route wrapper.
- `../movune-app/src/components/clients/clients-workspace.tsx` — local draft, review dialog, semantic feedback and focus restoration.
- Agenda Web branch `test/agenda.spec.ts:45-62,93-108` — visible behavior for retained conflict dialog and explicit cancellation confirmation.

**Protected route pattern** (`app-router.tsx:45-53`):

```tsx
function ProtectedClients() {
  const { status } = useSession();
  if (status === "checking") return <LoadingScreen />;
  return status === "authenticated" ? <ClientsWorkspace /> : <Navigate to="/entrar" replace />;
}
```

**Browser behavior to retain** (Agenda Web branch `test/agenda.spec.ts:45-62`):

```ts
await page.getByRole("button", { name: "Criar atendimento" }).click();
await expect(page.getByRole("dialog", { name: "Novo atendimento de Fisioterapia" })).toBeVisible();
await expect(page.getByRole("alert")).toContainText("conflito");
```

**Apply:** compose Agenda behind the authenticated route; use labelled native/semantic controls, `role="alert"` for correction-required conflicts, `role="status"` for completed operations, Escape/focus restoration for dialogs, and confirmation before cancellation. The current prototype’s uncontrolled local state is not a persistence or authorization pattern.

### `../movune-app/test/agenda.spec.ts` (browser tests, request-response)

**Primary analogs:** Agenda Web branch `test/agenda.spec.ts:1-113`; current `test/clients.spec.ts:5-61`.

```ts
await page.route(/\/agenda\/occurrences\?/, (route) => route.fulfill({
  contentType: "application/json",
  body: JSON.stringify({ items: [] }),
}));

await page.getByRole("button", { name: "Novo agendamento" }).click();
await page.getByLabel("Cliente").selectOption(clientId);
```

**Apply:** use signed-in synthetic fixtures plus intercepted API responses. Add observed assertions for Week/Day, filters, same-flow quick registration and duplicate review, draft retention after 409, recurrence preview/scope, cancellation detail/history and no implication of session/payment consequence.

## Shared Patterns

### Server-derived authorization

**Sources:** `../movune-api/src/modules/clients/clients.controller.ts:67-76`; Agenda branch `agenda.controller.ts:102-106`.

Every controller resolves `request.identitySubject` through `EffectiveAccessService`, checks the server-derived organization/unit/permission and passes `access.organizationId` forward. Browser body/query values are identifiers to validate, not authority.

### Transaction boundary and audit allowlist

**Source:** `../movune-api/src/modules/clients/clients.repository.ts:44-67`.

One `PoolClient` owns all dependent checks/inserts, rolls back on any exception and writes only identifier-level audit metadata. Agenda’s joint client+occurrence confirmation follows this boundary.

### Generated-client-only Web transport

**Sources:** `../movune-app/src/api/clients-client.ts`; Agenda Web branch `src/api/agenda-client.ts:1-19`.

The adapter constructs `createMovuneApiClient`, includes credentials and in-memory access token headers, and makes absent payloads explicit errors. Components never handcraft transport DTOs.

### Accessible recoverable operation state

**Sources:** `../movune-app/src/app-router.tsx:62-100`; `../movune-app/test/clients.spec.ts:50-61`.

Use semantic dialog, explicit confirmation/cancel controls, `role="alert"`/`role="status"`, keyboard Escape where safe, and return focus to the trigger. Keep recoverable input in local component state after a failed API operation.

## No Analog Found

| File/concern | Role | Data flow | Reason |
|---|---|---|---|
| Generic shared-resource capacity ledger without participant reservations | model/repository | concurrent transactional | Existing Agenda reference only enforces professional/room capacity of one; Phase 5 owns participant reservations. Establish this as an explicit Phase 3 schema/invariant task before implementation. |
| Finite recurrence preview and scope edit/cancel | service/controller/test | transactional request-response | No current tracked implementation; derive only from locked context/research and cover with RED integration tests. |
| Authorized occurrence timeline/history component | component | request-response | No completed analog exposes Agenda operation history; define a minimal read-only detail surface from the API contract. |

## Metadata

**Analog search scope:** `movune-api/src/modules`, `movune-api/drizzle`, `movune-api/test`, `movune-app/src`, `movune-app/test`, and the tracked shared-Agenda feature refs.  
**Files scanned:** 21  
**Pattern extraction date:** 2026-11-15
