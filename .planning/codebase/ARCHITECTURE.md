# Arquitetura do protótipo

**Data da análise:** 2026-11-09  
**Escopo:** organização atual do protótipo e não a arquitetura alvo da V1.

## Forma geral

`movune-dashboard/app/page.tsx` é a superfície principal. Ele mantém o estado local da aplicação e compõe Dashboard, Agenda, Clientes, contexto do cliente, Clínico e Financeiro.

```text
page.tsx
  ├── dados sintéticos e estado local React
  ├── helpers de domínio puros em app/*.mjs
  ├── estilos em CSS local
  └── testes de regra e de renderização
```

## Módulos de regra

- Agenda e agendamento: `booking-flow.mjs`, `agenda-policy.mjs`, `appointment-context.mjs`, `attendance-flow.mjs` e `appointment-exceptions.mjs`.
- Cliente: `client-registration.mjs`, `client-list.mjs`, `client-context.mjs` e `client-operational-summary.mjs`.
- Fisioterapia: `physiotherapy-clinical.mjs` e `physiotherapy-finance.mjs`.
- Financeiro: `finance-ledger.mjs`, `client-finance-view.mjs` e `operational-table.mjs`.
- Preferências e tempo sintético: `visual-preferences.mjs` e `prototype-timeline.mjs`.

## Fluxo de dados atual

1. `page.tsx` cria cenários sintéticos e estado em memória.
2. Helpers puros calculam elegibilidade, filtros, status, totais e consequências visíveis.
3. A página atualiza o estado local após a interação.
4. Recarregar restaura o cenário inicial; não há persistência de usuário ou clínica.

## Arquitetura alvo ainda não implementada

O alvo aprovado é Web → API Movune → banco, jobs, storage e integrações opcionais. A API deve ser a autoridade para regras, autorização, persistência e auditoria. O protótipo não deve ser remodelado como se fosse essa camada de produção.

---
*Análise do código atual: 2026-11-09.*
