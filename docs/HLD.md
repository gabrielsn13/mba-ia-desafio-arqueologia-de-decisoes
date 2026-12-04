# HLD — Horalis hoje

## Objetivo técnico

O Horalis oferece agenda e operação de consultas para clínicas. Usuários da recepção e profissionais acessam um painel web; o app de pacientes consome uma API REST para consultar horários e gerenciar agendamentos. O sistema agenda lembretes, processa anexos e mantém os dados de todas as clínicas no mesmo banco PostgreSQL com isolamento lógico por tenant.

Este documento descreve o `HEAD` do repositório. O documento de 2019 é uma fonte histórica, não uma descrição vigente: ele registrava schemas por clínica, e-mail síncrono, Laravel 5.8 e disco local.

## Arquitetura geral

O sistema continua sendo um monólito Laravel em PHP 8.2, sem serviço de domínio executado em processo separado ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)). O painel é renderizado por Blade, e a API `/api/v1` pertence ao mesmo artefato ([ADR-006](adrs/ADR-006-api-rest-versionada-na-url.md)).

```text
Recepção/navegador ----HTTPS----> Nginx ----FastCGI----> Laravel/PHP-FPM
                                                        |-- SQL --> PostgreSQL
App do paciente ----HTTPS JSON----> Nginx               |-- Redis protocol --> Redis
                                                        |-- HTTPS --> S3
Scheduler -> comando de enfileiramento -> Redis -> Worker -> Meta WhatsApp
                                                           -> Twilio SMS
Laravel/Worker -> HTTPS -> Sentry
```

O `docker-compose.yml` do HEAD materializa sete containers: Nginx, aplicação, worker, scheduler, PostgreSQL, Redis e um serviço S3 compatível. Em produção, os rastros registram aplicação atrás de balanceador com RDS e ElastiCache ([ADR-008](adrs/ADR-008-execucao-em-infraestrutura-aws-com-balanceamento.md)); a configuração de infraestrutura de produção não está versionada neste repositório.

## Componentes

| Componente | Responsabilidade atual | Evidência principal |
|---|---|---|
| Nginx | Terminar HTTP na versão local, servir `public/` e encaminhar PHP para FastCGI | `docker/nginx/default.conf` |
| Aplicação Laravel | Painel Blade, API, autenticação, regras de agenda, controle de tenant e integrações | `routes/web.php`, `routes/api.php`, `app/` |
| Worker de fila | Executar `EnviarLembreteAgendamento` na fila `notificacoes` | `docker-compose.yml`, `app/Jobs/EnviarLembreteAgendamento.php` |
| Scheduler | Acionar `lembretes:enfileirar` a cada dez minutos | `docker-compose.yml`, `app/Console/Kernel.php` |
| PostgreSQL | Persistir tenants, usuários, pacientes, agenda, tokens e falhas de jobs | `config/database.php`, `database/migrations/` |
| Redis | Filas, cache, locks e sessões compartilhadas | `config/queue.php`, `config/session.php`, `config/cache.php` |
| S3 | Armazenar anexos privados e gerar URL temporária | `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php` |
| Sentry | Receber exceções, logs e, conforme configuração, traces | `config/sentry.php` |
| WhatsApp Cloud API | Canal principal de lembrete | `app/Lembretes/Canais/WhatsAppCloud.php` |
| Twilio | SMS de fallback | `app/Lembretes/Canais/SmsTwilio.php` |

Decisões correntes relevantes: fila assíncrona ([ADR-003](adrs/ADR-003-lembretes-assincronos-com-redis.md)), canais substituíveis ([ADR-004](adrs/ADR-004-canais-de-lembrete-substituiveis.md)), SMS com Twilio ([ADR-005](adrs/ADR-005-sms-via-twilio.md)), S3 ([ADR-009](adrs/ADR-009-anexos-em-s3-com-url-temporaria.md)), sessões em Redis ([ADR-010](adrs/ADR-010-sessoes-no-redis.md)) e WhatsApp com fallback ([ADR-013](adrs/ADR-013-whatsapp-com-fallback-para-sms.md)).

## Fluxo de requisição

### Painel

1. O navegador autentica por sessão e acessa o painel Blade.
2. Nginx encaminha a requisição PHP a Laravel.
3. O middleware de autenticação recupera o usuário; `IdentificarTenant` carrega o tenant e define o `TenantContext`.
4. Controllers usam models com `TenantScope`, o serviço de disponibilidade e transações quando necessário.
5. Dados estruturados vão ao PostgreSQL; anexos vão ao S3; a sessão é lida do Redis.

### API do paciente

1. O app informa clínica, e-mail e senha em `POST /api/v1/auth/token`.
2. O controlador define o tenant durante o login e o Sanctum emite um token opaco ([ADR-007](adrs/ADR-007-tokens-opacos-do-sanctum.md)).
3. Nas rotas protegidas, Sanctum identifica o paciente e `IdentificarTenant` restabelece o contexto.
4. A consulta usa o relacionamento do paciente ou o escopo global para limitar a clínica.
5. A criação e o reagendamento calculam disponibilidade, travam o profissional com `FOR UPDATE`, validam conflito e gravam em transação.

### Lembretes

1. O scheduler chama `lembretes:enfileirar` a cada dez minutos, com `withoutOverlapping`.
2. O comando seleciona os agendamentos e despacha jobs para a fila `notificacoes` no Redis.
3. O worker consome com timeout e tentativas configurados.
4. `FabricaDeCanais` cria a cadeia WhatsApp/SMS; o canal registra falha e tenta o seguinte.
5. Ao concluir, o job grava `lembrete_enviado_em`.

## Modelo de dados

