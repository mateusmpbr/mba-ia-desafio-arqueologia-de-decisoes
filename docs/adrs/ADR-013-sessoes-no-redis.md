# ADR-013: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Fonte da data:** discussão do #arquitetura de 2021-08-10 (`contexto/slack/arquitetura.md`): "e no mesmo movimento a sessão vai pro Redis"
- **Decisores:** Rafael Lima, Thiago Fonseca
- **Relações:**
  - depends on [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)
  - relates to [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)
  - relates to [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A sessão do painel usava o padrão do Laravel, em arquivos no disco local (`docs/ARQUITETURA.md`, "Autenticação"). Quando a segunda instância da aplicação subiu atrás do balanceador em 2021-08-09 ([ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)), houve "gente sendo deslogada do nada": a requisição trocava de instância e não encontrava a sessão (Thiago e Juliana, 2021-08-10).

## Fatores de decisão

- Permitir várias instâncias da aplicação sem perder a sessão.
- Aproveitar infraestrutura existente: o Redis "que a gente já tem no ElastiCache" ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).
- Mudança mínima: "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael).

## Opções consideradas

1. **Manter a sessão em arquivo com uma única instância**, o paliativo do dia.
2. **Sessão no Redis.**
3. **Needs Input:** as fontes não citam outra alternativa, como sessão no banco ou afinidade de sessão (sticky session) no balanceador.

## Decisão

Opção escolhida: **2, sessão no Redis**, decidida "no mesmo movimento" dos anexos no S3 ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)). Em `4e96d46` o padrão de sessão passou a `redis`, e o do cache também. Em 2021-08-18 as duas instâncias voltaram ao balanceador.

### Prós e contras das opções

**Sessão em arquivo**
- Prós: padrão do framework, sem configuração.
- Contras: cada instância enxerga só as próprias sessões.

**Sessão no Redis**
- Prós: compartilhada por todas as instâncias; reaproveita o Redis da fila; troca de configuração apenas.
- Contras: o Redis passa a ser necessário também para o login do painel, e não só para a fila.

## Consequências

### Positivas
- As instâncias da aplicação ficaram sem estado de sessão local, e o login passou a funcionar alternando instância.

### Negativas
- O Redis acumula três papéis: fila, cache e sessão (`config/session.php`, `config/cache.php`, `.env.example`). Uma indisponibilidade dele afeta o login do painel e o envio de lembretes ao mesmo tempo. O postmortem de 2022 confirma o uso para "fila e sessões".

## Evidências

- **Commits:** `4e96d46` (sessões no Redis), `e4cf1d5` (introdução do Redis no projeto, para a fila).
- **Arquivos:** `config/session.php`, `config/cache.php`, `.env.example`, `docker-compose.yml`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18); `docs/ARQUITETURA.md` ("Autenticação", o modelo anterior); `docs/postmortems/2022-04-12-deploy-travado.md` ("Contexto da infraestrutura").
