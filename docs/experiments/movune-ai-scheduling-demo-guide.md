# Roteiro de demonstração — Movune AI (modo sem custo)

**Status:** roteiro para o estado local determinístico em 12 de novembro de 2026.

Este roteiro demonstra a arquitetura e a experiência de revisão do Assistente de Agenda. Ele não deve ser usado para afirmar que o Movune já interpretou linguagem natural por meio de um LLM real: a integração OpenAI está preparada, mas permanece desativada até que haja crédito deliberadamente adquirido.

## Objetivo demonstrável

Demonstrar que o Movune separa uma interpretação estruturada de uma decisão operacional:

```text
texto sintético
→ contrato OpenAPI tipado
→ API local
→ resultado estruturado validado
→ disponibilidade sintética determinística
→ revisão humana
→ prévia sem gravação
```

Não demonstrar como concluído:

- interpretação semântica de uma mensagem arbitrária;
- integração real com OpenAI;
- agenda, pessoas ou disponibilidade reais;
- criação, confirmação ou persistência de agendamento.

## Preparação local

Use dois terminais, cada um apontando para o respectivo worktree de demonstração.

1. Na API (`movune-api-ai-demo`), inicie o modo determinístico:

   ```powershell
   $env:MOVUNE_HTTP_HOST='127.0.0.1'
   $env:MOVUNE_HTTP_PORT='3000'
   $env:MOVUNE_AI_SCHEDULING_PROVIDER='deterministic'
   pnpm exec tsx src/main.ts
   ```

2. No Web (`movune-app-ai-demo`), execute:

   ```powershell
   pnpm dev
   ```

3. Abra o endereço local informado pelo Vite. Confirme que a Agenda e o botão **Abrir assistente de IA** estão visíveis.

Não configure `MOVUNE_OPENAI_API_KEY` nem `MOVUNE_OPENAI_MODEL` para esta demonstração.

## Roteiro de 3 a 5 minutos

### 1. Problema — 30 segundos

> Uma recepcionista recebe uma solicitação de agenda em linguagem natural. O trabalho difícil não é apenas entender o texto: também é respeitar pessoas, modalidade, recorrência, recursos, capacidade e regras da clínica. O assistente foi desenhado para organizar a solicitação para revisão, sem decidir ou confirmar sozinho.

### 2. Abrir o assistente — 30 segundos

1. Abra a Agenda.
2. Clique em **Abrir assistente de IA**.
3. Mostre o aviso de demonstração local.

> Nesta versão, o fluxo está intencionalmente em modo determinístico e usa apenas dados fictícios. Isso permite validar o contrato, a interface e as proteções sem enviar dados a um fornecedor externo.

### 3. Solicitação e revisão — 90 segundos

Digite a mensagem sintética abaixo:

```text
Quero agendar Ana Fictícia para Pilates às terças e quintas depois das 17h durante dois meses.
```

1. Clique em **Interpretar solicitação**.
2. Mostre a modalidade, a pessoa, a recorrência e as alternativas retornadas.
3. Selecione uma alternativa.
4. Clique em **Ver prévia de agendamento**.
5. Destaque o texto **Nenhum agendamento foi criado**.

> A tela não confirma um horário. Ela apresenta uma prévia revisável. A confirmação pertence ao fluxo convencional de Agenda, que continua responsável pelas regras de domínio.

### 4. Separação de responsabilidades — 60 segundos

Mostre ou explique o fluxo abaixo:

```text
Web React
→ cliente gerado a partir de OpenAPI
→ endpoint da API local
→ porta LlmProvider
→ validação por schema
→ DemoAvailabilityProvider
→ sugestões de revisão somente
```

> O provedor de interpretação não é uma fonte de verdade para disponibilidade. Ele não acessa banco, não executa SQL, não escolhe pacientes ambíguos e não cria reservas. A disponibilidade vem de um componente determinístico; a pessoa usuária continua no controle.

### 5. Limite atual e evolução — 30 segundos

> O adaptador para a OpenAI Responses API já está isolado no backend e o contrato continua o mesmo. Porém, não ativamos crédito nem fizemos uma chamada real. Portanto, este é um protótipo de arquitetura e experiência, não uma validação concluída de IA em produção. O próximo passo, quando houver orçamento, é um smoke test com dados sintéticos e limite de gasto explícito.

## Perguntas prováveis

| Pergunta | Resposta objetiva |
| --- | --- |
| “A IA cria o agendamento?” | Não. Ela apenas retorna uma estrutura para revisão; não há rota de escrita neste experimento. |
| “Ela recebe a agenda inteira?” | Não. O desenho limita o LLM ao texto sintético da solicitação. Disponibilidade e regras ficam na API determinística. |
| “Por que usar IA?” | Para transformar texto livre em uma estrutura revisável. A parte sensível e operacional continua determinística. |
| “Já está pronto para clínicas?” | Não. É um experimento local com dados sintéticos, sem autenticação de produção, agenda real ou integração real com LLM validada. |
| “O que falta para ativar o LLM?” | Crédito deliberadamente aprovado, chave somente no ambiente da API e um smoke test sintético, sem dados reais. |

## Checklist antes de apresentar

- [ ] API local em `127.0.0.1:3000` no modo `deterministic`.
- [ ] Web local iniciado e conectado à API local.
- [ ] Nenhuma variável `MOVUNE_OPENAI_*` preenchida.
- [ ] Mensagem sintética copiada para colar.
- [ ] Aviso de revisão humana e **Nenhum agendamento foi criado** visíveis.
- [ ] Nenhuma captura, registro ou dado real de clínica aberto durante a apresentação.

## Evidências técnicas atuais

- testes Playwright do Web: 6 aprovados;
- typecheck e build do Web: aprovados;
- testes focados da API para contrato, schemas, provedores e runtime local: 13 aprovados.

Os testes de integração da API que usam PostgreSQL via Testcontainers ainda dependem de um runtime Docker acessível no ambiente que executar a suíte. Essa dependência é independente do fluxo demonstrativo sem custo.
