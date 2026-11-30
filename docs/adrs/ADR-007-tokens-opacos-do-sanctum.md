---
status: Accepted
date: 2021-02-17
relations:
  - "depends on [ADR-006](ADR-006-api-rest-versionada-na-url.md)"
---

# ADR-007: Tokens opacos do Sanctum

## Contexto e problema

O app do paciente precisava autenticar cada dispositivo. O sistema também precisava revogar o acesso quando um aparelho fosse perdido ou a clínica bloqueasse um paciente.

## Opções consideradas

- **Laravel Sanctum com tokens opacos guardados no banco.** Escolhido porque é oficial do Laravel e permite revogação pela exclusão do registro.
- **JWT stateless.** Descartado porque a revogação exigiria blacklist no cache ou tokens curtos com refresh, recriando parte do modelo de sessão.

## Decisão

Autenticar a API com Laravel Sanctum e emitir um token opaco por dispositivo, armazenado na tabela `personal_access_tokens`.

## Consequências

### Positivas

- Tokens podem ser revogados individualmente.
- A solução usa componente oficial integrado ao Laravel.
- O modelo permite associar um nome de dispositivo ao token.

### Negativas

- Cada requisição depende da consulta do token persistido.
- **Needs Input:** as fontes não registram política completa de rotação, expiração ou limite de dispositivos.

## Evidências

- Discussão de 2021-02-17: `contexto/slack/arquitetura.md`.
- Commit `4381c6b` (`feat(api): instala sanctum`), arquivos `composer.json` e `routes/api.php`.
- Commit `e75f608` (`feat(api): login do paciente por token`), arquivo `app/Http/Controllers/Api/V1/AuthController.php`.

