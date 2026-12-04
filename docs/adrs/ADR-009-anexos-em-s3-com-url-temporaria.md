---
status: Accepted
date: 2021-08-10
relations:
  - "depends on [ADR-008](ADR-008-execucao-em-infraestrutura-aws-com-balanceamento.md)"
---

# ADR-009: Anexos em S3 com URL temporária

## Contexto e problema

Ao ativar uma segunda instância da aplicação, uploads feitos em uma instância podiam retornar 404 na outra porque anexos eram gravados no disco local.

## Opções consideradas

- **Armazenar anexos em S3 compatível.** Escolhido para remover a afinidade entre arquivo e instância e para aplicar políticas do bucket.
- **Armazenar anexos em S3 compatível.** Escolhido para remover a afinidade entre arquivo e instância e para aplicar políticas do bucket.
- **Alternativas ao S3 (por exemplo, sincronizar discos locais ou usar armazenamento compartilhado).** Needs Input: as fontes não registram quais alternativas foram avaliadas; falta saber se houve comparação com outras opções além de manter uma única instância.
- **Manter somente uma instância.** Funcionava como paliativo, mas impedia continuar com a aplicação atrás do balanceador.

## Decisão

Mover os anexos para um bucket S3 privado. O download usa URL pré-assinada com validade curta; o arquivo não fica público. Caminhos são isolados por tenant e agendamento.

## Consequências

### Positivas

- Qualquer instância da aplicação pode servir URLs válidas para o mesmo anexo.
- O bucket pode restringir acesso e aplicar criptografia gerenciada.
- O arquivo não é exposto publicamente.

### Negativas

- Upload e download dependem do S3 e das credenciais da aplicação.
- A migração precisou copiar cerca de 41 mil arquivos e conferir metadados.

## Evidências

- Discussão e resultado em 2021-08-10 a 2021-08-19: `contexto/slack/arquitetura.md`.
- Commit `1eec607` (`feat: anexos no s3 com url temporária`), arquivo `app/Anexos/ArmazenamentoAnexos.php`.
- Configuração atual: `config/filesystems.php` e `docker-compose.yml`.

