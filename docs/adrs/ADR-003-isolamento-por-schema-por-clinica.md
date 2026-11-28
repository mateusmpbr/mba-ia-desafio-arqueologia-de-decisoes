# ADR-003: Isolamento multi-tenant com um schema do PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Fonte da data:** ata do kickoff técnico (`contexto/atas/2019-04-02-kickoff-tecnico.md`), item 3
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte, seguindo orientação do advogado da empresa (Dr. Otávio)
- **Relações:**
  - superseded by [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema ia guardar dados de saúde de pacientes de várias clínicas, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra". Faltava escolher como separar as clínicas no banco.

## Fatores de decisão

- Orientação jurídica de isolamento forte por causa dos dados sensíveis (LGPD).
- Reduzir o risco de uma consulta sem filtro mostrar dados de outra clínica.
- Prazo curto do MVP, com uma única instância de banco ([ADR-002](ADR-002-postgresql-como-banco-de-dados.md)).

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`) no mesmo banco, com a aplicação trocando o `search_path` a cada requisição.
2. **Banco único com coluna `clinica_id`** em cada tabela, filtrada nas consultas.

## Decisão

Opção escolhida: **1, um schema por clínica**. A ata explica: "com schemas separados, uma consulta esquecida não enxerga outra clínica". O schema `public` ficou com o que é comum (`tenants`, `users`). Cada clínica ganhou um schema com profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos. A implementação teve três peças: o middleware `DefinirSchemaTenant` trocando o `search_path` (`7a4da6a`), as migrations da clínica em uma pasta separada aplicadas pelo comando `tenants:migrate` (`797ec44`) e o comando `tenants:criar` (`47031f4`).

### Prós e contras das opções

**Schema por clínica**
- Prós: uma consulta sem filtro não cruza clínicas; o isolamento vem da estrutura e não da disciplina de quem programa.
- Contras: foi preciso criar comandos próprios para migrar todos os schemas e para criar clínicas (Rafael já apontava isso na ata); toda migration nova da clínica tinha de ir para a pasta certa, ou "a tela quebra" (`docs/ARQUITETURA.md`).

**Coluna `clinica_id`**
- Prós: migrations e consultas comuns do framework (citado de forma indireta).
- Contras: "basta uma consulta sem o filtro para mostrar dados de outra clínica". Esse foi o motivo do descarte.

## Consequências

### Positivas
- O isolamento físico entre clínicas valeu de 2019 a 2022. O e-mail da DPO de 2022-05-03 diz que essa proteção vinha "de graça" pela separação.

### Negativas
- O tempo de migration cresceu com o número de clínicas: em 2022, com 380 schemas, `tenants:migrate` levou cerca de 5h30. Durante esse tempo houve estado misto e erro 500 para as clínicas não migradas (`docs/postmortems/2022-04-12-deploy-travado.md`).
- Foi preciso manter ferramentas próprias para migrar os schemas: progresso (`6d40f5d`), continuar quando um schema falha (`827eee1`) e log do tempo de cada schema (`d2bbdab`).
- Outras decisões tiveram de lidar com o schema. Em 2020 surgiu a dúvida de "em qual schema" ficaria uma tabela de fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)). Em 2021 os tokens da API foram para o schema da clínica, e o app passou a enviar o slug no cabeçalho `X-Clinica` ([ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md)).
- Foi substituída em 2022 pelo schema único com `tenant_id` ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). O schema por clínica foi removido em `827b1b7` (2022-06-28).

## Evidências

- **Commits:** `3b304c1` (wip tenancy), `7a4da6a` (schema por clínica e `search_path` no middleware), `797ec44` (`tenants:migrate`), `47031f4` (`tenants:criar`), `827b1b7` (remoção do schema por clínica).
- **Arquivos:** `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `database/migrations/tenant/2019_04_18_171000_create_agendamentos_table.php`, `docs/ARQUITETURA.md`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 3); `docs/ARQUITETURA.md` ("Banco de dados e clínicas"); `contexto/slack/arquitetura.md` (2019-05-14, middleware e `tenants:migrate` funcionando); `docs/postmortems/2022-04-12-deploy-travado.md`.
