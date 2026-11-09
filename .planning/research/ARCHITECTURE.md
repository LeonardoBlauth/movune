# Pesquisa de arquitetura - Movune V1

## Limite de sistema

```text
Aplicação web
  -> API Movune
      -> banco relacional
      -> armazenamento privado de documentos
      -> jobs e integrações opcionais futuras
```

## Responsabilidades

- A aplicação web apresenta contexto, preserva rascunhos e antecipa erros quando possível.
- A API aplica identidade, escopo de organização/unidade, autorização e regras de negócio finais.
- O banco preserva fatos operacionais, clínicos e financeiros sem colapsar seus significados.
- O armazenamento de documentos clínicos precisa de autorização do servidor e auditoria de acesso.

## Ordem de construção

1. Fundação de identidade, organização, unidade e permissão.
2. Cliente e contexto administrativo.
3. Agenda, recursos, conflitos e recorrência.
4. Fisioterapia e Pilates como módulos com consequências próprias.
5. Planos, pagamentos e financeiro básico.
6. Refinamento transversal de experiência, auditoria e preparação do piloto.

## Regra de desenho

Agenda, presença, evolução, consumo, reposição e pagamento são eventos distintos. Modelos e APIs devem representar essa separação desde a primeira fatia.
