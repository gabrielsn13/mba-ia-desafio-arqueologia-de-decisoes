# Arqueologia de decisões do Horalis

Esta entrega reconstrói decisões arquiteturais de 2019 a 2025 e documenta a arquitetura vigente sem tratar memória, chat ou um documento antigo como verdade isolada. Cada afirmação histórica é ligada a um commit, arquivo ou rastro; onde faltou prova, a documentação usa **Needs Input**.

## Navegação

1. Leia [`docs/adrs/README.md`](docs/adrs/README.md) para a linha do tempo, o ciclo de vida e o grafo de relações.
2. Consulte [`docs/adrs/`](docs/adrs/) para o detalhe de cada decisão e suas evidências.
3. Leia [`docs/HLD.md`](docs/HLD.md) para o estado atual confirmado pelo código.
4. Abra os diagramas em [`docs/c4/`](docs/c4/): C1, C2 e C3 descrevem o mesmo estado do HLD.

O enunciado original está em <https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes>.

## Ferramentas de IA e papel de cada uma

- **GitHub Copilot, modelo MAI Code 2:** agente de investigação, comparação de fontes, elaboração de ADRs/HLD/C4 e verificação dos artefatos.
- **Skill local `persona-engenharia`:** orientou a coleta de evidências, a linguagem de hipóteses e a entrega como artefato técnico.
- **Git CLI:** fonte primária para datas, autores, diffs, arquivos históricos e existência dos hashes.
- **PowerShell, editores de texto e PlantUML:** inspeção, criação dos arquivos e validação sintática dos diagramas.

As skills locais `challenge-reviewer`, `pre-delivery-check` e `plan-executor` foram consultadas apenas para distinguir papéis; elas não foram aplicadas para gerar ou reescrever uma solução que seu próprio escopo proíbe.

## Organização da investigação

1. **Linha de base documental:** leitura de `contexto/LEIA-ME.md`, do `docs/ARQUITETURA.md` e do postmortem para identificar a confiabilidade e a data de cada fonte.
2. **Histórico completo:** extração do `git log` cronológico, inclusive commits revertidos, remoções e atualizações, para não tratar código deletado como atual.
3. **Triangulação:** para cada candidato, cruzamento de pelo menos um commit com arquivo, e com rastro quando o porquê existia.
4. **Ciclo de vida:** marcação de decisões aceitas, substituídas, rejeitadas e emendadas, com relações em ambos os lados nos pares exigidos.
5. **Estado atual:** inspeção do código no `HEAD` antes do HLD — rotas, modelos, tenancy, queue, storage, autenticação, configuração e Compose.
6. **Verificação cruzada:** busca por mecanismos obsoletos nos documentos e no código antes de produzir C4 e HLD.
7. **Checagem mecânica:** hashes, caminhos, datas, sequência das ADRs, relações Mermaid, escopo do diff e compilação PlantUML.

## Prompts usados ou adaptados

Prompt de extração histórica:

```text
Reconstrua candidatos a decisão arquitetural entre 2019 e 2025. Para cada
afirmação, separe: fato provado pelo commit, motivo declarado em rastros e
lacuna. Cite hash, data e caminho de arquivo. Não transforme atualização de
dependência ou feature local em ADR; aplique os 3 Es.
```

Prompt de validação contra o estado atual:

```text
Compare cada descrição de arquitetura com o HEAD. Procure código que negue
ou substitua o relato histórico. Não inclua no C4 container, tecnologia ou
integração que deixou de existir. Quando produção não estiver versionada,
declare o limite da evidência.
```

Prompt de controle contra alucinação:

```text
Para cada porquê, alternativa e consequência, indique a fonte exata. Se não
houver fonte, escreva Needs Input. Se duas fontes divergirem, registre a
divergência e justifique qual delas é contemporânea ou mais específica.
```

## Erros da IA percebidos e corrigidos

### Tratar o documento de 2019 como arquitetura atual

Um primeiro resumo do estado atual repetiu e-mail síncrono, schema por clínica e disco local porque essas eram as primeiras descrições encontradas. A correção veio de `config/lembretes.php` — WhatsApp/SMS —, `app/Tenancy/BelongsToTenant.php` — `tenant_id` — e `app/Anexos/ArmazenamentoAnexos.php` — S3. O HLD usa o documento antigo só como histórico.

### Transformar a economia de RDS em motivo da unificação

A IA inicialmente aceitou a frase posterior de 2023 no Slack, que relacionava a unificação à queda de custo, como motivação da ADR-012. A ata contemporânea de 2022 diz expressamente que economia era efeito colateral e que o motivo era o deploy de 5h30 com estado misto. A ADR agora registra a divergência e adota a ata como fonte de decisão.

### Incluir o POC de Meilisearch no C4 atual

O candidato surgiu porque os commits de introdução eram visíveis no histórico. Os três commits de reversão e o Slack de 2023-06-06 provaram que ele não existia no HEAD. A IA sugeriu registrar o POC como ADR `Rejected`; isso foi corrigido após o feedback do professor, porque um experimento revertido não passa nos 3 Es (estrutural, evidente e estável). Ele agora consta na lista de candidatos descartados do índice, e Meilisearch aparece somente como risco/limitação do HLD, não como container.

## Limites

- O funcionamento interno e os contratos completos do app do paciente não estão neste repositório.
- A infraestrutura de produção não está como IaC; o HLD limita essa parte às informações confirmadas por rastros históricos.
- Mensagens e atas são fontes incompletas, conforme o aviso de Camila em `contexto/LEIA-ME.md`.
- Toda incerteza relevante está marcada como `Needs Input` em vez de ser preenchida por inferência.
