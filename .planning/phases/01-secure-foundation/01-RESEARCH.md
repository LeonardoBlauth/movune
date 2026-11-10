# Phase 1: Secure foundation - Research

**Researched:** 2026-11-09
**Domain:** identidade, autorização multi-tenant e fundação Web/API em AWS
**Confidence:** MEDIUM — a decisão de plataforma é vinculante; detalhes de conta e operação ainda aguardam registro e teste.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

- **D-01:** There is no public self-sign-up. The initial operational user receives an organization-bound email invitation, activates the account through a temporary link, and creates their own password. — **Reversibility:** costly — changing this later alters acquisition, identity, activation and security flows already relied on by real accounts.
- **D-02:** Password recovery remains a separate, non-enumerating flow; a recovery response must not disclose whether an account exists. — **Reversibility:** costly — it establishes a security contract across the login and recovery API surface.
- **D-03:** Start with three simple roles: Administradora, Profissional and Recepção. The pilot may use only the roles it needs, but the model must support all three from the beginning.
- **D-04:** Every effective authorization decision considers organization, accessible unit, enabled module, permission and responsibility. UI visibility is only a convenience layer; the API is authoritative. — **Reversibility:** one-way — weakening or retrofitting tenant/access boundaries after storing real clinical and financial data would require risky data and authorization migrations.
- **D-05:** The initial clinic starts with one unit, while organization and unit remain first-class data and authorization boundaries from the first stored resource. The unit selector appears only when the signed-in user can access more than one unit.
- **D-06:** The two implementation repositories remain independent. `movune-api` owns a NestJS/TypeScript modular monolith on the Fastify adapter, Drizzle migrations, server-only AWS adapters, authorization, auditability, contract-first OpenAPI and private generated-client publication. `movune-app` owns strict-TypeScript React/Vite and consumes only a pinned generated client. — **Reversibility:** costly — replacing these boundaries later changes every operational contract and release path.
- **D-07:** AWS remains the managed V1 foundation: RDS PostgreSQL in `sa-east-1`, Cognito, private S3 and SES. API deployment targets ECS/Fargate, source lives under `movune-api/infra` in AWS CDK/TypeScript, and OpenTelemetry/CloudWatch provide technical telemetry distinct from auditability. — **Reversibility:** costly — changing providers after real records and sessions exist requires migration, credential rotation, data transfer and continuity work.
- **D-08:** The Web uses Tailwind, Radix primitives and Movune-owned design tokens. The API writes a transactional outbox with its local domain change; SQS is introduced only for a concrete asynchronous consumer. — **Reversibility:** costly — replacing styling, module or durable-event boundaries after user-facing flows depend on them creates broad migration risk.
- **D-09:** `master` is production/default; work begins from `dev` on named feature/fix/update branches and enters `master` only through a validated pull request from `dev`. The API bootstrap/contract/client workflow uses `feature/secure-foundation-api-bootstrap`, which may merge only to `dev` through an owner-approved pull request before an owner-approved immutable api-client-v* tag publishes the private package. Remaining API identity/access work starts afterward from updated `dev` on `feature/secure-foundation-api-identity` and reaches only `dev` through its own final pull request; the Web stays on its independent feature branch. Local canonical OpenAPI 3.1 is the sole contract source; `openapi-typescript` generates committed types and `openapi-fetch` supplies the typed client factory. — **Reversibility:** costly — release and client compatibility depend on this explicit path.

### the agent's Discretion

Exact package versions, CDK construct details, telemetry exporter configuration and the first asynchronous consumer remain controlled by the required provenance and deployment checkpoints. They do not reopen D-01–D-09.

### Deferred Ideas (OUT OF SCOPE)

None — discussion stayed within phase scope.
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|---|---|---|
| FOUND-01 | Arquitetura, pilha e contratos antes de dados clínicos/financeiros | Limite Web/API, AWS, portas de provedor e ADR G-01. |
| AUTH-01 | Ativação vinculada à organização, sem cadastro público | Convite administrativo, prova vinculada e criação server-side. |
| AUTH-02 | Login, recuperação e revogação de sessão | Erros não enumeráveis, rotação e revogação. |
| ACCESS-01 | Leitura/escrita por contexto efetivo | Resolver no API e RDS como persistência/backstop. |
| ACCESS-02 | Web expõe somente ações autorizadas | `GET /me/access` como única fonte de contexto. |
</phase_requirements>

