---
status: Accepted
date: 2022-05-20
relations:
  - "supersedes [ADR-002](ADR-002-isolamento-em-schema-por-clinica.md)"
  - "depends on [ADR-011](ADR-011-criptografia-de-cpf-e-notas-clinicas.md)"
---

# ADR-012: Multi-tenancy em schema compartilhado

## Contexto e problema

Em 380 clínicas, migrations sequenciais por schema exigiram mais de cinco horas e deixaram parte das clínicas em schema novo e parte no antigo. O deploy apresentou erros 500, incluindo falhas em painel, API e lembretes.

## Opções consideradas

- **Schema compartilhado com `tenant_id`, escopo global e middleware.** Escolhido por executar cada migration uma vez e eliminar o estado misto por schema.
- **Schema por clínica com migrações paralelas.** Reduziria o tempo, mas não a tendência de crescimento nem o estado misto; concorrência de DDL também poderia degradar o banco.
- **Um banco por clínica.** Aumentaria migrações e gerenciamento de conexões.
- **Row Level Security no PostgreSQL.** Descartado pelo risco de contexto de tenant em conexões reutilizadas e pela falta de domínio da equipe.

## Decisão

Unificar as tabelas operacionais no schema público, adicionar `tenant_id`, definir a clínica em `TenantContext` por requisição e aplicar `TenantScope` globalmente aos models. Jobs precisam carregar o tenant necessário. O deploy volta a usar migrations únicas.

## Divergência entre fontes

Em 2023-10-17, o Slack atribuiu à unificação uma redução de custos de infraestrutura. A ata técnica de 2022 afirma explicitamente que a economia foi efeito colateral, não motivo da escolha. Esta ADR adota a ata porque documenta a deliberação contemporânea, participantes, opções e critérios; o comentário posterior é mantido como consequência observada, não causa.

## Consequências

### Positivas

- Uma migration é aplicada uma vez, independentemente do número de clínicas.
- O deploy deixa de criar centenas de versões coexistentes do schema.
- Conexões e metadados de banco diminuíram.

### Negativas

- A separação física entre clínicas deixou de existir.
- SQL cru, `DB::table` e `withoutGlobalScopes` podem contornar o isolamento.
- São necessários testes de isolamento e revisão desses bypasses.
- A migração dependia da conclusão da criptografia registrada na ADR-011.

## Evidências

- Postmortem e causa raiz: `docs/postmortems/2022-04-12-deploy-travado.md`.
- Ata da deliberação, opções e motivação: `contexto/atas/2022-05-20-reuniao-tenancy.md`.
- Commit `396964c` (`feat: escopo global de tenant nos models`), arquivos `app/Tenancy/BelongsToTenant.php` e `app/Tenancy/TenantScope.php`.
- Commit `08fab1a` (`feat: tabelas da clínica no schema public com tenant_id`), arquivo `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`.
- Commit `827b1b7` (`refactor: remove schema por clínica`), arquivo `app/Http/Middleware/DefinirSchemaTenant.php`.
- Registro posterior de interpretação econômica: `contexto/slack/geral.md`.

