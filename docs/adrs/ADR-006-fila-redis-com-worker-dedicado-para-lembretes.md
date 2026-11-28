# ADR-006: Fila no Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Fonte da data:** discussão do #arquitetura de 2020-02-12 (`contexto/slack/arquitetura.md`), "fechado: redis + worker dedicado"
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - supersedes [ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md)

## Contexto e problema

Em fevereiro de 2020 o comando síncrono de lembretes ([ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md)) passou a levar até 14 minutos. Com o cron a cada 10 minutos, execuções se sobrepunham, e pacientes recebiam o mesmo lembrete duas ou três vezes; a Clínica Movimento reclamou mais de uma vez. O envio era uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde. O time decidiu "tirar o envio de dentro do comando" e precisava escolher como.

## Fatores de decisão

- Resolver ao mesmo tempo a duplicação e o tempo de execução, e não só a duplicação.
- Não aumentar a carga do Postgres, que "já fica apertado na VPS de tarde".
- Não depender de um provedor de nuvem que o time não usava.
- Infraestrutura leve, que coubesse na VPS ([ADR-004](ADR-004-hospedagem-em-vps-unica.md)).

## Opções consideradas

1. **Só `withoutOverlapping` no agendamento**, como paliativo.
2. **Fila com driver `database`**, usando a tabela `jobs` no Postgres.
3. **Fila no Amazon SQS.**
4. **Fila no Redis**, com um worker em contêiner separado.

## Decisão

Opção escolhida: **4, Redis com worker dedicado**. O comando virou `lembretes:enfileirar`: ele só seleciona o que tem de sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá" (Rafael). O `withoutOverlapping` entrou junto, e uma trava no cache por agendamento impede despachar o mesmo lembrete duas vezes (`8142e75`). A fila entrou em produção em 2020-02-17, com o worker no contêiner `worker` e o supervisor reiniciando o processo se ele cair.

### Prós e contras das opções

**Só `withoutOverlapping`**
- Prós: mudança mínima.
- Contras: "a execução seguinte só pula e os lembretes atrasam. resolve a duplicação, não o tempo" (Juliana).

**Fila `database`**
- Prós: "o mais fácil, não precisa subir nada novo" (Marcos).
- Contras: o worker faz polling e lock na tabela o tempo todo, o que pesaria no Postgres; e ficava a dúvida de "em qual schema essa tabela ficaria", por causa da [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) (Rafael).

**SQS**
- Prós: "seria legal" (Juliana).
- Contras: o time não estava na AWS; "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Rafael).

**Redis + worker**
- Prós: leve; tem suporte pronto no Laravel; o envio sai do comando e o tempo do comando deixa de depender do SMTP.
- Contras: mais um serviço (Redis) e mais um processo (worker) para operar.

## Consequências

### Positivas
- O enfileirar passou a rodar em 3 segundos, e não houve mais reclamação de lembrete duplicado (#arquitetura, 2020-02-17 e 2020-02-18).
- A fila virou base das decisões de canais seguintes ([ADR-007](ADR-007-abstracao-de-canais-de-lembrete.md)). No incidente de 2022 os jobs "ficaram no Redis e puderam ser reprocessados" (postmortem).
- O Redis também passou a guardar as sessões em 2021 ([ADR-013](ADR-013-sessoes-no-redis.md)).
- No HEAD: o worker roda `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` (`docker-compose.yml`), e o job tem `timeout`, `tries` e `backoff` ajustados em 2024 (`83763e2`).

### Negativas
- Job, worker e conexão Redis têm timeouts que precisam ficar coerentes entre si. Em 2024, com o Twilio instável, o worker matava o job antes do timeout do próprio job, o job voltava para a fila e alguns SMS saíram repetidos (#arquitetura, 2024-03-12).
- **Needs Input:** depois da migração para a AWS em 2021 ([ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)), o Redis passou ao ElastiCache. Nenhuma fonte diz se o "a gente revê" sobre o SQS chegou a ser revisto.

## Evidências

- **Commits:** `e4cf1d5` (Redis e worker no docker-compose), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `6252025` (tabela de failed jobs), `8142e75` (evita lembrete duplicado na fila).
- **Arquivos:** `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `config/queue.php`, `docker-compose.yml`, `scripts/supervisor/horalis-worker.conf`.
- **Rastros:** `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18; 2024-03-12); `docs/postmortems/2022-04-12-deploy-travado.md` ("O que funcionou").