O banco tem um schema `public` compartilhado. O isolamento atual é lógico: tabelas operacionais carregam `tenant_id`, e o escopo global adiciona o filtro quando `TenantContext` está ativo ([ADR-012](adrs/ADR-012-multi-tenancy-em-schema-compartilhado.md)).

Principais agregados e relações:

```text
Tenant 1---N User
Tenant 1---N Paciente 1---N Agendamento
Tenant 1---N Profissional 1---N Disponibilidade
Tenant 1---N Profissional 1---N Bloqueio
Servico 1---N Agendamento
Profissional 1---N Agendamento
Agendamento 1---N Anexo
Tenant 1---N ListaEspera
Paciente 1---N PersonalAccessToken
```

CPF de paciente e notas clínicas são criptografados pela aplicação; `cpf_hash` usa HMAC para busca ([ADR-011](adrs/ADR-011-criptografia-de-cpf-e-notas-clinicas.md)). Caminhos de anexos incluem `tenant_id` e `agendamento_id`, mas o conteúdo está no S3, não em uma coluna PostgreSQL.

## Interfaces públicas

### Painel

- Login/logout.
- Agenda e manutenção de status.
- Criação de agendamento e upload/download de anexos.
- Cadastro, busca e ficha do paciente.
- Profissionais e lista de espera.
- Health check `GET /health`, sem autenticação.

### API do paciente

Prefixo `/api/v1`:

- `POST /auth/token`: credenciais da clínica e dispositivo; retorna token Sanctum.
- `GET /horarios`: disponibilidade.
- `GET /agendamentos`: lista paginada do paciente autenticado.
- `POST /agendamentos`: marca ou reagenda quando `reagendar_de` é enviado.
- `DELETE /agendamentos/{id}`: cancelamento do paciente.

### Sistemas externos

- WhatsApp Cloud API por HTTPS.
- Twilio por HTTPS.
- S3 por protocolo compatível com AWS.
- Sentry por SDK e HTTPS.

## Escalabilidade

- A instância HTTP pode ser replicada porque anexos estão no S3 e sessões no Redis.
- O worker é independente do processo web e lê filas do Redis.
- A fila possui retry e backoff; jobs de notificação usam timeout próprio.
- A disponibilidade consulta tabelas no PostgreSQL; criação usa bloqueio do registro do profissional para serializar a concorrência por profissional.
- O schema compartilhado torna migrations independentes da quantidade de clínicas.
- **Não evidenciado:** autoscaling, shard, réplicas de leitura, partição por tenant, SLA ou limites dimensionados.

## Segurança

- Sessões Laravel para o painel; `HttpOnly` e `SameSite=Lax` são configurados.
- Sanctum para o app, com tokens opacos revogáveis.
- Contexto de tenant propagado por middleware e filtro global do Eloquent.
- CPF e notas clínicas criptografados; CPF pesquisável por HMAC.
- Anexos ficam em bucket privado e são retornados por URL pré-assinada de dez minutos.
- Senhas de equipe e pacientes passam por hash do Laravel.
- Segredos são fornecidos por variáveis de ambiente.
- Sentry está configurado com `send_default_pii=false`.
- O opt-in `aceita_whatsapp` é consultado antes do canal WhatsApp.

## Observabilidade

- A rota `/health` permite uma sondagem simples.
- Logs saem no canal configurado, `stderr` no `.env.example`.
- Sentry recebe erros e, quando habilitado, traces de HTTP, fila, SQL e integrações.
- Jobs que esgotam tentativas são registrados na tabela `failed_jobs`.
- O incidente de 2022 demonstrou a utilidade de alertas de erro agrupados, mas não há configuração de alertas versionada.
- **Não evidenciado:** métricas de negócio, dashboards, tracing sempre habilitado ou SLO.

## Riscos

1. **Bypass de isolamento.** `TenantScope` só filtra quando há contexto. Consultas sem Eloquent, `withoutGlobalScopes`, SQL cru e processos que não definem tenant exigem revisão e testes; isso substituiu a barreira física da ADR-002.
2. **Cobertura de tenant em jobs.** O job carrega um agendamento pelo ID sem instalar contexto explícito antes da consulta. O código atual permite essa consulta em modo sem escopo; um ID incorreto poderia não representar o tenant esperado.
3. **Redis único compartilhado.** Cache, locks, sessões e filas usam o Redis configurado. A queda ou substituição do serviço afeta mais de uma capacidade.
4. **Dependência de chaves.** APP_KEY e `CPF_HASH_KEY` são necessários para leitura e busca; o repositório não contém processo versionado de rotação ou recuperação.
5. **Sem garantia de idempotência externa.** O job grava `lembrete_enviado_em` depois do provedor. Um timeout após envio e antes da gravação pode permitir reenvio na nova tentativa.
6. **Integração externa em cascata.** Meta e Twilio estão no caminho do worker; o fallback reduz indisponibilidade, mas não elimina filas paradas durante falhas prolongadas.
7. **S3 como dependência de upload/download.** Toda nova instância precisa de credenciais, endpoint e permissões corretos.
8. **Evidência incompleta de produção.** O HEAD confirma os containers locais e as integrações, mas não contém IaC, balanceador, topologia AWS atual, backup ou runbooks.
9. **Busca sem motor externo.** O POC de Meilisearch foi revertido (ver candidatos descartados no [índice de ADRs](adrs/README.md)); a busca segue no PostgreSQL, cujo plano de crescimento não está documentado.
10. **Concorrência e tempo.** O serviço usa `lockForUpdate` para criação, mas a disponibilidade geral depende de relógio e timezone do tenant e de configurações consistentes.

