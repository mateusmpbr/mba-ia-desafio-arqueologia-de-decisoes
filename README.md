# Horalis: arqueologia de decisões

Este repositório é o fork do desafio [Arqueologia de Decisões](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes). O objetivo foi reconstruir, a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`), as decisões arquiteturais da Horalis de 2019 a 2025 e o retrato da arquitetura de hoje, **sem inventar nada**. O enunciado original está no commit `683762f` (`git show 683762f:README.md`).

O código, a configuração, os testes e os rastros não foram alterados. Todo o trabalho está em `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e neste README.

## Como navegar a entrega

| Ordem | Onde | O que tem |
|---|---|---|
| 1 | este README | como o trabalho foi feito, os prompts, os erros da IA e as correções |
| 2 | [`docs/adrs/README.md`](docs/adrs/README.md) | índice: linha do tempo das 16 ADRs, grafo Mermaid de relações e 16 candidatos descartados pela regra dos 3 Es |
| 3 | [`docs/adrs/ADR-001…ADR-016`](docs/adrs/) | as ADRs em MADR, com status, data, relações, evidências (commits, arquivos, rastros), **Needs Input** e divergências entre fontes |
| 4 | [`docs/HLD.md`](docs/HLD.md) | o sistema no HEAD: objetivo, arquitetura, componentes, fluxos, dados, interfaces, escalabilidade, segurança, observabilidade e 14 riscos |
| 5 | [`docs/c4/`](docs/c4/) | `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers) e `horalis-c3.puml` (componentes da aplicação Laravel) |

Uma ordem possível de leitura das ADRs é por tema, seguindo as setas do grafo: forma do sistema (001 → 009 → 010), dados e multi-tenancy (002 → 003 → 014 → 015), infraestrutura (004 → 011 → 012/013) e lembretes (005 → 006 → 007 → 008 → 016).

Para validar os diagramas:

```
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|---|---|
| **Claude Code** (CLI, modelo Claude Opus) | agente principal, com acesso ao terminal. Leu as fontes na íntegra, rodou `git log`/`git show` para montar a linha do tempo e ler os diffs, cruzou commits com rastros, redigiu ADRs, índice, HLD e C4, e rodou as verificações automáticas. |
| **Plugins do curso** ([claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place)): `adrs-management` (`adr-analyzer`, `adr-generator`, `adr-linker`) e `diagrams-generator` (`c4-diagram-generator`) | usados como **prompts de referência**, lidos da cópia local e não instalados. Deles vieram a estrutura MADR, o filtro de "o que não é ADR", a detecção de relações (supersedes, amends, depends on) e as regras de sintaxe do C4-PlantUML. Foram adaptados ao formato pedido; ver abaixo. |
| **mermaid-cli** (`minlag/mermaid-cli`, via Docker) | renderizou o grafo do índice para confirmar que o Mermaid é válido antes de publicar. |
| **Script de verificação** (shell, gerado pela IA) | extraiu todos os hashes e caminhos entre crases de cada ADR e conferiu cada um com `git cat-file -e` e `git log main -- <caminho>`, os mesmos comandos do avaliador. |

## Como o trabalho foi organizado

1. **Rastros primeiro, na ordem do `contexto/LEIA-ME.md`.** O aviso da Camila ("material incompleto", "fonte, não verdade absoluta") virou regra de trabalho. Depois vieram as duas atas, o e-mail da DPO, os dois canais do Slack, o `docs/ARQUITETURA.md` (2019) e o postmortem (2022).
2. **Histórico completo do git.** `git log --reverse` com data e autor dos 164 commits, e depois `git show --stat` e diffs dos commits que os rastros mencionam ou que tocam infraestrutura, tenancy, lembretes, API e armazenamento. Commits sem rastro (Sentry, VPS → AWS, scheduler) ficaram marcados como candidatos a Needs Input.
3. **Código no HEAD.** Rotas, middlewares, `app/Tenancy`, `app/Lembretes`, jobs, comandos, models, migrations, `config/`, `docker-compose.yml`, `docker/` e testes. Essa leitura serviu para separar o que é atual do que é histórico: por exemplo, o S3 local de hoje é o S3Mock, não o MinIO citado no Slack.
4. **Mapa de candidatos.** Para cada decisão possível: data do primeiro registro, commits que a implementam, rastros com o porquê, alternativas citadas e o que ficou sem resposta. Cada candidato passou pela regra dos 3 Es: 16 viraram ADR e 16 foram descartados com justificativa no índice.
5. **ADRs em ordem cronológica.** A data de cada ADR é a da decisão, sustentada por um rastro ou commit citado nela. Em decisões do mesmo dia, a ordem não importa.
6. **Relações e grafo.** As relações foram declaradas só quando as fontes sustentam. Os pares de substituição e emenda aparecem nos dois lados, e o grafo tem exatamente uma seta por par declarado.
7. **HLD e C4 a partir do código do HEAD**, linkando as ADRs vigentes. O que vem só de rastros, como a produção na AWS, está marcado como tal. Riscos e opiniões ficaram no HLD, nunca nas ADRs.
8. **Verificação final:** hashes e caminhos (script), status, data e numeração de todas as ADRs, coerência entre as relações dos metadados e as setas do grafo, renderização do Mermaid e o `git diff --stat` de restrição contra o commit do base.

