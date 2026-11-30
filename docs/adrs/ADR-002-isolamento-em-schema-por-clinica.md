---
status: Superseded
date: 2019-04-02
relations:
  - "superseded by [ADR-012](ADR-012-multi-tenancy-em-schema-compartilhado.md)"
---

# ADR-002: Isolamento em um schema por clínica

## Contexto e problema

O Horalis armazenaria dados de saúde de pacientes de várias clínicas. A orientação jurídica registrada era que o isolamento entre clínicas deveria impedir que uma consulta sem filtro expusesse dados de outra clínica.

## Opções consideradas

- **Um schema PostgreSQL por clínica.** A separação física reduz a possibilidade de uma consulta comum atravessar o limite de outra clínica.
- **Schema único com `clinica_id` e filtros nas consultas.** Descartado porque bastaria omitir o filtro em uma consulta para acessar dados de outra clínica.

## Decisão

Guardar as tabelas operacionais de cada clínica em um schema PostgreSQL próprio. O usuário autenticado determinaria o schema e a aplicação ajustaria o `search_path` a cada requisição.

## Consequências

### Positivas

- O banco fornecia isolamento físico entre clínicas.
- Uma consulta sem filtro de clínica operava somente no schema selecionado.

### Negativas

- Cada migration precisava ser repetida em todos os schemas.
- O tempo de deploy crescia com o número de clínicas.
- O código e o banco podiam ficar temporariamente em versões incompatíveis durante a migration.
- O postmortem de 2022 mediu mais de cinco horas para migrar 380 schemas.

## Evidências

- Ata do kickoff técnico: `contexto/atas/2019-04-02-kickoff-tecnico.md`.
- Commit `7a4da6a` (`schema por clinica: migrations da clinica separadas e search_path no middleware`), arquivos `app/Http/Middleware/DefinirSchemaTenant.php` e `database/migrations/tenant/2019_04_18_171000_create_agendamentos_table.php`.
- Postmortem do incidente: `docs/postmortems/2022-04-12-deploy-travado.md`.

