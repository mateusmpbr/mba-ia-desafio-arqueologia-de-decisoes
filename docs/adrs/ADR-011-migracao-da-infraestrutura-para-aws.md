# ADR-011: Migração da produção da VPS para a AWS com serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-06-07
- **Fonte da data:** mensagem do #arquitetura de 2021-06-07 (`contexto/slack/arquitetura.md`): "a migração da VPS pra AWS terminou na sexta"
- **Decisores:** **Needs Input** (o anúncio é do Rafael Lima; as fontes não registram quem decidiu nem quando)
- **Relações:**
  - supersedes [ADR-004](ADR-004-hospedagem-em-vps-unica.md)

## Contexto e problema

De 2019 a 2021 a produção rodou em uma VPS única ([ADR-004](ADR-004-hospedagem-em-vps-unica.md)). Em 2021-06-07 o Rafael "registrou" no #arquitetura que a migração tinha terminado na sexta anterior (2021-06-04): "RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". O código já vinha sendo preparado: em 2021-05-11 a aplicação passou a confiar nos cabeçalhos de proxy para "rodar atrás do load balancer", e os logs passaram para `stderr` (`69b2887`).

**Needs Input:** o problema que motivou a migração. As fontes trazem a decisão já executada, sem a discussão que levou até ela. Há sinais de limites da VPS em 2020: disco a 85%, Postgres "apertado" à tarde, SMTP lento e backups manuais pelo Rafael. Mas nenhuma fonte diz que esses foram os motivos. Ficam registrados como contexto, não como justificativa.

## Fatores de decisão

- **Needs Input:** nenhum fator está registrado nas fontes.

## Opções consideradas

1. **AWS com serviços gerenciados** (RDS para o Postgres, ElastiCache para o Redis), com a aplicação e o worker em instâncias próprias.
2. **Needs Input:** as fontes não citam alternativas (continuar na VPS e escalar, outro provedor de nuvem ou outra arquitetura de hospedagem).

## Decisão

Opção escolhida: **AWS**. O retrato da infraestrutura em abril de 2022, segundo o postmortem: Postgres gerenciado (RDS, uma instância); duas instâncias da aplicação atrás de um balanceador; um contêiner de worker; Redis gerenciado (ElastiCache) para fila e sessões; Sentry para erros; deploy por pipeline. No código e no compose, a migração aparece no fim do script de deploy da VPS (`cad4e26`) e no scheduler em contêiner próprio (`d93c79b`, `docker-compose.yml`), que substituiu o cron da VPS.

**Needs Input:** por que AWS, por que esses serviços e por que naquele momento.

### Prós e contras das opções

**AWS com serviços gerenciados**
- Prós observados nas fontes, sem que tenham sido citados como motivo: banco com criptografia de disco ativada (e-mail da DPO, 2022-05-03); possibilidade de várias instâncias da aplicação atrás de balanceador (2021-08-09).
- Contras observados nas fontes: limite de conexões do RDS "já é uma preocupação hoje" (ata de 2022-05-20).

## Consequências

### Positivas
- A aplicação passou a escalar horizontalmente: a segunda instância atrás do balanceador subiu em 2021-08-09.
- Banco e Redis passaram a ser gerenciados pelo provedor.

### Negativas
- Rodar mais de uma instância revelou o estado local em disco. Anexos davam 404 alternadamente, e usuários eram deslogados ao trocar de instância (#arquitetura, 2021-08-10). A correção levou às [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) e [ADR-013](ADR-013-sessoes-no-redis.md).
- Com duas instâncias, o deploy publica o código nas duas antes de migrar o banco. Esse foi um dos fatores do incidente de 2022-04-12 (postmortem, "Causa raiz", item 2).
- **Needs Input:** o repositório não traz a infraestrutura como código nem a pipeline de deploy; o `docker-compose.yml` é só de desenvolvimento. Falta saber onde estão definidos hoje balanceador, instâncias, RDS, ElastiCache e bucket, e se o retrato de 2022 ainda vale.

## Evidências

- **Commits:** `69b2887` (configuração para rodar atrás do load balancer, 2021-05-11), `cad4e26` (remove o script de deploy da VPS, 2021-06-08), `d93c79b` (scheduler em contêiner próprio, 2021-06-15), `3f8c39d` (rota de health check, 2021-06-22).
- **Arquivos:** `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh`, `docker-compose.yml`, `routes/web.php`, `docs/postmortems/2022-04-12-deploy-travado.md`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-06-07 e 2021-08-10); `docs/postmortems/2022-04-12-deploy-travado.md` ("Contexto da infraestrutura"); `contexto/emails/2022-05-03-dpo-criptografia.md` (banco na AWS com criptografia de disco); `contexto/atas/2022-05-20-reuniao-tenancy.md` (limite de conexões do RDS).