## Prompts escritos e adaptados

**1. Prompt de condução da sessão** (o pedido inicial ao Claude Code):

```
Você é um engenheiro e arquiteto de software sênior. Implemente o que foi solicitado em README.md.
O repositório atual já é o fork do repositório mba-ia-desafio-arqueologia-de-decisoes mencionado
no README.md. Além disso, o repositório claude-mkt-place mencionado no README.md possui uma cópia
local em _complementar/claude-mkt-place
```

**2. Instruções do `adr-generator` adaptadas ao formato do desafio.** O plugin, em português, traduz os status e o marcador, usa data DD-MM-AAAA, proíbe citar nomes de código e não cita commits. Também sugere, "em último caso", estimar a data como "data identificada menos 1 a 2 anos", o que seria inventar. A versão adaptada usada para cada ADR:

```
Gere UMA ADR em MADR, em português, para a decisão <X>, usando só as fontes listadas.
Regras que substituem as do adr-generator:
- Status em inglês, exatamente um de: Proposed, Accepted, Rejected, Deprecated, Superseded.
- Data AAAA-MM-DD = data da DECISÃO, igual à de um commit ou rastro que você citar na própria ADR.
  Nunca estime data. Se não houver registro, use a do primeiro commit que implementa e diga isso.
- Marcador literal "Needs Input" (não traduza), sempre dizendo O QUE falta saber.
  Todo "porquê", alternativa ou consequência sem fonte vira Needs Input; não preencha com o plausível.
- Seções: Contexto e problema; Fatores de decisão; Opções consideradas; Decisão (com prós e contras);
  Consequências (Positivas / Negativas); Divergências entre fontes (se houver); Evidências.
- Evidências: pelo menos um hash de commit e um caminho que exista no HEAD ou na história da main.
  Cite rastros com caminho e data da mensagem. Cite falas entre aspas, sem parafrasear como fato.
- Relações nos metadados só com: supersedes, superseded by, amends, amended by, depends on,
  relates to, sempre com link. Substituição e emenda nos dois lados do par.
- Se duas fontes divergem sobre o motivo, registre as duas, diga qual adotou e por quê
  (contemporaneidade, autoria, se trata do assunto explicitamente).
- Proibido: opinião sobre a decisão, riscos atuais (vão para o HLD), decisão nova.
```

**3. Filtro de candidatos (adaptado do `adr-analyzer` + regra dos 3 Es):**

```
Para cada candidato do mapa, responda com evidência (hash ou rastro):
Estrutural? muda componentes, fronteiras, dados ou integrações e custa caro desfazer?
Evidente?   há prova de escolha deliberada entre caminhos, ou é default, acidente,
            correção de bug ou consequência mecânica de outra decisão?
Estável?    vigorou de fato, ou foi experimento revertido / intenção nunca implementada?
Se falhar em qualquer E, NÃO é ADR (nem como Rejected): vai para a lista de descartados do índice
com o E que falhou e a justificativa.
```

**4. Entrada do `c4-diagram-generator` no lugar do FDD.** O gerador parte de um FDD, que este repositório não tem. A entrada usada foi o próprio HLD com o inventário do HEAD:

