---
status: Accepted
date: 2019-04-02
relations: []
---

# ADR-001: Monólito Laravel com Blade

## Contexto e problema

O MVP precisava estar em produção em três meses, com três clínicas parceiras, agenda, cadastro de pacientes, agendamentos e lembretes. A equipe inicial era formada por duas pessoas que já dominavam PHP e Laravel. As telas eram principalmente formulários e listagens.

## Opções consideradas

- **Monólito PHP com Laravel e Blade.** Aproveita a experiência da equipe, permite entregar interface e regras no mesmo projeto e evita manter dois artefatos.
- **Back-end em Node com uma SPA em React.** Descartado porque a equipe não tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado e a operação de dois projetos.

## Decisão

Construir o Horalis como um monólito Laravel, renderizando a interface do painel no servidor com Blade e sem um front-end separado.

## Consequências

### Positivas

- O time pôde usar a stack que já conhecia.
- O mesmo projeto atendia banco, regras de negócio e interface.
- O trabalho necessário para entregar o MVP cabia no prazo de três meses.

### Negativas

- A ata registra que a escolha deveria ser revista se surgisse um app ou uma interface mais rica. O primeiro app entrou depois por uma API no mesmo monólito.
- **Needs Input:** não há registro de custos de operação de longo prazo ou de critérios concretos para eventual separação do front-end.

## Evidências

- Ata do kickoff técnico, especialmente as seções 1 e 2: `contexto/atas/2019-04-02-kickoff-tecnico.md`.
- Commit `c5c258b` (`projeto inicial (laravel 5.8)`), arquivo `composer.json`.
- Commit `92b00f0` (`remove frontend do skeleton, vamos de blade puro`), arquivos `package.json` e `resources/views/welcome.blade.php`.

