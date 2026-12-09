# Stack do código atual

**Data da análise:** 2026-11-09  
**Escopo:** protótipo atual; não representa a arquitetura da V1 em produção.

## Runtime e aplicação

- O protótipo está em `movune-dashboard/` e usa Node.js 22 ou superior, conforme `movune-dashboard/package.json`.
- A interface é React 19 com TypeScript estrito e JSX, concentrada em `movune-dashboard/app/page.tsx`.
- O build é executado por Vinext/Vite: `npm run build` chama `vinext build`.
- A hospedagem de preview é preparada por Cloudflare/Vite em `movune-dashboard/vite.config.ts`.

## Interface

- Estilos principais usam CSS próprio em `app/globals.css`, `app/shell.css` e `app/refinement.css`.
- Tailwind está instalado, assim como Base UI, shadcn, Lucide, date-fns e Recharts.
- Os componentes visuais atuais usam principalmente JSX e CSS local, não uma biblioteca de componentes consolidada.
- Os tokens visuais são variáveis CSS distribuídas principalmente em `app/shell.css`.

## Ferramentas de qualidade

- Testes de regra usam o test runner nativo do Node em `app/*.test.mjs`.
- Fluxos críticos de interface usam Playwright em `test/*.spec.mjs`.
- Formatação e lint usam `oxfmt` e `oxlint`; o lint global pode ser afetado por artefatos gerados de publicação.
- Não há configuração de CI encontrada na raiz ou no projeto do dashboard.

## Limite arquitetural

- Não há backend de domínio, banco de dados de aplicação, autenticação real ou API de negócio.
- A configuração de D1/R2 em `vite.config.ts` é um binding de ambiente de preview com identificador placeholder, não uma persistência funcional do produto.
- A V1 deve escolher sua pilha definitiva conforme `docs/architecture/technical-foundations.md`, em vez de promover este stack de protótipo automaticamente.

---
*Análise do código atual: 2026-11-09.*
