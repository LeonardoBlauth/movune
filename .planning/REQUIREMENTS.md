# Requirements: Movune V1

**Defined:** 2026-11-09  
**Core Value:** Permitir que a profissional conduza o ciclo diário de atendimento com poucos passos, contexto claro e histórico preservado.

## v1 Requirements

### Foundation and access

- [ ] **FOUND-01**: A equipe define e documenta a arquitetura, a pilha e os contratos iniciais antes de persistir dados clínicos ou financeiros.
- [ ] **AUTH-01**: Um usuário entra por ativação vinculada a uma organização, sem cadastro público avulso.
- [ ] **AUTH-02**: Um usuário autenticado pode iniciar sessão, recuperar acesso e encerrar ou revogar sessões conforme sua autorização.
- [ ] **ACCESS-01**: Toda leitura e escrita é avaliada por organização, clínica/unidade, módulo, permissão e responsabilidade efetivos.
- [ ] **ACCESS-02**: A interface mostra contexto de unidade e nunca expõe uma ação ou dado fora da autorização efetiva.

### Clients

- [x] **CLIENT-01**: Um usuário cria um cliente por cadastro progressivo com revisão de duplicidade por documento, telefone e e-mail.
- [ ] **CLIENT-02**: Um usuário inicia cadastro contextual da Agenda sem perder o rascunho e só cria cliente e ocorrência na confirmação final.
- [x] **CLIENT-03**: Um usuário autorizado consulta um contexto único de cliente com os dados administrativos pertinentes; contextos de Agenda, atividades, clínica e Financeiro são acrescentados somente com seus módulos autoritativos.

### Agenda

- [ ] **AGENDA-01**: Um usuário autorizado consulta Agenda por semana, dia, profissional, sala/recurso e modalidade dentro da unidade atual.
- [ ] **AGENDA-02**: Um usuário cria ou remarca uma ocorrência preservando o rascunho e recebendo conflito explícito de profissional, sala ou recurso.
- [ ] **AGENDA-03**: A API impede confirmação concorrente de ocorrências que disputam recurso limitado ou capacidade já ocupada.
- [ ] **AGENDA-04**: Um usuário configura recorrência finita com prévia, datas, escopo de edição e horários próprios por dia da semana quando aplicável.
- [ ] **AGENDA-05**: Cancelamento libera disponibilidade, preserva histórico e mantém a consequência de sessão separada.

### Physiotherapy

- [ ] **PHYSIO-01**: Um usuário agenda Fisioterapia individual sob plano, pacote ou atendimento avulso autorizado, sem inferir cobrança ou consumo.
- [ ] **PHYSIO-02**: O sistema avalia frequência e créditos por consequências aplicáveis e bloqueia confirmação quando a oferta estiver integralmente alocada ou consumida.
- [ ] **PHYSIO-03**: Um usuário autorizado registra presença, ausência, falta, consumo e reposição com a política e justificativas aplicáveis.
- [ ] **PHYSIO-04**: Um profissional autorizado registra anamnese, evolução e dor de Fisioterapia com histórico, adendos e acesso clínico restrito.

### Pilates

- [ ] **PILATES-01**: Um usuário cria e consulta uma turma coletiva de Pilates com capacidade máxima de quatro e reservas individuais.
- [ ] **PILATES-02**: O sistema favorece turma existente com vaga, impede reserva duplicada e preserva estado e consequência de cada participante.
- [ ] **PILATES-03**: Um usuário autorizado registra interesse quando a turma está cheia e toma manualmente a decisão de reservar vaga, manter espera ou remover interesse.

### Offers and finance

