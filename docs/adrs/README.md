# Decisões arquiteturais da Horalis (2019–2025)

Este é o ponto de partida para as decisões arquiteturais da Horalis. As ADRs abaixo foram reconstruídas a partir do código, do histórico do git e dos rastros: `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Elas estão no formato MADR e numeradas na ordem cronológica das decisões. Cada uma cita os commits, os arquivos e os rastros em que se apoia. Onde as fontes não respondem, a ADR traz a marcação **Needs Input**, dizendo o que falta saber.

Status usados: `Proposed`, `Accepted`, `Rejected`, `Deprecated`, `Superseded`. Relações: `supersedes` / `superseded by`, `amends` / `amended by`, `depends on`, `relates to`.

## Linha do tempo

| # | Data | Título | Status | Relações |
|---|------|--------|--------|----------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | 2019-04-02 | Monólito Laravel com telas renderizadas no servidor em Blade | Accepted | relates to ADR-009 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | 2019-04-02 | PostgreSQL como banco de dados relacional | Accepted | — |
| [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) | 2019-04-02 | Isolamento multi-tenant com um schema do PostgreSQL por clínica | Superseded | superseded by ADR-015; depends on ADR-002 |
| [ADR-004](ADR-004-hospedagem-em-vps-unica.md) | 2019-04-02 | Hospedagem de produção em uma VPS única | Superseded | superseded by ADR-011 |
| [ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md) | 2019-06-03 | Envio síncrono de lembretes por um comando agendado | Superseded | superseded by ADR-006 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) | 2020-02-12 | Fila no Redis com worker dedicado para o envio de lembretes | Accepted | supersedes ADR-005 |
| [ADR-007](ADR-007-abstracao-de-canais-de-lembrete.md) | 2020-03-10 | Abstração de canal de lembrete (interface `CanalLembrete`) | Accepted | depends on ADR-006 |
| [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md) | 2020-03-10 | SMS via Twilio como canal dos lembretes | Accepted | depends on ADR-007; amended by ADR-016 |
| [ADR-009](ADR-009-api-rest-versionada-na-url-no-monolito.md) | 2021-02-17 | API REST para o app do paciente, com versão na URL, dentro do monólito | Accepted | relates to ADR-001 |
| [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md) | 2021-02-17 | Autenticação da API com tokens opacos do Laravel Sanctum | Accepted | depends on ADR-009; relates to ADR-015 |
| [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md) | 2021-06-07 | Migração da produção da VPS para a AWS com serviços gerenciados | Accepted | supersedes ADR-004 |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | 2021-08-10 | Anexos no Amazon S3 com download por URL pré-assinada | Accepted | depends on ADR-011; relates to ADR-013 |
| [ADR-013](ADR-013-sessoes-no-redis.md) | 2021-08-10 | Sessões do painel no Redis | Accepted | depends on ADR-011; relates to ADR-006, ADR-012 |
| [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) | 2022-05-04 | Criptografia em nível de campo para CPF e notas clínicas, com hash do CPF para busca | Accepted | — |
| [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) | 2022-05-20 | Schema único com coluna `tenant_id` e escopo global na aplicação | Accepted | supersedes ADR-003; depends on ADR-014; relates to ADR-010 |
| [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) | 2023-09-12 | WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS | Accepted | amends ADR-008; depends on ADR-007 |

As decisões do mesmo dia (2019-04-02, 2020-03-10, 2021-02-17, 2021-08-10) saíram da mesma reunião ou da mesma conversa, e a ordem entre elas não tem significado. A última decisão identificada é de 2023. De 2024 e 2025 o histórico traz apenas correções, refatorações, ajustes de configuração e de ambiente de desenvolvimento, analisados na lista de candidatos descartados abaixo.

### Leitura por tema

- **Forma do sistema:** ADR-001 → ADR-009 → ADR-010.
- **Dados e multi-tenancy:** ADR-002 → ADR-003 → (incidente de 2022-04-12) → ADR-014 → ADR-015.
- **Infraestrutura:** ADR-004 → ADR-011 → ADR-012 e ADR-013.
- **Lembretes:** ADR-005 → ADR-006 → ADR-007 → ADR-008 → ADR-016.

## Grafo de relações

Cada seta corresponde a uma relação declarada nos metadados das ADRs, com uma seta por par. As caixas tracejadas são decisões `Superseded`.

```mermaid
flowchart TB
    ADR001["ADR-001<br/>Monólito Laravel + Blade"]
    ADR002["ADR-002<br/>PostgreSQL"]
    ADR003["ADR-003<br/>Schema por clínica"]
    ADR004["ADR-004<br/>VPS única"]
    ADR005["ADR-005<br/>Lembretes síncronos"]
    ADR006["ADR-006<br/>Fila Redis + worker"]
    ADR007["ADR-007<br/>Interface CanalLembrete"]
    ADR008["ADR-008<br/>SMS via Twilio"]
    ADR009["ADR-009<br/>API REST /api/v1"]
    ADR010["ADR-010<br/>Sanctum"]
    ADR011["ADR-011<br/>Migração para AWS"]
    ADR012["ADR-012<br/>Anexos no S3"]
    ADR013["ADR-013<br/>Sessões no Redis"]
    ADR014["ADR-014<br/>Criptografia de campo"]
    ADR015["ADR-015<br/>Schema único + tenant_id"]
    ADR016["ADR-016<br/>WhatsApp + fallback SMS"]

    ADR003 -->|depends on| ADR002
    ADR006 -->|supersedes| ADR005
    ADR007 -->|depends on| ADR006
    ADR008 -->|depends on| ADR007
    ADR009 ---|relates to| ADR001
    ADR010 -->|depends on| ADR009
    ADR011 -->|supersedes| ADR004
    ADR012 -->|depends on| ADR011
    ADR013 -->|depends on| ADR011
    ADR013 ---|relates to| ADR006
    ADR013 ---|relates to| ADR012
    ADR015 -->|supersedes| ADR003
    ADR015 -->|depends on| ADR014
    ADR015 ---|relates to| ADR010
    ADR016 -->|amends| ADR008
    ADR016 -->|depends on| ADR007

    classDef superseded stroke-dasharray: 5 5;
    class ADR003,ADR004,ADR005 superseded;
