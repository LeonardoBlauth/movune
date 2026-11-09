# Integrações e serviços externos

**Data da análise:** 2026-11-09  
**Escopo:** integrações efetivamente presentes no código do protótipo.

## Serviços observados

- `@openai/sites-vite-plugin` aparece em `movune-dashboard/vite.config.ts` para o ambiente de criação/publicação do site.
- `@cloudflare/vite-plugin` e Wrangler configuram o runtime de preview local e artefatos de deploy.
- `d1` e `r2` são lidos de `.openai/hosting.json`, mas o código usa um identificador de banco placeholder e não contém modelos, migrações ou acesso de domínio.
- Playwright é usado somente para regressão de interface local.

## O que não existe no protótipo

- Não há cliente HTTP de negócio, rotas de API ou contrato frontend–backend.
- Não há integração de pagamento, mensageria, calendário, e-mail, armazenamento clínico ou webhook.
- Não há provedor de autenticação, sessão, autorização, telemetria ou monitoramento.
- Não há chaves de produção ou variáveis de ambiente de aplicação versionadas; `.env*` é ignorado em `movune-dashboard/.gitignore`.

## Implicação para V1

As integrações opcionais — WhatsApp, Google Calendar e pagamentos — permanecem fora da primeira implementação, salvo decisão explícita documentada. A V1 precisa primeiro de uma API própria, persistência e contexto de organização antes de conectar serviços externos.

## Regras de segurança relevantes

- A interface não é uma fronteira de autorização.
- Qualquer armazenamento futuro de anamnese assinada exige autorização no servidor, contexto de organização/unidade e URLs não públicas, conforme `docs/architecture/technical-foundations.md`.
- Um resultado local não deve depender do sucesso de uma integração externa.

---
*Análise do código atual: 2026-11-09.*
