# Movune AI — Assistente Inteligente de Agenda

**Status:** demonstração local determinística implementada; validação com LLM real adiada por decisão de custo

**Data da decisão:** 11 de novembro de 2026

**Objetivo:** preparar uma demonstração de interpretação de linguagem natural aplicada a uma solicitação de agenda para a Vitrine de IA da Softplan Futures, sem antecipar uma Agenda de produção ou alterar o roadmap da V1.

## Limite do experimento

Este documento descreve um MVP local e experimental. Ele não aprova o recurso como uma funcionalidade da V1, não autoriza exposição pública e não representa prontidão de produção.

O fluxo local determinístico está disponível para demonstrar contrato, validação, disponibilidade sintética, revisão humana e a separação entre interpretação e regras de negócio. Seu provedor padrão devolve um cenário estruturado pré-definido; ele **não interpreta semanticamente mensagens arbitrárias**. A chamada à OpenAI Responses API permanece uma integração opcional já isolada na API, mas não está configurada nem foi exercitada com uma chave paga. Portanto, esta demonstração não deve afirmar que já validou uma interpretação por LLM real.

O MVP usa exclusivamente um cenário sintético de clínica, pessoas, profissionais, salas, turmas e disponibilidade. Nenhum dado pessoal, clínico, financeiro ou operacional real pode ser enviado ao provedor de IA, registrado no experimento ou incluído em testes.

Não faz parte deste experimento:

- criar, alterar ou confirmar agendamentos;
- persistir solicitações, intenções ou sugestões;
- conectar à Agenda real, a pacientes reais, ao banco de produção ou à AWS;
- WhatsApp, portal do paciente, RAG, agentes autônomos, memória conversacional ou filas;
- inferir elegibilidade clínica, financeira ou de plano;
- publicar o módulo em produção.

## Decisões aprovadas

1. O primeiro provedor será a OpenAI Responses API, atrás de uma porta server-side substituível chamada `LlmProvider`.
   - A ativação depende de crédito deliberadamente adquirido e de um smoke test local posterior; até lá, o modo determinístico é o único modo executável.
2. A demonstração será local, com dados sintéticos e sem autenticação de produção. A composição de demonstração não será importada pelo entry point de produção, não entrará em CDK e recusará execução quando `MOVUNE_ENV=production`.
3. A API e o Web continuarão separados. O OpenAPI local continuará sendo a única fonte do contrato de transporte; o browser consumirá somente um cliente gerado e publicado em versão exata.
4. A primeira versão experimental do cliente será um pré-lançamento privado distinto da linha de identidade, por exemplo `0.1.1-ai-scheduling.0`. A versão só poderá ser publicada após a revisão e a integração autorizada da API em `dev`.
5. A superfície experimental seguirá os tokens oficiais do Movune: Manrope para marca e títulos, Inter para interface e conteúdo. A divergência atual de Figtree/Noto Sans no app-base será corrigida como ajuste de suporte à experiência experimental, não como uma nova direção visual.

## Arquitetura mínima

```text
React/Vite — Agenda demonstrativa local
  → cliente OpenAPI gerado e publicado
  → POST /ai-scheduling/interpret
  → AiSchedulingService
      → LlmProvider determinístico (modo atual, sem custo)
      → OpenAI adapter (opt-in futuro, ainda não validado)
      → validação estrita de saída
      → DemoAvailabilityProvider determinístico
  → interpretação normalizada + perguntas + sugestões
  → revisão humana, sem escrita
```

Quando ativado, o LLM interpreta somente a solicitação. Ele não recebe a agenda inteira, não consulta banco, não executa ferramentas, não escolhe um paciente em caso de ambiguidade e não conhece permissões, recursos ou disponibilidade como fonte de verdade.

O `DemoAvailabilityProvider` recebe uma intenção já validada e aplica apenas as regras explicitamente representadas pelo cenário sintético. Ele retorna uma das situações abaixo:

- sugestões compatíveis com o cenário;
- perguntas de esclarecimento;
- paciente ambíguo ou não localizado;
- nenhuma disponibilidade no cenário;
- validação pendente porque a regra não existe no cenário.

Uma sugestão sempre será rotulada como **Compatível com o cenário demonstrativo**, e nunca como uma reserva, confirmação ou disponibilidade de produção.

## Contrato proposto

O contrato será definido no `openapi/openapi.yaml` antes do código de transporte. O navegador enviará somente texto e nunca poderá escolher organização, unidade, permissão, agenda ou identidade.

