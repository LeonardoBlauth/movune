# Estrutura do repositório

**Data da análise:** 2026-11-09

## Diretórios principais

```text
docs/                         fontes de verdade do produto, design e arquitetura
assets/                       ativos de marca e referências visuais
movune-dashboard/             protótipo web atual
  app/                        página, regras locais, estilos e testes unitários
  test/                       testes Playwright de fluxos de interface
  public/                     ativos estáticos do protótipo
  components/, hooks/, lib/   estruturas auxiliares do template atual
src/, test/                   materiais fora do dashboard; revisar antes de reutilizar
```

## Pontos de entrada relevantes

- `movune-dashboard/app/page.tsx`: composição da experiência e cenários sintéticos.
- `movune-dashboard/app/layout.tsx`: estrutura de documento e metadados.
- `movune-dashboard/vite.config.ts`: preview e build.
- `movune-dashboard/package.json`: comandos e dependências.
- `docs/product/`: definição normativa do comportamento de produto.

## Convenção de arquivos

- Helpers de regra vivem em `app/<domínio>.mjs`.
- Cada helper tem teste adjacente `app/<domínio>.test.mjs`.
- Testes de interação entre telas vivem em `movune-dashboard/test/*.spec.mjs`.
- CSS é organizado por responsabilidade visual, com `shell.css` concentrando grande parte da interface.

## Atenção para evolução

`page.tsx` e `shell.css` são arquivos grandes. A V1 real deve separar recursos por contexto e não ampliar esse ponto único de composição.

---
*Análise do código atual: 2026-11-09.*
