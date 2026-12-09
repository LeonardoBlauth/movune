# Pesquisa de riscos - Movune V1

## Riscos críticos

1. Transformar o estado local do protótipo em banco de produção. Isso perde concorrência, auditoria e autorização.
2. Contar registros de Agenda para definir uso de plano. A frequência depende de presença, consumo, cancelamento e reposição.
3. Tratar uma turma de Pilates como quatro atendimentos sobrepostos. A turma é uma ocorrência coletiva com estados individuais.
4. Inferir pagamento, consumo, evolução ou reposição a partir de um único clique sem regra explícita.
5. Usar visibilidade de botão como autorização. O servidor deve validar todo acesso e operação sensível.
6. Armazenar documentos clínicos com URLs públicas ou sem contexto de organização e permissão.

## Prevenções

- fatias verticais com regra de domínio e teste de API antes da tela final;
- modelo de auditoria desde as primeiras operações sensíveis;
- testes de concorrência para recursos, capacidade e pagamento;
- critérios de interface: uma ação primária, contexto preservado, estados explicativos e navegação móvel real;
- não construir integrações nem automações antes do ciclo local estar estável.