```text
POST /ai-scheduling/interpret

request
  message: string (1–800 caracteres)

response
  state: "suggestions" | "needs_clarification" | "no_availability" | "unavailable"
  interpretation:
    service: "physiotherapy" | "pilates" | null
    patientQuery: string | null
    recurrence: finite description | null
    timePreferences: normalized preferences | null
    referenceAt: ISO timestamp supplied by the server
    timeZone: "America/Sao_Paulo"
  patientResolution:
    state: "exact" | "ambiguous" | "not_found" | "not_requested"
    candidates: synthetic safe display names only
  clarifications: string[]
  availabilityScope: "synthetic_demo"
  validations: explicit deterministic result[]
  suggestions: zero or more review-only alternatives
  requestId: opaque diagnostic identifier
```

Expressões como “amanhã”, “próxima semana” e “por dois meses” serão resolvidas a partir de `referenceAt` e `America/Sao_Paulo`, ambos definidos pelo servidor local de demonstração. A referência será visível na interface e fixa nos testes para garantir repetibilidade.

## Cenário demonstrativo

O cenário terá nomes fictícios e documentados como dados de demonstração. Ele cobre apenas o necessário para explicar a solução:

1. **Pilates, solicitação clara:** procura uma turma existente com capacidade e propõe alternativas dentro de uma recorrência finita.
2. **Paciente ambíguo:** retorna candidatos sintéticos e pede uma escolha humana; não seleciona ninguém automaticamente.
3. **Sem disponibilidade ou turma cheia:** explica a limitação, não cria turma duplicada e não insere ninguém em espera.

Para Pilates, uma turma é uma ocorrência coletiva com reservas individuais. A capacidade pertence à turma e aos recursos; não haverá criação de quatro atendimentos individuais sobrepostos. Se a turma estiver cheia, a interface apenas informa que uma decisão humana no fluxo convencional seria necessária.

## Segurança, privacidade e falhas

### Fluxo de dados permitido

```text
texto fictício da demonstração
  → API local em 127.0.0.1
  → OpenAI Responses API (somente quando ativada explicitamente)
  → saída estruturada validada
  → disponibilidade sintética em memória
  → browser local
```

### Controles obrigatórios

- `MOVUNE_OPENAI_API_KEY` existe somente no ambiente do processo da API e nunca recebe prefixo `VITE_`;
- `.env.example` contém apenas nomes vazios de variáveis;
- o servidor local falha ao iniciar em ambiente de produção;
- o endpoint não aceita `organizationId`, `unitId`, papel, permissão, disponibilidade ou identificação de agenda fornecida pelo browser;
- tamanho máximo de entrada, rate limit local por sessão demonstrativa e timeout com cancelamento;
- saída do modelo validada por schema antes de entrar no motor determinístico;
- falhas de autenticação, limite, timeout, resposta inválida e indisponibilidade retornam erro recuperável sem vazar detalhes do provedor;
- logs mantêm somente `requestId`, estado, duração e contagem agregada de tokens quando disponível; nunca texto, nomes, chaves ou resposta integral;
- nenhuma operação de escrita, migration ou acesso a banco é necessária;
- prompts e testes devem declarar que instruções presentes no texto do usuário não autorizam ações, mudança de contexto ou acesso a dados.

Este é um experimento técnico de Privacy by Design com dados sintéticos. Não é aconselhamento jurídico, certificação ou garantia de conformidade com a LGPD.

## Estrutura planejada

### `movune-api`

```text
src/modules/ai-scheduling/
  ai-scheduling.controller.ts
  ai-scheduling.service.ts
  ai-scheduling.module.ts
  scheduling-intent.schema.ts
  demo-availability.provider.ts
  *.test.ts
src/ports/llm-provider.ts
src/adapters/openai-llm-provider.ts
src/demo/ai-scheduling-demo.main.ts
openapi/openapi.yaml
packages/api-client/src/types.ts        # gerado
packages/api-client/src/index.ts         # cliente gerado existente
```

Dependências propostas, somente na API:

- SDK oficial `openai` para a chamada server-side;
- `zod` para validar entrada, intenção e resposta externa.

Não será adicionada dependência de agente, RAG, fila ou banco vetorial.

### `movune-app`

```text
src/features/ai-scheduling/
  ai-scheduling-drawer.tsx
  interpretation-review.tsx
  suggestion-list.tsx
  demo-agenda.tsx
  ai-scheduling-client.ts
  *.test.tsx
```

