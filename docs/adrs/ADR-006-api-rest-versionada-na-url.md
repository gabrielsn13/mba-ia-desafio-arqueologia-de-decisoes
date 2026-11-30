---
status: Accepted
date: 2021-02-17
relations:
  - "relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md)"
---

# ADR-006: API REST versionada na URL

## Contexto e problema

O app do paciente precisava consumir horários, agendamentos e cancelamentos, enquanto usuários de lojas poderiam manter versões antigas instaladas por meses. O painel Blade não fornecia um contrato próprio para esse cliente.

## Opções consideradas

- **REST com prefixo de versão na URL, começando em `/api/v1`.** Escolhido por ser visível em logs e simples de usar como URL base no app.
- **Versão enviada em um header.** Considerado, mas descartado por exigir mais configuração no cliente e ser menos visível no roteamento e nos logs.
- **API sem versão.** Incompatível com a necessidade de manter contratos antigos durante a atualização gradual do app.

## Decisão

Publicar a API do paciente no mesmo monólito Laravel, como REST, sob o prefixo `/api/v1`. Mudanças incompatíveis devem originar outra versão da URL.

## Consequências

### Positivas

- O app pode conviver com uma evolução gradual do back-end.
- O contrato é identificado diretamente pela URL.
- A API reutiliza models e regras de domínio do monólito.

### Negativas

- Versões antigas precisam permanecer disponíveis enquanto houver clientes que as usem.
- **Needs Input:** não há registro de prazo ou política formal de descontinuação das versões.

## Evidências

- Discussão de 2021-02-17: `contexto/slack/arquitetura.md`.
- Commit `c1f87bc` (`feat(api): horários livres do profissional`), arquivo `routes/api.php`.
- Estado atual do contrato: `routes/api.php` e `app/Http/Controllers/Api/V1/AgendamentoController.php`.

