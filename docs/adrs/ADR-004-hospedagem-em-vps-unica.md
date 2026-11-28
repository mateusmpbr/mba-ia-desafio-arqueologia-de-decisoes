# ADR-004: Hospedagem de produção em uma VPS única

- **Status:** Superseded
- **Data:** 2019-04-02
- **Fonte da data:** ata do kickoff técnico (`contexto/atas/2019-04-02-kickoff-tecnico.md`), item 2, "Outros pontos de stack"
- **Decisores:** Rafael Lima (CTO)
- **Relações:**
  - superseded by [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)

## Contexto e problema

O MVP precisava de um lugar para rodar em produção a partir de julho de 2019. A ata do kickoff registra: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups". Na mesma lista aparecem o SMTP do provedor da VPS para e-mail e o cron para os lembretes.

## Fatores de decisão

- **Needs Input:** a ata registra a escolha sem motivo. Prazo curto e time de duas pessoas são o contexto geral do kickoff, mas nenhuma fonte liga esses fatores à escolha da VPS.

## Opções consideradas

1. **Uma VPS única** com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor (`docs/ARQUITETURA.md`, "Infraestrutura").
2. **Needs Input:** as fontes não citam alternativa, como nuvem gerenciada ou PaaS. Falta saber se alguma foi avaliada em 2019.

## Decisão

Opção escolhida: **VPS única**, administrada pelo Rafael, com backup diário do banco feito pelo provedor. O deploy era feito pelo script `scripts/deploy.sh`, e o cron do servidor ficava em `scripts/crontab` (`48fa4b5`, 2019-06-25).

**Needs Input:** o motivo da escolha e o provedor contratado.

### Prós e contras das opções

**VPS única**
- Prós: **Needs Input**, as fontes não registram nenhum.
- Contras, observados depois e não discutidos na decisão: um único servidor para tudo; operação concentrada em uma pessoa (o Rafael cuidava dos backups e limpou o disco quando chegou a 85%, no #arquitetura de 2020-05-06); o SMTP do provedor "fica lento de tarde" e o Postgres "fica apertado na VPS de tarde" (#arquitetura, 2020-02-11 e 2020-02-12).

## Consequências

### Positivas
- Sustentou o MVP e o crescimento até 2021, inclusive a entrada do Redis e do worker em contêineres na própria VPS em 2020 ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), `e4cf1d5`).

### Negativas
- O SMTP lento da VPS foi uma das causas do envio de lembretes passar de 10 minutos em 2020 ([ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md)).
- Os limites do servidor (disco, carga do Postgres) pesaram em decisões posteriores, como descartar a fila em banco em 2020.
- Foi substituída pela migração para a AWS, concluída em 2021-06-04 ([ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)). O script de deploy da VPS foi removido em `cad4e26` (2021-06-08).

## Evidências

- **Commits:** `48fa4b5` (script de deploy na VPS e crontab), `e4cf1d5` (Redis e worker; o script de deploy passa a reiniciar o worker), `cad4e26` (remove o script de deploy da VPS).
- **Arquivos:** `scripts/deploy.sh`, `scripts/crontab`, `docs/ARQUITETURA.md`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2); `docs/ARQUITETURA.md` ("Infraestrutura"); `contexto/slack/arquitetura.md` (2020-02-11, 2020-02-12, 2020-05-06 e 2021-06-07).