## Project Constraints (from AGENTS.md)

- Movune é protótipo em definição, não implementação de produção.
- O API, não a UI, aplica autorização, isolamento, auditoria e regras.
- Não inventar comportamento de produto, especialidades ou integrações fora do escopo.
- Usar somente dados sintéticos em desenvolvimento/testes e nunca expor segredos ou dados sensíveis.
- Acessibilidade e responsividade são requisitos.

## Summary

**Primary recommendation:** usar Amazon RDS for PostgreSQL em `sa-east-1`, Amazon Cognito User Pools, Amazon S3 privado e Amazon SES, com o API Movune independente como autoridade de regras, autorização, persistência orquestrada e auditoria. A escolha de provedor e região está encerrada; pendências de conta/configuração não reabrem essa escolha. [VERIFIED: docs/architecture/technical-foundations.md:359-379]

DATA_T9V3J7QK_START
> "Amazon RDS for PostgreSQL
> → relational operational data
> → South America (São Paulo), sa-east-1
>
> Amazon Cognito
> → managed identity primitives
> → no public self-registration
>
> Amazon S3
> → private future document storage
>
> Amazon SES
> → transactional activation, recovery and security email"
DATA_T9V3J7QK_END

O Cognito autentica a identidade; não decide organização, unidade, módulo, permissão ou responsabilidade. O API resolve tais relações no RDS e as aplica a cada leitura, escrita, job, webhook, auditoria e acesso a storage. [VERIFIED: docs/architecture/technical-foundations.md:59-71] A decisão não autoriza provisionar, armazenar dados pessoais reais ou alegar conformidade legal. [VERIFIED: docs/architecture/technical-foundations.md:379]

## Resolved Decisions

