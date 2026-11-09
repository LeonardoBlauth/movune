# Pesquisa de stack - Movune V1

## Decisão de partida

O produto não deve herdar automaticamente o runtime do protótipo. A direção aprovada é uma aplicação web independente de uma API, com a API responsável por regras, autorização, persistência e auditoria.

## Critérios de seleção

- suporte a aplicação web responsiva, formulários clínicos, tabelas e Agenda densa;
- backend com validação transacional de conflitos, capacidade e regras financeiras;
- banco relacional com isolamento por organização e auditoria de fatos sensíveis;
- armazenamento privado para PDFs clínicos, com autorização por objeto;
- testes de domínio, API, interface e acessibilidade;
- equipe pequena precisa conseguir desenvolver e manter a solução.

## Direção recomendada para a fase de fundação

Selecionar explicitamente frontend, backend, banco, autenticação, armazenamento e hospedagem antes de criar os primeiros dados persistentes. A escolha deve ser feita contra os critérios acima, em vez de ser implícita no código do protótipo.

## Não decidido

- framework de frontend e backend;
- banco, provedor de infraestrutura e modelo de armazenamento;
- biblioteca de autenticação;
- biblioteca de componentes e estratégia de estilo final.

Essas decisões são pré-requisito da primeira fase, não um motivo para adiar o roteiro inteiro.
