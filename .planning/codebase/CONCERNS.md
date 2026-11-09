# Pontos de atenção

**Data da análise:** 2026-11-09

## Limites estruturais

1. O protótipo é essencialmente um componente React grande em `app/page.tsx`, com estado local e dados sintéticos. Ele não deve virar diretamente o núcleo da V1.
2. Não há API, banco, autenticação ou autorização efetiva. Qualquer comportamento de permissão atual é demonstrativo.
3. Recarregar a página restaura o cenário sintético; não existe histórico persistido nem trilha de auditoria real.

## Riscos funcionais se copiados para produção

- Conflitos de Agenda e capacidade precisam de validação transacional no servidor, não apenas de feedback local.
- Pagamentos, consumo, reversões, reposições e histórico clínico exigem registros imutáveis ou auditáveis.
- Documentos clínicos demandam controle de acesso, armazenamento privado, validação de tipo/tamanho e política de retenção.
- O uso visual de estado local não garante isolamento entre organizações ou unidades.

## Dívida de código do protótipo

- `app/page.tsx`, `app/shell.css` e `app/refinement.css` têm alta densidade e dificultam evolução modular.
- Há arquivos e pacotes de publicação gerados no repositório, que podem interferir em verificações globais como lint.
- Não foi encontrada automação de CI no repositório.

## Prioridade recomendada

Antes de criar novas superfícies, definir a fundação de identidade, contexto organizacional, permissão, modelo de dados e auditoria. Depois implementar fluxos completos em fatias verticais com testes de API e interface.

---
*Análise do código atual: 2026-11-09.*
