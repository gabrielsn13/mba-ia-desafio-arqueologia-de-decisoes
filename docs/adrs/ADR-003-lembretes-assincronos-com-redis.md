---
status: Accepted
date: 2020-02-12
relations: []
---

# ADR-003: Lembretes assíncronos com Redis

## Contexto e problema

O envio síncrono de lembretes passou de segundos para cerca de 14 minutos. Como o scheduler executava o comando a cada dez minutos, duas execuções sobrepostas selecionavam os mesmos agendamentos e pacientes recebiam lembretes duplicados.

## Opções consideradas

- **Redis e um worker dedicado.** Escolhido por não acrescentar polling e locks recorrentes à tabela do PostgreSQL e por já ser compatível com Laravel.
- **Fila em tabela no PostgreSQL.** Descartada pelo polling e pela carga esperada no banco, além da dúvida sobre o schema em que ficaria a fila.
- **SQS.** Considerado, mas descartado porque o sistema ainda não operava na AWS.
- **Manter o envio síncrono com trava de sobreposição.** Resolve apenas a duplicidade; os atrasos continuariam.

## Decisão

Separar seleção de agendamentos e envio: um comando `lembretes:enfileirar` roda no scheduler e cria um job por lembrete. Os jobs usam Redis na fila `notificacoes` e são processados por um worker dedicado.

## Consequências

### Positivas

- O enfileiramento caiu de 14 minutos para cerca de três segundos, segundo o registro do time.
- O envio lento deixou de bloquear a seleção dos próximos lembretes.
- A fila e o processamento ficaram dissociados do ciclo do scheduler.

### Negativas

- A infraestrutura ganhou Redis, um processo de worker e o risco de redelivery.
- Foi necessária uma trava por agendamento para evitar duplicação durante atrasos.

## Evidências

- Discussão e decisão em 2020-02-11 e 2020-02-12: `contexto/slack/arquitetura.md`.
- Commit `e4cf1d5` (`redis e worker no docker-compose`), arquivo `docker-compose.yml`.
- Commit `2fb26b9` (`job de envio do lembrete`), arquivo `app/Jobs/EnviarLembreteAgendamento.php`.
- Commit `d79772d` (`lembretes:enviar vira lembretes:enfileirar`), arquivo `app/Console/Commands/EnfileirarLembretes.php`.

