# Decisões arquiteturais da Horalis

Este índice reúne decisões reconstruídas a partir do código, do histórico Git e dos rastros exportados. A data de uma ADR identifica o ponto de decisão sustentado por um commit ou rastro; ela não é a data em que esta documentação foi escrita.

## Linha do tempo

| # | Decisão | Status | Data |
|---|---|---|---|
| 001 | [Monólito Laravel com Blade](ADR-001-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 |
| 002 | [Isolamento em um schema por clínica](ADR-002-isolamento-em-schema-por-clinica.md) | Superseded | 2019-04-02 |
| 003 | [Lembretes assíncronos com Redis](ADR-003-lembretes-assincronos-com-redis.md) | Accepted | 2020-02-12 |
| 004 | [Canais de lembrete substituíveis](ADR-004-canais-de-lembrete-substituiveis.md) | Accepted | 2020-03-10 |
| 005 | [SMS via Twilio](ADR-005-sms-via-twilio.md) | Accepted | 2020-03-10 |
| 006 | [API REST versionada na URL](ADR-006-api-rest-versionada-na-url.md) | Accepted | 2021-02-17 |
| 007 | [Tokens opacos do Sanctum](ADR-007-tokens-opacos-do-sanctum.md) | Accepted | 2021-02-17 |
| 008 | [Infraestrutura AWS com balanceamento](ADR-008-execucao-em-infraestrutura-aws-com-balanceamento.md) | Accepted | 2021-05-11 |
| 009 | [Anexos em S3 com URL temporária](ADR-009-anexos-em-s3-com-url-temporaria.md) | Accepted | 2021-08-10 |
| 010 | [Sessões no Redis](ADR-010-sessoes-no-redis.md) | Accepted | 2021-08-17 |
| 011 | [Criptografia de CPF e notas clínicas](ADR-011-criptografia-de-cpf-e-notas-clinicas.md) | Accepted | 2022-05-04 |
| 012 | [Multi-tenancy em schema compartilhado](ADR-012-multi-tenancy-em-schema-compartilhado.md) | Accepted | 2022-05-20 |
| 013 | [WhatsApp principal com fallback para SMS](ADR-013-whatsapp-com-fallback-para-sms.md) | Accepted | 2023-09-12 |

## Relações

```mermaid
flowchart LR
  A001[ADR-001<br/>Monólito Laravel + Blade]
  A002[ADR-002<br/>Schema por clínica]
  A003[ADR-003<br/>Redis para lembretes]
  A004[ADR-004<br/>Canais substituíveis]
  A005[ADR-005<br/>SMS / Twilio]
  A006[ADR-006<br/>REST /api/v1]
  A007[ADR-007<br/>Sanctum]
  A008[ADR-008<br/>AWS + balanceador]
  A009[ADR-009<br/>S3]
  A010[ADR-010<br/>Sessões no Redis]
  A011[ADR-011<br/>Criptografia]
  A012[ADR-012<br/>Schema compartilhado]
  A013[ADR-013<br/>WhatsApp + fallback]

  A002 -->|superseded by| A012
  A004 -->|amended by| A013
  A005 -->|amended by| A013
  A006 ---|relates to| A001
  A005 -->|depends on| A004
  A007 -->|depends on| A006
  A009 -->|depends on| A008
  A010 -->|depends on| A008
  A012 -->|depends on| A011
```

Cada aresta representa um par de ADRs. Substituição e emenda aparecem em ambos os documentos; o grafo evita repetir a mesma aresta só porque ela foi declarada nos dois sentidos.

## Candidatos avaliados que não viraram ADR

A regra usada foi a dos **3 Es**: a decisão precisa ser estrutural, evidente nas fontes e estável o bastante para orientar decisões futuras. Ficar fora não significa falta de importância, mas falta de aderência simultânea aos três critérios.

- **Versões do Laravel e do PHP (2019, 2021, 2022 e 2023).** Evidências: commits `5f57d55`, `2069974`, `9cae2ef` e `40d1dc9`, arquivos `composer.json` e `composer.lock`. São atualizações de dependências necessárias ao ciclo de manutenção, não uma escolha estrutural com alternativas arquiteturais estáveis.
- **Adoção do Laravel Pint e reformatar o código.** Evidência: commits `d179407` e `97ab0bf`, `pint.json`. Afeta a convenção de edição, mas não a arquitetura, as fronteiras ou a forma de operar o sistema.
- **POC de busca de pacientes com Laravel Scout e Meilisearch (2023-05 a 2023-06).** Evidências: commits de introdução `a08461f`, `0494bd3` e `8629f57` e commits de reversão `a9de541`, `307e564` e `c99efbb`; `contexto/slack/geral.md` (2023-06-06). Foi um experimento de poucas semanas, revertido por inteiro: não é estável (não chegou ao HEAD), não é estrutural (nenhum componente passou a existir) e a evidência mostra apenas a tentativa, não uma decisão vigente. O limite da busca atual aparece como risco no HLD.
- **Adicionar status `faltou` e `realizado` ao agendamento.** Evidência: commit `fc66a73`, `app/Models/Agendamento.php`. É regra do domínio e evolução da interface, sem criar ou substituir uma fronteira estrutural.
- **Adicionar lista de espera.** Evidência: commit `7af58ab`, arquivos `app/Models/ListaEspera.php` e `database/migrations/2023_08_08_152000_create_lista_espera_table.php`. É uma capacidade funcional com mudanças de dados, mas não uma escolha arquitetural entre formas de estruturar o sistema.
- **Adicionar convênio ao agendamento.** Evidência: commit `bc6e413`, `database/migrations/2022_04_11_162000_add_convenio_to_agendamentos_table.php`. É um campo de negócio; embora tenha disparado o incidente, a causa arquitetural daquele incidente foi o modelo de tenancy já registrado na ADR-012.
- **Extrair o cálculo de disponibilidade para `App\Agenda\Disponibilidade` em 2025.** Evidências: commits `e3b2252` e `8cd4f7d`, arquivo `app/Agenda/Disponibilidade.php`. A alteração remove duplicação dentro do monólito, mas não cria um novo processo, substitui tecnologia, define contrato externo nem muda a estabilidade estrutural. A equipe não deixou rastro de alternativa arquitetural ou motivo além da refatoração.

