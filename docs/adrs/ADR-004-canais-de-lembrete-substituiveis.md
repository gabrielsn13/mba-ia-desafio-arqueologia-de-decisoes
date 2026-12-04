---
status: Accepted
date: 2020-03-10
relations:
  - "amended by [ADR-013](ADR-013-whatsapp-com-fallback-para-sms.md)"
---

# ADR-004: Canais de lembrete substituíveis

## Contexto e problema

As clínicas deixaram de usar e-mail como único canal de lembrete e já antecipavam o uso de outros meios, inclusive WhatsApp. O job de envio precisava trocar de provedor sem ser reescrito.

## Opções consideradas

- **Uma interface `CanalLembrete`, com implementações por provedor.** Escolhida para isolar o job das APIs externas.
- **Chamar cada provedor diretamente no job.** Descartada implicitamente pela necessidade de preservar o job quando novos canais fossem adicionados.

## Decisão

Fazer o job depender da interface `CanalLembrete` e encapsular cada integração externa em uma implementação própria.

## Consequências

### Positivas

- O job não precisa conhecer detalhes de Twilio ou da API da Meta.
- O acréscimo do WhatsApp foi realizado como outra implementação do contrato.

### Negativas

- O container de serviços precisa selecionar e construir a implementação configurada.
- **Needs Input:** as fontes não registram alternativas de desenho mais amplas para esse limite.

## Evidências

- Discussão em 2020-03-10: `contexto/slack/arquitetura.md`.
- Commit `850b301` (`interface de canal pros lembretes`), arquivo `app/Lembretes/CanalLembrete.php`.
- Implementação atual: arquivo `app/Providers/AppServiceProvider.php`.

