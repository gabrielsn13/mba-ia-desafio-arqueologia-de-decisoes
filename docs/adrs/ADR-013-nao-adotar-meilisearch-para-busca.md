---
status: Rejected
date: 2023-06-06
relations: []
---

# ADR-013: Não adotar Meilisearch para busca de pacientes

## Contexto e problema

Clínicas grandes reclamavam de buscas por nome com erro de digitação ou ausência de acento. A equipe realizou um POC de Laravel Scout e Meilisearch por duas semanas.

## Opções consideradas

- **Adotar Meilisearch como índice externo de pacientes.** Testado, mas rejeitado após a observação operacional.
- **Manter a busca no banco existente.** Escolhido porque atendia ao volume, inclusive a maior clínica com cerca de 30 mil pacientes.
- **Melhorar o filtro de nome no banco.** Identificado como caminho futuro, sem implementação no POC.

## Decisão

Não adotar Meilisearch. O ganho de qualidade de busca foi considerado pequeno diante do custo de operar índice, reindexação, backup e alertas.

## Consequências

### Positivas

- Evitou um serviço adicional e uma segunda fonte de dados a sincronizar.
- Removeu a necessidade de reindexar e monitorar consistência do índice.
- Eliminou uma falha observada no POC, em que um reinício perdeu atualizações recentes.

### Negativas

- A busca permanece com as limitações de tolerância registradas pelas clínicas.
- **Needs Input:** as fontes não preservam métricas quantitativas da diferença entre as buscas, apenas a avaliação qualitativa do time.

## Evidências

- POC, falha e decisão de reversão: `contexto/slack/geral.md`.
- Commits do POC `a08461f` e `0494bd3`.
- Commits de reversão `a9de541`, `307e564` e `c99efbb`.
- Arquivos históricos afetados: `app/Models/Paciente.php`, `app/Http/Controllers/PacienteController.php` e `docker-compose.yml`.

