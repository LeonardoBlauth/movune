# Testes e verificação

**Data da análise:** 2026-11-09

## Cobertura existente

- Testes de unidade e regra estão em `movune-dashboard/app/*.test.mjs`.
- Eles cobrem Agenda, reservas coletivas, lista de espera, frequência, atendimento, evolução clínica, pagamento, tabelas, responsividade e foco de overlays.
- Testes Playwright em `movune-dashboard/test/agenda-operational-flows.spec.mjs` e `test/finance-details-pointer.spec.mjs` verificam fluxos de interface críticos.

## Comandos observados

- Regras: `node --test app/*.test.mjs` a partir de `movune-dashboard/`.
- Build: `npm run build`.
- Interface: `npx playwright test test/<arquivo>.spec.mjs` quando o navegador estiver disponível.
- Lint e formatação: `npm run lint` e `npm run format`.

## Características do modelo atual

- Os testes validam um protótipo em memória; eles não comprovam persistência, concorrência, autorização no servidor nem isolamento por organização.
- A referência de tempo é fixa, o que torna os cenários de demonstração reprodutíveis.
- Parte dos testes de renderização inspeciona o texto-fonte do componente; a V1 deve privilegiar testes de comportamento e contratos de API onde isso reduzir fragilidade.

## Lacunas para V1

- Contratos e testes de API.
- Testes de autorização por organização, clínica/unidade e permissão.
- Integração com banco e auditoria.
- Concorrência para conflitos de Agenda e capacidade.
- Pipeline automatizado de build, testes e verificações de segurança.

---
*Análise do código atual: 2026-11-09.*