```

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es. Uma decisão só vira ADR se for, ao mesmo tempo:
- **Estrutural:** muda a forma do sistema (componentes, fronteiras, dados, integrações) e custa caro desfazer;
- **Evidente:** há prova nas fontes de que houve uma escolha deliberada entre caminhos, e não só um default, um acidente ou uma consequência mecânica de outra decisão;
- **Estável:** vigorou de fato por um tempo relevante, e não foi um experimento desfeito em seguida.

Os candidatos abaixo falharam em pelo menos um E. Quando o fato é relevante para o sistema de hoje, ele aparece no [HLD](../HLD.md).

| # | Candidato | Evidência | E que falha | Justificativa |
|---|-----------|-----------|-------------|---------------|
| 1 | Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`; reverts `c99efbb`, `307e564`, `a9de541`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | **Estável** | Foi um teste com prazo ("é teste. duas semanas e a gente decide", Rafael), revertido em três semanas: "não compensou" por ser mais um serviço para manter, com ganho pequeno para o volume. Não restou nada no HEAD. O desfecho também não é uma decisão nova: a busca no banco, que já existia (`81630eb`), simplesmente continuou. Por isso não cabe nem como ADR `Rejected`: uma ADR registraria um experimento como se fosse decisão arquitetural. |
| 2 | Troca do php-cs-fixer pelo Pint | `d747518`, `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | **Estrutural** | É ferramenta de formatação de código. Não altera componentes, dados nem integrações, e trocá-la custa um commit de formatação. É convenção de desenvolvimento, não arquitetura. |
| 3 | Upgrades de Laravel e PHP (5.8 → 6 → 8 → 9 → 10; PHP 7.4 → 8.2) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05: "nada, só dependência") | **Estrutural** / **Evidente** | São manutenção da escolha já registrada na [ADR-001](ADR-001-monolito-laravel-com-blade.md). Nenhum upgrade mudou a forma do sistema nem o contrato da API, e não houve alternativas em jogo. |
| 4 | Upgrades de versão do PostgreSQL e do Redis | `ea99585`, `3962b4f`, `c83bd4a` | **Estrutural** | Mesma tecnologia, versão nova: manutenção das [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) e [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md). |
| 5 | Ajuste de `timeout`, `tries` e `backoff` dos jobs e do worker | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Estrutural** | É calibragem de parâmetros operacionais dentro da fila já decidida na [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), para corrigir um sintoma (jobs presos e SMS repetidos). Os valores estão no HLD. |
| 6 | Remoção do canal de e-mail dos lembretes | `5b4aca3`; `16d93d2` (o e-mail já fica fora da cadeia `canais`) | **Evidente** | O e-mail deixou de ser canal padrão em 2020 (`ecca671`) e ficou fora da cadeia de canais com a [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md). O commit de 2023-12-05 só apaga código morto e não tem discussão própria. É consequência de decisões já registradas. |
| 7 | Scheduler em contêiner próprio (`schedule:work`) | `d93c79b` | **Evidente** | Não há rastro de discussão nem de alternativa. Uma semana depois do fim da VPS, o cron do servidor deixou de existir, e o agendador foi para um contêiner. É desdobramento da [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md), citado nela, e o contêiner aparece no HLD e no C4. |
| 8 | Evento `AgendamentoStatusAlterado` com listeners (log de status e aviso à lista de espera) | `8aad4ed`, `9c5c3ab`, `3f24942` | **Estrutural** | É padrão de design local dentro do monólito: os listeners são síncronos, no mesmo processo, sem fila nem integração nova. É fácil de mudar e não tem discussão registrada. |
| 9 | Extração da disponibilidade da agenda para um serviço | `e3b2252`, `a09664a`, `8cd4f7d` | **Estrutural** | Refatoração interna para reaproveitar a mesma regra no painel e na API. Não muda fronteiras nem dados. Aparece no C3 e no HLD como componente. |
| 10 | "Próximos passos" do documento de 2019: microsserviço da agenda e app consumindo GraphQL | `docs/ARQUITETURA.md` (`dd800dc`) | **Evidente** / **Estável** | Eram intenções futuras, e nenhum commit as implementou. Não há decisão tomada para registrar. A divergência com a API REST está na [ADR-009](ADR-009-api-rest-versionada-na-url-no-monolito.md), e a pergunta sobre o microsserviço está como Needs Input na [ADR-001](ADR-001-monolito-laravel-com-blade.md). |
| 11 | Push notification do app | `contexto/slack/arquitetura.md` (2021-11-03, "PR de push notification do app") | **Evidente** | Só existe essa menção a um PR. Nenhum commit no repositório trata disso, e o app não está aqui. Não há como sustentar a decisão com evidência. |
| 12 | Regras de deploy: sem deploy na sexta, janela fora do horário comercial, congelamento de fim de ano | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2022-12-15); `docs/postmortems/2022-04-12-deploy-travado.md` (ações); `contexto/slack/geral.md` (2024-12-13) | **Estrutural** | São práticas de processo e operação, não decisões sobre a estrutura do software. |
| 13 | Trava no cache contra lembrete duplicado na fila | `8142e75`; `contexto/slack/arquitetura.md` (2020-02-12) | **Estrutural** | Detalhe de implementação da [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), discutido e citado dentro dela. |
| 14 | Correção do fuso no enfileiramento de lembretes ("agora" no fuso da clínica) | `81c9949`, `a00525b`; `contexto/slack/geral.md` (2022-11-08) | **Estrutural** / **Evidente** | É correção de bug, não escolha entre alternativas. Fica registrada como consequência negativa na [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) e como risco no HLD. |
| 15 | Ambiente de desenvolvimento: entrypoint que aguarda o Postgres e roda migrate/seed, S3 local (MinIO → S3Mock), imagens com tag fixa, banco de testes | `eff7ee9`, `23ac85a`, `989d7cc`, `5bedfc9`, `9ca4b39` | **Estrutural** | Afetam só o ambiente local de desenvolvimento e testes, não a arquitetura do sistema em produção. |
| 16 | Canal de log diário e depois `stderr` | `abd9fdd`, `69b2887` | **Estrutural** / **Evidente** | Troca de configuração sem discussão. A ida para `stderr` acompanha a preparação para o balanceador (ADR-011). O estado atual está no HLD, em Observabilidade. |

## Como estas ADRs foram produzidas

O processo, os prompts e os erros da IA que foram corrigidos estão no [README da raiz](../../README.md). Em resumo: as fontes foram lidas na íntegra; a linha do tempo foi montada pelo `git log`; cada candidato foi cruzado com os rastros; e cada hash e caminho citado foi conferido com `git cat-file -e` e `git log main -- <caminho>` antes do commit.