| Pesquisa anterior | Estado | Decisão do usuário | Efeito no plano |
|---|---|---|---|
| Provedor gerenciado | **RESOLVIDA** | AWS: RDS PostgreSQL, Cognito, S3 e SES. [VERIFIED: .planning/phases/01-secure-foundation/01-CONTEXT.md:27-29] | Não selecionar nem recomendar outro provedor. |
| Região primária | **RESOLVIDA** | `sa-east-1` (São Paulo). [VERIFIED: .planning/phases/01-secure-foundation/01-CONTEXT.md:29] | Configurar os recursos nessa região. |
| Matriz de bootstrap | **RESOLVIDA** | Caminho server-side cria organização, primeira unidade, membership pendente e primeira `Administradora`; papéis não são grants universais. [VERIFIED: .planning/phases/01-secure-foundation/01-04-PLAN.md] | Nenhum endpoint público aceita papel, unidade, módulo, permissão ou responsabilidade. |

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|---|---|---|---|
| Login, convite, ativação, recovery e sessão | API / Backend | Amazon Cognito | API mantém contrato e política; Cognito fornece primitivas de identidade/token. [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html] |
| Effective access | API / Backend | Amazon RDS | Grants Movune são resolvidos server-side. [VERIFIED: docs/architecture/technical-foundations.md:59-69] |
| UI autorizada e seletor de unidade | Browser / Client | API / Backend | Web somente apresenta contexto retornado pelo API. [VERIFIED: .planning/phases/01-secure-foundation/01-CONTEXT.md:22-25] |
| PDFs futuros | API / Backend | Amazon S3 | API autoriza antes de acesso temporário ao objeto privado. [VERIFIED: docs/architecture/technical-foundations.md:69-71] |
| E-mail transacional | API / Backend | Amazon SES | SES entrega por identidade verificada. [CITED: https://docs.aws.amazon.com/ses/latest/dg/verify-addresses-and-domains.html] |

## Standard Stack

| Service / component | Selected configuration | Purpose |
|---|---|---|
| Amazon RDS for PostgreSQL | AWS `sa-east-1` | Dados relacionais, grants, sessão e auditoria; backup/PITR exige teste. [CITED: https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/managing-backup-restore.html] |
| Amazon Cognito User Pools | Self-service sign-up desativado; criação administrativa server-side | Credenciais e tokens. [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-admin-create-user-policy.html] |
| Amazon S3 | Bucket privado com Block Public Access | PDFs futuros; URL pré-assinada curta apenas após autorização. [CITED: https://docs.aws.amazon.com/AmazonS3/latest/userguide/granting-public-access.html] |
| Amazon SES | Identidade/remetente verificado | Ativação, recuperação e alertas de segurança. [CITED: https://docs.aws.amazon.com/ses/latest/dg/verify-addresses-and-domains.html] |
| Movune API independente | NestJS/TypeScript on Fastify; API owns rules, access, persistence orchestration and audit | Regras, acesso, persistência e auditoria. |
| Web independente | React + Vite strict TypeScript, Tailwind and Radix primitives | Apresentação, interação local e cliente HTTP limitado à origem pública do API. |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|---|---|---|
| Fundação AWS de D-07 | Outro provedor | Fora de escopo: seleção já resolvida pelo usuário. |
| Autorização no API | Claims/grupos do provedor como política de domínio | Não usar: não expressa D-04; API segue autoritativo. [VERIFIED: docs/architecture/technical-foundations.md:59-69] |
| S3 privado | Objeto/URL pública | Não usar: DOC-01 exige documento privado e não previsível. [VERIFIED: docs/architecture/technical-foundations.md:71] |

**Installation:** o toolchain local requer somente pacotes estritamente necessários. O adaptador concreto requer o cliente modular oficial `@aws-sdk/client-cognito-identity-provider` no pacote API; nenhuma dependência AWS pertence ao Web. Versões exatas entram no ADR G-01 antes do lockfile. [ASSUMED]

## Package Legitimacy Audit

Todos os itens abaixo permanecem `[ASSUMED]` até o checkpoint humano do Plano 01 registrar versão exata, mantenedor e URL oficial no ADR. O executor não pode instalar nem gerar o lockfile antes dessa confirmação; nenhum item `[SLOP]` é aceito.

| Package / scope | Official source to verify | Intended use | Status before G-01 |
|---|---|---|---|
| `@nestjs/core`, `@nestjs/common`, `@nestjs/platform-fastify`, `fastify`, `@fastify/cookie`, `@fastify/cors`, `@fastify/helmet`, `@fastify/rate-limit` / API | npmjs.com + official repositories | Nest module composition, Fastify HTTP adapter and central security plugins | `[ASSUMED]` |
| `@aws-sdk/client-cognito-identity-provider` / API only | npmjs.com + github.com/aws/aws-sdk-js-v3 | Server-only Cognito adapter | `[ASSUMED]` |
| `pg`, `@types/pg`, `drizzle-orm`, `drizzle-kit` / API | npmjs.com + project repository | PostgreSQL driver, schema and migrations | `[ASSUMED]` |
| `aws-cdk-lib`, `constructs` / API infra | npmjs.com + AWS CDK repository | TypeScript infrastructure source and synth checks only | `[ASSUMED]` |
| `tailwindcss`, `@radix-ui/*` / Web | npmjs.com + official repositories | Movune design tokens and accessible unstyled primitives | `[ASSUMED]` |
| `@testcontainers/postgresql` / API dev | npmjs.com + node.testcontainers.org | Disposable local PostgreSQL 16 test harness | `[ASSUMED]` |
| `react`, `react-dom`, `vite`, `@vitejs/plugin-react` / Web | npmjs.com + react.dev/vite.dev | Separate presentation application | `[ASSUMED]` |
| `vitest`, `@playwright/test`, `typescript`, `eslint`, relevant `@types/*` / workspace dev | npmjs.com + project repository | Deterministic API/Web test, type and lint tools | `[ASSUMED]` |
| `openapi-typescript`, `openapi-fetch` / API client package | npmjs.com + openapi-ts official repository | Generate committed contract types and expose a typed fetch-client factory | `[ASSUMED]` |

The prior registry-metadata lookup returned `SUS` because metadata was unavailable, not because of evidence of malice. The Plan 01 blocking provenance review replaces every status with an approved exact pin or rejects it before installation. [VERIFIED: package-legitimacy seam, 2026-11-09]

## Architecture Patterns

```text
Browser/Web → HTTPS/CORS exato → Movune API (trust boundary)
                                      ├─ Cognito: identidade/tokens
                                      ├─ RDS: contexto, grants, auditoria
                                      ├─ SES: e-mail transacional
                                      └─ S3 privado: documentos futuros
```

### Administrative invitation, not public registration

O comando operacional server-side cria organização, unidade, membership pendente e convite vinculado. A ativação recebe apenas prova temporária e senha; não aceita escopo/grant do cliente. Cognito permite desligar self-registration com `AllowAdminCreateUserOnly`. [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-admin-create-user-policy.html]

**Contrato Cognito pré-provisionamento:** G-01 deve registrar `AllowAdminCreateUserOnly`/self-registration desativado, `PreventUserExistenceErrors` habilitado no cliente, operações administrativas exclusivamente no API e `AdminCreateUser` com `MessageAction: SUPPRESS`. O adaptador passa a controlar apenas a criação administrativa pendente; Movune mantém o link/prova e a mensagem aprovada. O Plano 12 prova o contrato contra um fake, sem criar User Pool, chamar AWS ou enviar e-mail.

**Fronteira de entrega Movune:** como o Cognito suprime a mensagem, D-01 exige uma porta server-only `InvitationDelivery` separada da identidade. A criação, o reenvio e a recuperação de falha persistem um item de outbox ligado ao convite, ao `pending membership` e ao destinatário; após o commit, a porta recebe esse vínculo e a URL temporária. O recibo/auditoria contém apenas identificadores, classe de resultado e horário. Um inbox sintético injetável prova destinatário, vínculo, invalidação no reenvio e falha recuperável, sem credencial, conta AWS, identidade SES ou mensagem real. A composição de produção deve receber um adaptador de entrega explicitamente; não pode escolher o fake silenciosamente. [VERIFIED: .planning/phases/01-secure-foundation/01-CONTEXT.md:17-29]

**Compatibility checkpoint:** o produto proíbe senha automática ao primeiro usuário; provar a configuração exata de criação/mensagem/prova com ambiente sintético antes de qualquer e-mail real. [VERIFIED: docs/architecture/technical-foundations.md:97-113]

### Managed identity, Movune-owned authorization

O `sub` do Cognito referencia a identidade externa. RDS armazena relações Movune e o API entrega um `EffectiveAccess` imutável. [ASSUMED] A regra aprovada é:

DATA_P4N8L2XC_START
> "organization
> + accessible clinic / unit
> + enabled module or integration
> + user permissions
> + user responsibilities"
DATA_P4N8L2XC_END

[VERIFIED: docs/architecture/technical-foundations.md:59-69]

### Non-enumerating recovery and revocable sessions

A recuperação Movune tem resposta idêntica e não cria sessão. Configurar `PreventUserExistenceErrors` é defesa adicional; o API não propaga diferenças do provedor. [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pool-managing-errors.html] A política aprovada fixa acesso em memória por 15 minutos e refresh por no máximo 30 dias, transportado somente em cookie Secure/HttpOnly, com rotação e revogação; os metadados permanecem redigidos. Cognito suporta rotação e revogação. [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-refresh-token.html] [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/token-revocation.html]

### Future private documents

Quando DOC-01 entrar em escopo, o API verifica acesso efetivo e emite URL pré-assinada curta somente para um objeto/operação; não registrar URL em auditoria. S3 documenta acesso temporário por URL pré-assinada. [CITED: https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html]

## Don't Hand-Roll

| Problem | Use Instead | Why |
|---|---|---|
| Diretório de identidade/token | Cognito User Pools | Não armazenar senha nem emitir JWT caseiro. [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html] |
| Estratégia primária de backup | RDS backups + PITR + restore test | PITR cria instância nova; exige runbook/teste. [CITED: https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/managing-backup-restore.html] |
| SMTP próprio | SES | Identidade verificada e sandbox são controles explícitos. [CITED: https://docs.aws.amazon.com/ses/latest/dg/verify-addresses-and-domains.html] |
| Links públicos de PDF | S3 privado + API + acesso temporário | URL pública conflita com a fundação. [VERIFIED: docs/architecture/technical-foundations.md:71] |

## Common Pitfalls

- **Confundir identidade com autorização:** resolver D-04 no API/RDS; cada dimensão requer teste de negação. [VERIFIED: docs/architecture/technical-foundations.md:59-69]
- **Reabrir a seleção AWS/região:** G-01 registra apenas configuração/provisionamento. [VERIFIED: .planning/phases/01-secure-foundation/01-CONTEXT.md:27-29]
- **Vazar existência/escopo:** resposta genérica, prova única vinculada e `PreventUserExistenceErrors`. [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pool-managing-errors.html]
- **Assumir que backup é recuperação:** PITR restaura instância nova; testar restore. [CITED: https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/managing-backup-restore.html]
- **Tornar S3 público:** manter Block Public Access e emitir acesso temporário só após policy API. [CITED: https://docs.aws.amazon.com/AmazonS3/latest/userguide/granting-public-access.html]
- **Esquecer SES sandbox/remetente:** verificar identidade e estado antes de convite real. [CITED: https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html]

## Sequence of Work

1. Registrar G-01: AWS/`sa-east-1` resolvidos; documentar conta, IAM, rede, encryption/key ownership, origem, CORS/CSRF/cookies e retenções.
2. Materializar manifests/workspace, toolchain API e PostgreSQL local descartável com dados sintéticos (Plano 11).
3. Materializar runner Web React + Vite strict TypeScript, Tailwind tokens, Radix primitive boundary, Playwright e scripts raiz (Plano 13).
4. Criar walking skeleton Web → API → RDS apenas com dados sintéticos.
5. Migrar organizações, unidades, memberships, grants, sessões e auditoria; testar cinco negações D-04.
6. Validar o contrato Cognito server-only, incluindo criação administrativa com entrega suprimida, contra double sintético e injetá-lo no composition root antes das rotas de ciclo de vida.
7. Implementar bootstrap, convite, outbox de entrega vinculado, ativação, recovery, sessões e `GET /me/access` com inbox sintético e recibos redigidos.
8. Preparar porta/adaptador futuro de SES e contrato futuro do S3 sem provisionar, enviar ou implementar upload clínico.
9. Executar migração/testes/scans e registrar teste de restore quando RDS existir.

## Open Questions (RESOLVED FOR PHASE PLANNING)

As questões abaixo não bloqueiam o planejamento nem autorizam provisionamento. A política de sessão é uma decisão fechada; os demais itens são gates G-01 de pré-provisionamento atribuídos, com evidência concreta a demonstrar somente com dados sintéticos. G-01 permanece pendente até que o projeto registre a evidência; isso não é prova de provisão, segurança operacional ou conformidade.

| Item anterior | Disposição delimitada | Responsáveis pelo projeto | Estado/evidência concreta exigida antes de provisionar |
|---|---|---|---|
| Durações de sessão | **Decisão fechada:** acesso em memória expira em 15 minutos; refresh dura no máximo 30 dias, rotaciona e pode ser revogado. Convite/recovery, graça de rotação e limite de sessões continuam parâmetros de G-01, sem alterar esta política. | Responsável técnico designado; proprietário do projeto aprova o registro. | Os testes sintéticos de sessão provam expiração em 15 minutos, teto de 30 dias, rotação e revogação; nenhum token ou conta real é usado. |
| Conta AWS, IAM, rede e criptografia | **G-01 pré-provisionamento:** D-07 e `sa-east-1` permanecem fixos. | Proprietário do projeto Movune e responsável técnico designado. | ADR registra boundary de conta e faturamento, papéis IAM de menor privilégio sem uso de root, topologia VPC/sub-redes/security groups e regras de entrada, criptografia em trânsito/em repouso e propriedade/rotação da chave. Não criar recurso, credencial funcional ou dado real durante a revisão. |
| Remetente SES | **G-01 pré-provisionamento:** escolher e registrar domínio, From e Return-Path; estado de sandbox é tratado como controle, não como entrega comprovada. | Proprietário do projeto Movune e responsável técnico designado. | ADR identifica a identidade/remetente a verificar, o estado de sandbox/saída e o responsável pelo teste posterior; nenhuma mensagem é enviada e nenhum endereço pessoal real é usado. [CITED: https://docs.aws.amazon.com/ses/latest/dg/verify-addresses-and-domains.html] |
| Backup e restauração RDS | **G-01 pré-provisionamento:** definir retenção, PITR, runbook, responsável e critério de aceitação antes de criar o ambiente. | Responsável técnico designado, com aprovação do proprietário do projeto. | O plano de evidência exige que, quando houver RDS não produtivo, PITR restaure uma instância isolada com dados sintéticos, valide integridade e registre resultado/RPO/RTO observado antes de qualquer dado real ou alegação de recuperação. [CITED: https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/managing-backup-restore.html] |
| Revisão técnica de privacidade | **G-01 pré-provisionamento:** revisar tecnicamente retenção/deleção, papéis de acesso operacional, logs/auditoria, dados de teste e fronteiras de dados. | Proprietário do projeto Movune e responsável técnico designado; encaminhar questão jurídica/contratual fora deste gate quando aplicável. | Registro de revisão identifica controles técnicos, lacunas e responsável por cada follow-up; não usa dados reais e não declara conformidade legal, regulatória ou contratual. [VERIFIED: docs/architecture/technical-foundations.md:379] |

**Gate status:** G-01 é bloqueante somente para provisionamento AWS e entrada de dados reais. O trabalho local, os doubles sintéticos e as provas determinísticas dos planos permanecem autorizados dentro de D-01–D-07.

## Environment Availability

| Dependency | Available | Fallback |
|---|---|---|
| Node.js/Corepack/pnpm/Docker/Testcontainers | Controlled by Plan 27 before first lockfile | G-01 approved values and observed CI parity; no local value is assumed by the plan. |
| AWS account and scoped credentials | ✗ | doubles sintéticos até G-01 |
| AWS CLI | not verified | console/IaC definido em G-01 |

## Validation Architecture

| Req ID | Test type | Command |
|---|---|---|
| FOUND-01 | integration/config | `pnpm test:api -- foundation && pnpm db:migrate:test` |
| AUTH-01 | API integration | `pnpm test:api -- bootstrap && pnpm test:api -- invitations && pnpm test:api -- identity` |
| AUTH-02 | API/browser | `pnpm test:api -- sessions && pnpm test:web -- security` |
| ACCESS-01 | API integration | `pnpm test:api -- access` |
| ACCESS-02 | Web/browser | `pnpm test:web -- access` |

**AWS configuration checks:** antes de provisionar, G-01 registra `AllowAdminCreateUserOnly`, `PreventUserExistenceErrors`, operações administrativas server-side e `AdminCreateUser` com `MessageAction: SUPPRESS`; o Plano 12 verifica esses valores com adapter/fake. O mesmo plano fixa a porta `InvitationDelivery` e inbox sintético: prova/link é Movune-owned, vinculado a membership pendente, e recibos/auditoria são redigidos. Testar IaC/console após existir ambiente para criação administrativa, suppressão de existência, rotação/revogação, S3 Block Public Access e identidade SES; executar e registrar restore real somente após RDS existir. [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-admin-create-user-policy.html]

## Release and toolchain sequencing clarification

The bootstrap tracer client is a deliberately narrow immutable `0.1.0` package. Identity/access endpoints added after the bootstrap merge require a second generated-client release from the reviewed identity branch once it is integrated to `dev`; the Web must pin that later immutable version before compiling or exercising those endpoints. This avoids hand-written DTO or transport bypasses.

The first dependency resolution is reproducible only when G-01 records exact Node.js, Corepack, pnpm, Docker engine and Testcontainers package values with CI parity, then a preflight observes them before lockfile creation. No current local tool version is a planning assumption.

## Security Domain

| ASVS Category | Applies | Standard control |
|---|---|---|
| V2 Authentication | yes | Cognito sem self-signup e convite API. |
| V3 Session Management | yes | rotação/revogação, cookie seguro e token em memória. |
| V4 Access Control | yes | EffectiveAccess de cinco dimensões resolvido no servidor. |
| V5 Input Validation | yes | DTO estrito sem escopo/grant do cliente. |
| V6 Cryptography | yes | TLS/segredos server-side; registrar encryption/key ownership. |

| Threat | Mitigation |
|---|---|
| Signup/bootstrap público | criação administrativa e comando server-side. [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-admin-create-user-policy.html] |
| Enumeração | resposta genérica e suppressão de existência. [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pool-managing-errors.html] |
| Replay de refresh | rotação/revogação e metadados de sessão. [CITED: https://docs.aws.amazon.com/cognito/latest/developerguide/token-revocation.html] |
| PDF público | S3 privado e autorização antes de URL temporária. [CITED: https://docs.aws.amazon.com/AmazonS3/latest/userguide/granting-public-access.html] |

## Assumptions Log

| # | Claim | Risk |
|---|---|---|
| A1 | Porta interna para adaptadores AWS mantém testes sintéticos. | Pode precisar de ajuste com o framework escolhido. |
| A2 | API intermediará login/refresh Web. | Topologia precisa ser fechada no G-01. |
| A3 | Cliente SDK será selecionado somente na necessidade concreta. | G-01 pode demandar pacote oficial específico. |

## Sources

### Primary (official AWS)

- [Cognito admin creation](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-admin-create-user-policy.html), [existence errors](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pool-managing-errors), [refresh](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-refresh-token.html), [revocation](https://docs.aws.amazon.com/cognito/latest/developerguide/token-revocation.html).
- [RDS backup/restore](https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/managing-backup-restore.html).
- [S3 public access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/granting-public-access.html) and [presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html).
- [SES verified identities](https://docs.aws.amazon.com/ses/latest/dg/verify-addresses-and-domains.html) and [sandbox](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html).

### Repository

- [VERIFIED: docs/architecture/technical-foundations.md:359-379] — seleção AWS e limites.
- [VERIFIED: .planning/phases/01-secure-foundation/01-CONTEXT.md:17-29] — decisões D-01–D-07.
- [VERIFIED: .planning/REQUIREMENTS.md:10-14] — requisitos da fase.
- A seleção AWS/região e a matriz de bootstrap estão resolvidas; os dez planos registram apenas verificações controladas de configuração, sem provisionamento.

## Metadata

**Confidence breakdown:** stack/decisão HIGH; controles AWS MEDIUM (documentação oficial); detalhes de SDK/topologia LOW até G-01.

**Plan count:** 26 plans — Plans 11 and 13 establish the independent API and Web manifests plus their reviewed initial lockfiles. Plans 14–20 split contract generation, Nest/Fastify, Drizzle/PostgreSQL, CDK/release, React/Tailwind/Radix and CI seams into independently testable slices. Plan 02 proves the API tracer; Plans 25/26 gate owner-approved API integration to dev; Plan 21 gates the immutable tag-triggered client release; Plan 22 proves the pinned Web tracer; Plan 12 remains the Cognito adapter-contract plan.

## Approved repository topology addendum

This planning revision supersedes every earlier single-workspace interpretation in this research file. The current `movune` repository remains documentation and prototype only. `movune-api` owns the NestJS API on Fastify, Drizzle migrations, server-only AWS adapters, canonical contract-first OpenAPI, CDK source and publication of private `@leonardoblauth/movune-api-client` through GitHub Packages. `movune-app` owns strict-TypeScript React + Vite, Tailwind, Radix primitives and may consume only an exact published client version. A local development layout uses the three repositories as siblings; verification commands are repository-scoped. Neither application imports `movune-dashboard`, shares a filesystem package with the other, copies transport DTOs, or falls back to an unpublished file dependency.
**Valid until:** revalidar documentação AWS e versões exatas antes de provisionar.