- [ ] **OFFER-01**: Um administrador mantém catálogo de planos e pacotes por modalidade, arquiva ofertas sem alterar associações históricas e atribui no máximo uma oferta ativa por modalidade ao cliente.
- [ ] **OFFER-02**: Um usuário autorizado atribui, renova ou reativa oferta predefinida, preservando datas, condições e histórico da associação.
- [ ] **FIN-01**: Um usuário autorizado registra pagamento completo com método e data efetiva, sem associar pagamento automaticamente a atendimento, consumo ou evolução.
- [ ] **FIN-02**: A clínica consulta pagamentos registrados, vencimentos e pendências no contexto do cliente e em uma lista financeira autorizada.
- [ ] **FIN-03**: Um administrador corrige ou reverte pagamento e consumo dentro das regras, sempre com justificativa e histórico preservado.
- [ ] **FIN-04**: Um usuário autorizado cria e encerra despesa mensal recorrente sem apagar lançamentos já gerados.

### Quality and pilot readiness

- [ ] **AUDIT-01**: Operações sensíveis preservam ator, data, justificativa quando necessária e estado anterior em histórico autorizado.
- [ ] **DOC-01**: PDFs clínicos são privados, validados, vinculados ao contexto autorizado e nunca expostos por URL pública previsível.
- [ ] **UX-01**: A experiência web é responsiva, acessível por teclado, legível com texto ampliado e comunica estado por mais de cor.
- [ ] **UX-02**: Cada área principal usa cabeçalho operacional consistente, uma ação primária clara, contexto preservado e divulgação progressiva.
- [ ] **UX-03**: O Dashboard apresenta uma única fila priorizada de atenção que encaminha cada item ao contexto responsável, sem duplicar áreas de trabalho.
- [ ] **QUALITY-01**: Cada fatia possui testes de domínio, API e interface proporcionais ao risco, além de validações de build e segurança aplicáveis.

## v2 Requirements

- **INT-01**: A clínica conecta WhatsApp ou Google Calendar como integração opcional e recuperável.
- **REPORT-01**: Usuários autorizados consultam relatórios operacionais e financeiros avançados.
- **CRM-01**: A organização administra relacionamento comercial fora do contexto de paciente.
- **NATIVE-01**: Usuários utilizam aplicativo móvel nativo.
- **AI-01**: Profissionais usam assistência por IA em documentação clínica.
- **SPECIALTY-01**: A organização habilita uma nova especialidade após descoberta específica.

## Out of Scope

| Feature | Reason |
| --- | --- |
| Promoção automática de lista de espera | A reserva de vaga é uma decisão humana na V1. |
| Conversão automática de frequência excedida | Não há regra aprovada para criar atendimento avulso, cobrança ou exceção automática. |
| Integração externa obrigatória | A operação local não pode depender de WhatsApp, Google Calendar ou provedor de pagamento. |
| CRM, recibos e relatório avançado | Não são necessários para substituir os controles manuais do piloto. |
| App nativo, IA clínica, Home Care e novas especialidades | Exigem descoberta e decisão de produto próprias. |

## Traceability

| Requirement | Phase | Status |
| --- | --- | --- |
| FOUND-01, AUTH-01, AUTH-02, ACCESS-01, ACCESS-02 | Phase 1 | Pending |
| CLIENT-01, CLIENT-03 | Phase 2 | Complete — 2026-11-15 |
| CLIENT-02 | Phase 3 | Pending — cadastro contextual confirma cliente e ocorrência juntos |
| AGENDA-01, AGENDA-02, AGENDA-03, AGENDA-04, AGENDA-05 | Phase 3 | Pending |
| PHYSIO-01, PHYSIO-02, PHYSIO-03, PHYSIO-04 | Phase 4 | Pending |
| PILATES-01, PILATES-02, PILATES-03 | Phase 5 | Pending |
| OFFER-01, OFFER-02, FIN-01, FIN-02, FIN-03, FIN-04 | Phase 6 | Pending |
| AUDIT-01, DOC-01, UX-01, UX-02, UX-03, QUALITY-01 | Phase 7 | Pending |

**Coverage:**
- v1 requirements: 32 total
- mapped to phases: 32
- unmapped: 0 ✓

---
*Requirements defined: 2026-11-09*  
*Last updated: 2026-11-15 after Phase 2 reconciliation*
