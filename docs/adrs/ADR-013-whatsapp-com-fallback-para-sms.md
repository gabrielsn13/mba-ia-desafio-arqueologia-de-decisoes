---
status: Accepted
date: 2023-09-12
relations:
  - "amends [ADR-004](ADR-004-canais-de-lembrete-substituiveis.md)"
  - "amends [ADR-005](ADR-005-sms-via-twilio.md)"
---

# ADR-013: WhatsApp principal com fallback para SMS

## Contexto e problema

O piloto apontou queda de faltas de 18% para 11% nas clínicas participantes quando os lembretes eram enviados por WhatsApp. A equipe precisava ampliar o canal sem deixar pacientes sem envio quando eles não aceitassem WhatsApp ou a chamada falhasse.

## Opções consideradas

- **WhatsApp Cloud API direta, com SMS em fallback.** Escolhido por maior leitura, menor custo de mensagem que o SMS no cenário descrito e ausência de intermediário adicional.
- **Continuar apenas com SMS.** Descartado pelo custo e pela menor leitura no piloto.
- **Usar um BSP da Meta.** Duas integrações foram avaliadas, mas cobravam acima da Meta e acrescentavam um intermediário com acesso aos dados.

## Decisão

Usar a WhatsApp Cloud API como canal principal quando o paciente tiver `aceita_whatsapp`. Tentar SMS em seguida quando não houver aceite ou quando o WhatsApp falhar. O job continua dependendo do contrato de canal e de uma cadeia de fallback.

## Consequências

### Positivas

- O piloto registrou redução das faltas nas 40 clínicas participantes.
- Pacientes sem aceite ou com falha no primeiro canal ainda recebem SMS.
- O uso direto da Cloud API elimina a cobrança do BSP.
- A interface criada em 2020 permitiu a alteração sem reescrever o job.

### Negativas

- O sistema depende de duas APIs externas e precisa registrar falhas por tentativa.
- A escolha exige gerenciar templates e consentimento do paciente.
- A Cloud API ou o SMS podem duplicar mensagens quando houver erro ambíguo da chamada, situação não resolvida pelas fontes desta ADR.

## Evidências

- Discussão, números do piloto, alternativas e anúncio: `contexto/slack/geral.md`.
- Commit `174d1ba` (`feat: canal de whatsapp pela cloud api`), arquivo `app/Lembretes/Canais/WhatsAppCloud.php`.
- Commit `16d93d2` (`feat: whatsapp como canal principal com fallback para sms`), arquivos `app/Lembretes/CanalComFallback.php` e `app/Lembretes/FabricaDeCanais.php`.
- Configuração e consentimento atuais: `config/lembretes.php` e `app/Models/Paciente.php`.
