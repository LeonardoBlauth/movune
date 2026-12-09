# Movune V1

## What This Is

Movune será uma aplicação web de gestão operacional para uma clínica de Fisioterapia e Pilates. A primeira versão substituirá controles manuais da operação inicial, começando por uma única usuária — a mãe do responsável pelo projeto — sem antecipar integrações, especialidades ou automações que ainda não foram validadas.

O repositório já contém um protótipo rico para validar fluxos, estados e arquitetura de interface. Ele é referência de decisão e experiência, não uma implementação de produção.

## Core Value

Permitir que a profissional conduza o ciclo diário de atendimento — cliente, agenda, atendimento, plano e pagamento — com poucos passos, contexto claro e sem perder o histórico ou confundir consequências clínicas, operacionais e financeiras.

## Business Context

- **Cliente inicial**: uma clínica pequena de Fisioterapia e Pilates, inicialmente operada por uma única profissional.
- **Usuária inicial**: a mãe do responsável pelo projeto; a validação de uso real começa na V1, não no protótipo.
- **Modelo comercial**: SaaS B2B modular; detalhes de aquisição, preço e cobrança ainda não estão definidos.
- **Medida inicial de sucesso**: a clínica consegue substituir seus controles manuais no ciclo operacional essencial, sem criar retrabalho ou perda de contexto.

## Requirements

### Validated no protótipo — não são entrega de produção

- ✓ Navegação responsiva, contexto de unidade e áreas principais de operação — demonstrados no protótipo.
- ✓ Agenda compartilhada com conflitos visíveis, atendimentos individuais e turmas coletivas de Pilates — demonstrados no protótipo.
- ✓ Estados essenciais de Fisioterapia, Pilates, planos, lista de espera e Financeiro básico — demonstrados no protótipo.
- ✓ Padrões de interface, acessibilidade por teclado e fluxos móveis prioritários — validados internamente no protótipo.

### Active

- [ ] Definir e implementar a fundação segura de organização, unidade, usuários, sessões e permissões.
- [ ] Implementar clientes e prontuário de Fisioterapia com persistência, autorização e histórico.
- [ ] Implementar Agenda com API autoritativa, recursos limitados, conflitos e recorrência finita.
- [ ] Implementar os ciclos de Fisioterapia: presença, ausência, falta, consumo, reposição e evolução clínica.
- [ ] Implementar os ciclos coletivos de Pilates: reservas individuais, capacidade, espera e decisão manual de vaga.
- [ ] Implementar planos, pacotes, pagamentos pendentes e histórico financeiro básico rastreável.
- [ ] Entregar uma experiência web responsiva, acessível e consistente com a direção visual validada.
- [ ] Aplicar critérios transversais de qualidade: cabeçalho operacional consistente, uma fila única e acionável de atenção no Dashboard, leitura temporal enxuta na Agenda, estados explicativos, tipografia disciplinada e microinterações discretas.

### Out of Scope

- WhatsApp, Google Calendar e automações externas — não são necessários para validar a operação local inicial.
- CRM, recibos, relatórios avançados e gestão financeira avançada — não pertencem ao ciclo essencial inicial.
- Aplicativos nativos — a V1 será web responsiva.
- IA clínica, Home Care, APIs públicas e novas especialidades — precisam de descoberta e decisão próprias.
- Promoção automática na lista de espera de Pilates — a decisão é humana na V1.
- Conversão automática de frequência excedida em atendimento avulso ou nova cobrança — comportamento não aprovado.

## Context

- As fontes normativas estão em `docs/product/`, `docs/design/` e `docs/architecture/`.
- O mapeamento do protótipo atual está em `.planning/codebase/`.
- O protótipo concentra boa parte da experiência em `movune-dashboard/app/page.tsx`, com regras puras e cenários sintéticos adjacentes.
- O alvo técnico aprovado separa aplicação web e API; o servidor será a autoridade de domínio, autorização, persistência e auditoria.
- A V1 usará aplicação Web React + Vite com TypeScript estrito e uma API NestJS com adaptador Fastify, também em TypeScript estrito. A API será um monólito modular, com PostgreSQL/Drizzle, OpenAPI contract-first, infraestrutura CDK/ECS/Fargate e fronteiras explícitas de autorização e auditoria. A V1 não deve simplesmente transformar o protótipo atual em produção.

## Constraints

- **Escopo**: Fisioterapia e Pilates apenas — não inferir comportamento de outras especialidades.
- **Segurança**: isolamento por organização e permissão no servidor — a UI não é a fronteira de segurança.
- **Dados clínicos**: histórico, correções, acesso e documentos precisam ser auditáveis e autorizados.
- **Produto**: agenda, presença, evolução, consumo, reposição e pagamento permanecem fatos separados, salvo regra documentada.
- **Experiência**: a interface deve priorizar poucos passos, contexto preservado, acessibilidade e uso móvel real.
- **Entrega**: construir em fatias verticais verificáveis, não como um conjunto de telas desacopladas.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Começar com uma única usuária operacional | Permite validar a V1 no fluxo real da clínica antes de ampliar papéis e complexidade | — Pending |
| Construir V1 como web responsiva | Cobre o uso móvel sem criar prematuramente um aplicativo nativo | ✓ Good |
| Manter o protótipo como referência, não como backend | Ele valida experiência, mas não oferece persistência, segurança ou autoridade de domínio | ✓ Good |
| Pilates coletivo limitado a quatro participantes | Regra operacional validada para o piloto | ✓ Good |
| Lista de espera sem promoção automática | A decisão sobre vaga continua humana e rastreável | ✓ Good |
| Bloquear agendamento quando plano ou pacote estiver alocado | Evita inferir atendimento avulso, cobrança ou exceção não aprovada | ✓ Good |
| Evoluir a interface por clareza operacional, não por novos recursos | Referências externas reforçam hierarquia, consistência e contexto; não justificam copiar identidade ou ampliar escopo | ✓ Good |
| Dashboard mantém uma única fila priorizada de atenção | Evita blocos concorrentes e leva cada pendência ao contexto onde ela é resolvida | — Pending |

## Evolution

Este documento evolui nas transições de fase e de marco.

**Após cada transição de fase:**
1. Mover requisitos validados para a seção correta, sem chamar protótipo de produção.
2. Registrar requisitos novos ou invalidados.
3. Registrar decisões que afetem escopo, segurança ou arquitetura.
4. Confirmar que a descrição do produto continua fiel ao projeto.

**Após cada marco:**
1. Revisar valor central, escopo e exclusões.
2. Revisar a adequação do piloto e das decisões de produto.
3. Atualizar o contexto técnico e as restrições reais.

---
*Last updated: 2026-11-09 after initialization.*
