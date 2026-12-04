---
status: Accepted
date: 2020-03-10
relations:
  - "depends on [ADR-004](ADR-004-canais-de-lembrete-substituiveis.md)"
  - "amended by [ADR-013](ADR-013-whatsapp-com-fallback-para-sms.md)"
---

# ADR-005: SMS via Twilio

## Contexto e problema

As clínicas relataram que pacientes não liam os e-mails e que a taxa de faltas subira. O time precisava adotar um canal de maior alcance rapidamente.

## Opções consideradas

- **SMS por provedor externo, usando Twilio.** Escolhido pela disponibilidade e por uma API simples com numeração brasileira.
- **Manter somente e-mail e mudar texto ou horário.** Descartado porque o problema descrito pelas clínicas era de abertura, não de momento da mensagem.
- **Desenvolver integração própria com operadoras.** Não foi opção registrada; o time escolheu não construir essa capacidade internamente.
- **WhatsApp oficial.** Reconhecido como desejado, mas considerado burocrático para a implantação imediata.

## Decisão

Usar a API da Twilio para enviar os lembretes por SMS e manter a integração atrás do contrato de canal. O e-mail deixou de ser o canal principal.

## Consequências

### Positivas

- Atendeu à demanda imediata das clínicas.
- Evitou operar infraestrutura própria de telecomunicações.

### Negativas

- Cada mensagem passou a ter custo por envio.
- O canal depende de disponibilidade e credenciais da Twilio.
- Em 2023, a estratégia foi alterada para WhatsApp principal com SMS de fallback.

## Evidências

- Discussão de 2020-03-10 a 2020-03-16: `contexto/slack/arquitetura.md`.
- Commit `8aad430` (`canal de sms (twilio)`), arquivo `app/Lembretes/Canais/SmsTwilio.php`.
- Configuração histórica e atual: `config/lembretes.php`.