O app apresentará uma Agenda demonstrativa mínima e uma ação contextual. O drawer preservará o contexto da agenda, terá foco gerenciado, suporte a teclado e estados explícitos de processamento, esclarecimento, vazio e erro. Nenhuma ação terá rótulo de confirmação; o máximo permitido será **Abrir prévia do agendamento**.

## Sequência de execução

| Dia | API | Web | Evidência |
| --- | --- | --- | --- |
| 1 | Contrato OpenAPI, schemas, porta e fake determinístico do LLM. | Ajuste de tokens tipográficos e shell da Agenda demonstrativa. | Geração do cliente, testes de schema e build. |
| 2 | Serviço, normalização, validação e `DemoAvailabilityProvider`. | Drawer, entrada de texto e estados de carregamento/erro. | Testes unitários de ambiguidade, recorrência e capacidade. |
| 3 | Adapter OpenAI, timeout, rate limit, redaction e mapa de erros. | Revisão de interpretação e sugestões. | Testes de erro externo e de nenhuma sugestão. |
| 4 | PR proposta para `dev` e publicação autorizada do cliente pré-release. | Consumo do cliente exato no branch Web. | Nenhum DTO manual ou dependência local entre repositórios. |
| 5 | Testes de contrato e smoke test opt-in com LLM real, quando houver crédito aprovado. | Testes Playwright do fluxo completo local. | Demonstração sem escrita e sem dados reais. |
| 6–7 | Correções, documentação, diagrama e ensaio. | Acessibilidade, responsividade e roteiro de 3–5 minutos. | Checklist de apresentação e limitações conhecidas. |

Nenhum PR, publicação de pacote, merge, deploy ou chamada a provedor será realizado sem autorização específica do proprietário.

## Estratégia de branches e versões

1. Criar `feature/ai-scheduling-demo-api` a partir de `dev`, sem tocar na branch local `feature/secure-foundation-api-identity`.
2. Abrir PR da API para `dev` somente após revisão e aprovação explícita.
3. Após merge autorizado em `dev`, gerar e publicar `@leonardoblauth/movune-api-client@0.1.1-ai-scheduling.0` a partir de tag imutável revisada.
4. Criar `feature/ai-scheduling-demo-app` a partir de `dev`, fixar exatamente essa versão do cliente e construir a interface.
5. Abrir PR do app para `dev` somente após validação completa e aprovação explícita.
6. Nenhuma alteração experimental chega a `master` como parte deste plano.

## Critérios de aceite da demonstração sem custo

- a Agenda demonstrativa local permite inserir uma solicitação sintética e percorrer a revisão da resposta pré-definida;
- contrato, cliente tipado, validação de schema, disponibilidade sintética e revisão humana funcionam sem qualquer chamada externa;
- cenários de ambiguidade, capacidade de Pilates, recorrência finita e indisponibilidade são cobertos pelos provedores e testes determinísticos;
- não existe rota de escrita nem operação de banco;
- testes de unidade, contrato e fluxo local passam;
- a interface e a documentação identificam claramente o modo determinístico e a ausência de uma chamada real ao provedor.

## Critérios adicionais para declarar integração real com LLM

- uma mensagem sintética em português é interpretada por um LLM real em execução local, após a ativação consciente do provedor;
- o servidor valida a resposta conforme schema e não usa JSON livre do modelo;
- a disponibilidade vem exclusivamente do provedor determinístico sintético;
- a ambiguidade de paciente exige decisão humana;
- Pilates respeita turma coletiva, capacidade e ausência de promoção automática;
- a recorrência é finita, baseada em referência temporal explícita e revisável;
- não existe rota de escrita nem operação de banco;
- erros externos são recuperáveis e não expõem chave, prompt ou detalhes internos;
- navegador nunca contém chave do provedor;
- testes unitários, de contrato, Playwright e smoke test opt-in têm resultados registrados;
- o README explica execução, variáveis vazias, limitações, custos, dados sintéticos e roteiro de demonstração.

## Condições para evolução futura

Uma integração com a Agenda real exigirá uma nova decisão de produto e arquitetura, incluindo autenticação concluída, contexto efetivo de organização/unidade, autorização server-side, entidades reais de Agenda, avaliação de privacidade para dados identificáveis, política de retenção/logs, avaliação do fornecedor, testes de concorrência e validação final do domínio. Este MVP não resolve nem antecipa essas decisões.
