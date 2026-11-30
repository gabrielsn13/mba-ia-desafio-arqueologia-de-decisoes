---
status: Accepted
date: 2021-05-11
relations: []
---

# ADR-008: Execução em infraestrutura AWS com balanceamento

## Contexto e problema

Em junho de 2021, o sistema deixou a VPS única. O código passou a considerar proxies confiáveis e a infraestrutura registrada nos rastros passou a usar RDS, ElastiCache, balanceador de carga e múltiplas instâncias da aplicação.

## Opções consideradas

- **Manter a VPS única.** O sistema vinha devida execução em uma VPS, mas ela foi desativada durante a migração.
- **Infraestrutura gerenciada na AWS, atrás de balanceador.** Implementada e confirmada em produção.
- **Needs Input:** as fontes disponíveis não preservam a comparação de alternativas, custos, provedores ou critério formal que motivou essa migração.

## Decisão

Executar o Horalis na AWS, com mais de uma instância da aplicação atrás de balanceador, banco gerenciado no RDS, Redis gerenciado no ElastiCache e processos de aplicação e worker separados.

## Consequências

### Positivas

- O histórico confirma que mais de uma instância pode receber tráfego.
- Banco, cache e fila deixam de depender do disco e dos processos locais da VPS.
- A operação ganhou health check para a infraestrutura.

### Negativas

- Estado local passou a ser incompatível entre instâncias; sessões e anexos precisaram migrar para Redis e S3.
- **Needs Input:** faltam rastros para custos, topologia exata do balanceador e critérios de escalonamento.

## Evidências

- Commit `69b2887` (`chore: configuração para rodar atrás do load balancer`), arquivo `app/Http/Middleware/TrustProxies.php`.
- Commit `cad4e26` (`chore: remove script de deploy da vps`), arquivo `README.md`.
- Commit `d93c79b` (`feat(infra): scheduler em contêiner próprio`), arquivo `docker-compose.yml`.
- Confirmação da migração e nomes dos serviços gerenciados: `contexto/slack/arquitetura.md`.
- Topologia do incidente de 2022: `docs/postmortems/2022-04-12-deploy-travado.md`.