```
Gere C1, C2 e C3 em C4-PlantUML (!include <C4/...>) a partir do HLD em docs/HLD.md, não de FDD.
Só elementos que existem no HEAD: containers do docker-compose.yml (nginx, app, worker, scheduler,
postgres, redis, s3) mais o balanceador de produção citado nos rastros.
Nada que deixou de existir: VPS, cron do servidor, SMTP/mailhog, e-mail como canal, MinIO,
Meilisearch, schema por clínica, tenants:migrate.
No C2, toda Rel() com tecnologia/protocolo no 4º argumento. No C3, componentes do container Laravel.
Atenção à ordem dos argumentos: System_Ext(alias, label, descr) e Container(alias, label, techn, descr).
```

## Erros da IA que foram pegos

1. **Tratar como decisão o que era limpeza de código.** No mapa inicial, a IA listou "remoção do canal de e-mail dos lembretes" (`5b4aca3`, 2023-12-05) como candidata a ADR com Needs Input, porque nenhum rastro explica a remoção. **Evidência que derrubou:** o diff de `16d93d2` (2023-09-12) mostra que `config/lembretes.php` já tinha trocado `canal` por `canais = ['whatsapp', 'sms']`. O e-mail já estava fora da cadeia, e o canal padrão era SMS desde `ecca671` (2020). **Correção:** o item foi para a lista de descartados (falha no E de Evidente: é consequência da ADR-016, não decisão própria) e está citado como consequência na [ADR-016](docs/adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md).

2. **Descrever o ambiente de hoje com base em um rastro antigo.** Os rastros foram lidos antes do código. O #arquitetura de 2021-08-10 diz "minio no compose de dev", e o retrato inicial do ambiente montado pela IA trazia o MinIO como S3 local. **Evidência:** o `docker-compose.yml` do HEAD usa o S3Mock da Adobe, e `git show 23ac85a` (2025-07-08) mostra a troca do MinIO, junto com a porta, que passou de 9000 para 9090. **Correção:** o HLD e o C2 descrevem o S3Mock. A [ADR-012](docs/adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md) registra o MinIO só como histórico. A partir daí ficou a regra de que todo fato "atual" do HLD tem de ser conferido no arquivo do HEAD, não no Slack.

3. **Caminhos que não existem.** Nas primeiras versões das ADRs, a IA pôs entre crases um nome de pacote (`tymon/jwt-auth`), uma imagem Docker (`adobe/s3mock`) e um padrão de chave do S3 (`tenants/<id>/agendamentos/...`). Para o avaliador, esses textos parecem caminhos do repositório. **Evidência:** o script de verificação marcou os três, porque `git log main -- tymon/jwt-auth` volta vazio. **Correção:** os três foram reescritos como texto comum, e o script passou a rodar sem pendências em todas as ADRs, no índice e no HLD.

4. **Regra do plugin que inventaria datas.** O `adr-generator` manda, como último recurso, usar "data identificada menos 1 a 2 anos". Seguida à risca, essa regra produziria datas sem fonte, o que reprova o critério de data. **Correção:** a regra foi trocada por "data igual à de um commit ou rastro citado na ADR". É o caso da [ADR-011](docs/adrs/ADR-011-migracao-da-infraestrutura-para-aws.md), cujas fontes não dizem quando a migração para a AWS foi decidida: ela usa a data do anúncio no Slack (2021-06-07), e o resto ficou como Needs Input.

5. **Motivo "plausível" no lugar de Needs Input.** Na ADR da AWS, era tentador escrever que a migração aconteceu "por causa dos limites da VPS": disco a 85%, Postgres apertado, backups manuais. **Evidência:** nenhuma fonte liga esses fatos à migração; a mensagem de 2021-06-07 só anuncia que ela terminou. **Correção:** os fatos aparecem como "sinais, não motivos registrados", e o porquê ficou como Needs Input.

## Decisões de método

- **Divergência registrada:** o motivo da unificação do banco ([ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). A ata de 2022-05-20 diz "deploy, e explicitamente não economia". O #geral de 2023-10-17 diz "foi pra economizar no RDS". A ADR adota a ata e explica por quê. Também há a divergência GraphQL × REST ([ADR-009](docs/adrs/ADR-009-api-rest-versionada-na-url-no-monolito.md)).
- **Experimento não é ADR:** a POC de Scout + Meilisearch, revertida em três semanas, não virou ADR em nenhum status. Está no índice como descartada (falha no E de Estável).
- **Restrição do histórico:** nenhum rebase nem force push. O `.gitignore` foi mantido idêntico ao do base. A cópia local do `claude-mkt-place` em `_complementar/` fica fora do versionamento por `.git/info/exclude`, para não alterar arquivos fora das pastas permitidas.
