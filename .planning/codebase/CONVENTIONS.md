# Convenções observadas

**Data da análise:** 2026-11-09

## Regras de produto

- Regras que podem ser verificadas são extraídas de `page.tsx` para helpers puros em `app/*.mjs`.
- Cada comportamento de regra tem cobertura adjacente com `node:test` e `assert`.
- Cenários da interface usam dados sintéticos determinísticos ancorados em `prototype-timeline.mjs`.
- O código evita inferir consequências clínicas, financeiras e de agenda umas das outras sem regra explícita.

## Interface

- Rótulos da interface do protótipo são em português do Brasil.
- Acessibilidade é tratada por foco visível, semântica de controles e gerenciamento de foco em overlays.
- Estados operacionais usam texto além de cor.
- CSS usa variáveis semânticas e media queries para adaptar a interação móvel.

## Estilo de código

- TypeScript é usado no componente React; módulos de regra usam JavaScript ESM.
- Nomes de helpers descrevem a regra de negócio: `evaluatePhysiotherapyAvailability`, `reservePilatesWaitingInterest` e semelhantes.
- Testes exercitam comportamento observável, incluindo verificações de origem do componente para regressões de renderização.

## Recomendação para V1

Manter a separação entre UI e regras, mas substituir os dados locais por contratos de API, tipos de domínio compartilhados e políticas aplicadas no servidor.

---
*Análise do código atual: 2026-11-09.*
