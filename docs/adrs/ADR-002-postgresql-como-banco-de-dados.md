# ADR-002: PostgreSQL como banco de dados relacional

- **Status:** Accepted
- **Data:** 2019-04-02
- **Fonte da data:** ata do kickoff técnico (`contexto/atas/2019-04-02-kickoff-tecnico.md`), item 2, "Outros pontos de stack"
- **Decisores:** Rafael Lima (CTO)
- **Relações:** nenhuma declarada (a [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) depende desta)

## Contexto e problema

O MVP precisava de um banco relacional para guardar clínicas, usuários, profissionais, agenda e pacientes. A ata do kickoff registra a escolha em uma linha, sem discussão: "Banco: Postgres (o Rafael já deixou configurado)". O projeto inicial, criado um dia antes da reunião, já vinha com `DB_CONNECTION=pgsql` no `.env.example` (`c5c258b`).

## Fatores de decisão

- **Needs Input:** as fontes não trazem os critérios da escolha. A ata diz só que o banco "já" estava configurado pelo Rafael.
- Fato registrado depois, e que não pode ser lido como motivo da escolha: o isolamento por clínica decidido no mesmo kickoff ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)) usa schemas e `search_path`, recursos do PostgreSQL.

## Opções consideradas

1. **PostgreSQL**, a opção registrada.
2. **Needs Input:** nenhuma alternativa (MySQL, por exemplo, que é o padrão mais comum em projetos Laravel) aparece nas fontes. Falta saber se outra opção chegou a ser avaliada.

## Decisão

Opção escolhida: **PostgreSQL**.

**Needs Input:** o porquê. Ninguém das fontes registra o motivo, e quem decidiu (Rafael) já saiu da empresa. Não dá para afirmar que o banco foi escolhido para viabilizar os schemas por clínica: a ata trata as duas coisas em itens separados, e a de banco vem como fato consumado.

### Prós e contras das opções

**PostgreSQL**
- Prós, com evidência no código: suporte a schemas e `search_path`, usados no modelo de 2019 a 2022 (`7a4da6a`); comparação `ilike` na busca de pacientes por nome (`app/Http/Controllers/PacienteController.php`).
- Contras: **Needs Input**, as fontes não registram nenhum.

## Consequências

### Positivas
- Sustentou os dois modelos de multi-tenancy da história: schema por clínica ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)) e schema único com `tenant_id` ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).
- Em 2021 passou a ser gerenciado na AWS (RDS), segundo o postmortem e o Slack ([ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)).
- A escolha atravessou upgrades de versão sem troca de produto: Postgres 13 (`ea99585`), 15 (`3962b4f`) e 16 (`c83bd4a`); no HEAD, `postgres:16.15-alpine` no `docker-compose.yml`.

### Negativas
- Em 2020 o Postgres da VPS "já fica apertado de tarde" (Rafael, #arquitetura, 2020-02-12), o que pesou contra usar o próprio banco como fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).
- Em 2022, o fuso do Postgres (UTC) diferente do horário gravado nos agendamentos causou lembretes 3h adiantados (`81c9949`, #geral 2022-11-08).

## Evidências

- **Commits:** `c5c258b` (projeto inicial já com `pgsql`), `7a4da6a` (uso de `search_path` por schema), `c83bd4a` (Postgres 16).
- **Arquivos:** `config/database.php`, `.env.example`, `docker-compose.yml`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (linha "Banco: Postgres"); `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas").
