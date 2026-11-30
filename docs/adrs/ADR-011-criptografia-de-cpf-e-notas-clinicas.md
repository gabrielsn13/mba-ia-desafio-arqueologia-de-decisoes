---
status: Accepted
date: 2022-05-04
relations: []
---

# ADR-011: Criptografia de CPF e notas clínicas

## Contexto e problema

A equipe avaliava unificar dados hoje separados por schema. A separação física deixaria de proteger consultas incorretas. CPF e notas clínicas são dados sensíveis e continuavam precisando de busca por CPF na recepção.

## Opções consideradas

- **Criptografia em campo pelo Laravel e HMAC do CPF para busca.** Escolhido após orientação da DPO.
- **Confiar somente na criptografia em repouso do banco.** Descartado porque não protege contra acesso pela aplicação, consultas ou leitura do banco lógico.
- **Não criptografar porque a busca direta seria mais simples.** Incompatível com a orientação registrada para a unificação.

## Decisão

Criptografar `Paciente.cpf` e `Agendamento.notas_clinicas` com o cast `encrypted` do Laravel. Manter `cpf_hash` como HMAC-SHA256 com chave própria para permitir busca determinística sem guardar um valor pesquisável reversível. Converter os dados existentes antes de qualquer unificação.

## Consequências

### Positivas

- Quem consulta diretamente a tabela não obtém CPF ou notas clínicas em texto claro.
- A recepção mantém a busca por CPF.
- A proteção permanece mesmo com dados de clínicas na mesma tabela.

### Negativas

- CPF deixou de admitir busca textual direta.
- A aplicação depende das chaves de criptografia e de HMAC; sua perda impede leitura e invalida buscas.
- A conversão precisava ser concluída e conferida antes da migração de tenancy.

## Evidências

- E-mail da DPO e aceite de Rafael: `contexto/emails/2022-05-03-dpo-criptografia.md`.
- Commit `1be1d22` (`feat: criptografia de cpf e notas clínicas`), arquivos `app/Models/Paciente.php` e `app/Models/Agendamento.php`.
- Commit `98ff77d` (`feat: busca de paciente por cpf com hash`), arquivo `app/Criptografia/HashCpf.php`.
- Registro da condição de execução: `contexto/atas/2022-05-20-reuniao-tenancy.md`.

