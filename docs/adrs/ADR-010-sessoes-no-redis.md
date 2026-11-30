---
status: Accepted
date: 2021-08-17
relations:
  - "depends on [ADR-008](ADR-008-execucao-em-infraestrutura-aws-com-balanceamento.md)"
---

# ADR-010: Sessões no Redis

## Contexto e problema

Com duas instâncias atrás de balanceador, usuários eram deslogados quando uma requisição chegava à instância que não tinha o arquivo local de sessão.

## Opções consideradas

- **Sessões compartilhadas no Redis já usado pelo sistema.** Escolhido por aproveitar a infraestrutura existente e permitir leitura por qualquer instância.
- **Sessões locais com afinidade de carga.** A fonte não registra essa alternativa nem critérios para adotá-la.
- **Sessões no banco.** Não consta como opção avaliada.

## Decisão

Configurar Redis como driver de sessão da aplicação.

## Consequências

### Positivas

- Requisições podem ser distribuídas entre instâncias sem perda da sessão.
- A aplicação reutiliza o Redis já empregado para cache e fila.

### Negativas

- A disponibilidade do login passou a depender do serviço de Redis.
- **Needs Input:** não há registro de política de failover, persistência ou expiração administrativa além da configuração do Laravel.

## Evidências

- Discussão em 2021-08-10: `contexto/slack/arquitetura.md`.
- Commit `4e96d46` (`feat: sessões no redis`), arquivo `config/session.php`.
- Estado atual: `config/session.php` e `.env.example`.

