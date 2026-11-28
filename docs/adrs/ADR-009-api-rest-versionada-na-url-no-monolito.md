# ADR-009: API REST para o app do paciente, com versão na URL, dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Fonte da data:** discussão do #arquitetura de 2021-02-17 (`contexto/slack/arquitetura.md`), "fechado: REST, /api/v1, Sanctum com um token por dispositivo"
- **Decisores:** Rafael Lima, Beatriz Nogueira
- **Relações:**
  - relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto e problema

Em 2021 a empresa fechou o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então tudo no sistema era Blade ([ADR-001](ADR-001-monolito-laravel-com-blade.md)). O app precisava de uma API. App de loja não deixa forçar atualização, e "tem paciente que vai ficar meses com a versão velha instalada" (Beatriz).

## Fatores de decisão

- Não quebrar o contrato com versões antigas do app instaladas nos celulares.
- Ver a versão com facilidade nos logs e no roteamento.
- Simplicidade no cliente: no app, a versão é "só a base url".
- Aproveitar o monólito existente: "a api mora no mesmo monolito, em routes/api.php" (Rafael).

## Opções consideradas

1. **REST com a versão na URL** (prefixo `v1`), proposta da Beatriz.
2. **REST com a versão em cabeçalho**, levantada pelo Marcos como "mais correto".
3. **API GraphQL**, prevista nos "Próximos passos" do `docs/ARQUITETURA.md` de 2019.

## Decisão

Opção escolhida: **1, REST com a versão na URL, em `routes/api.php` do próprio monólito**. Rafael: "vai de URL. simples". Se o contrato mudar muito, "vira /api/v2 e a v1 continua viva até o pessoal atualizar". Os endpoints da v1 entraram entre `c1f87bc` e `b267361`, com testes em `4f09b9c`. A v1 foi a produção em 2021-03-24.

### Prós e contras das opções

**Versão na URL**
- Prós: "mais fácil de enxergar no log e de rotear"; no app é só a base url.
- Contras: a Beatriz admite que a versão no cabeçalho "até seria" mais correta.

**Versão em cabeçalho**
- Prós: considerada "mais correta" pelo Marcos.
- Contras: mais difícil de ver no log e de rotear, segundo a Beatriz.

**GraphQL**
- **Needs Input:** a opção está no documento de 2019, mas não aparece na discussão de 2021. Não há registro de que tenha sido avaliada ou descartada, nem por quê.

## Divergências entre fontes

O `docs/ARQUITETURA.md` (julho de 2019) prevê "App do paciente em React Native, consumindo uma API GraphQL". O #arquitetura de 2021-02-17 e o código (`routes/api.php`) mostram uma API REST. **Fonte adotada: o Slack de 2021 e o código.** O documento de 2019 registra uma intenção futura, escrita dois anos antes, e não foi atualizado depois de julho de 2019. A discussão de 2021 é a decisão de fato, e o código no HEAD a confirma. Sobre o React Native, o app não está no repositório, e nenhuma fonte de 2021 diz qual tecnologia ele usa.

## Consequências

### Positivas
- O contrato ficou estável: com o upgrade para o Laravel 10, "a api não mudou nada pra fora" (2023-07-05), e "o app 3.0 continua usando /api/v1, não precisou de v2" (Beatriz, 2023-08-01).
- Novas capacidades entraram na v1 sem quebrar o contrato: paginação (`1cd87ff`), dados de profissional e serviço (`5da94bb`) e reagendamento por um campo opcional (`09c6423`).

### Negativas
- A API depende do mesmo deploy e da mesma base de código do painel. No incidente de 2022-04-12, o app também recebeu erro 500 (postmortem).
- A promessa de manter a v1 "viva" depois de uma v2 ainda não foi testada: até o HEAD só existe a v1.

## Evidências

- **Commits:** `c1f87bc` (horários livres do profissional), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes dos endpoints da v1), `09c6423` (reagendamento pelo app).
- **Arquivos:** `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`, `tests/Feature/Api/AgendamentosTest.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24, 2023-07-05, 2023-08-01); `docs/ARQUITETURA.md` ("Próximos passos").
