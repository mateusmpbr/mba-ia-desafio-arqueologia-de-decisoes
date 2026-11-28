# ADR-015: Schema único com coluna `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Fonte da data:** ata da reunião sobre multi-tenancy (`contexto/atas/2022-05-20-reuniao-tenancy.md`), opção (d) "Escolhida"
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)
  - relates to [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md)

## Contexto e problema

Em 2022-04-12, o deploy de uma coluna nova em `agendamentos` fez o `tenants:migrate` passar por 380 schemas, um a um, e levar cerca de 5h30. Enquanto isso, as clínicas ainda não migradas recebiam erro 500 no painel e no app, e lembretes falharam (`docs/postmortems/2022-04-12-deploy-travado.md`). Uma das ações do postmortem foi "Avaliar o modelo de multi-tenancy". A reunião de 2022-05-20 listou dois problemas que qualquer opção tinha de resolver: (1) o tempo de migration cresce com o número de clínicas, com previsão de passar de 600 até o fim de 2023; (2) durante o deploy existe um estado misto entre schemas.

## Fatores de decisão

- A migration deve rodar uma vez, qualquer que seja o número de clínicas.
- Acabar com o estado misto no deploy.
- Não depender de uma tecnologia que o time não domina.
- Não piorar a gestão de conexões, já que o limite do RDS "já é uma preocupação".
- Condição da DPO: criptografia de campo em produção antes da unificação ([ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)).

## Opções consideradas

1. **(a) Manter o schema por clínica, migrando em paralelo** (protótipo da Juliana: de 5h30 para cerca de 50 minutos com 8 processos).
2. **(b) Um banco por clínica.**
3. **(c) Schema único com Row Level Security (RLS) do Postgres.**
4. **(d) Schema único com `tenant_id` e escopo global na aplicação.**

## Decisão

Opção escolhida: **(d)**. Todas as tabelas da clínica ganham `tenant_id`. A trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação. O middleware `IdentificarTenant` identifica a clínica do usuário logado ou do dono do token e guarda o tenant da requisição. O `tenants:migrate` deixa de existir. Motivo registrado: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto".

Implementação: escopo global (`396964c`), middleware (`e75b0d0`), `tenant_id` no schema `public` (`08fab1a`), comando de cópia dos schemas com verificação de contagem (`f60eb60`), testes de isolamento (`f61f605`) e remoção do schema por clínica (`827b1b7`). A janela de migração em produção foi concluída num sábado, com "contagens batendo em todas as tabelas" (#arquitetura, 2022-06-27). Depois vieram a API identificando o tenant pelo dono do token (`9356b12`) e a remoção dos comandos de migração já executados (`d7a7363`).

### Prós e contras das opções

**(a) Paralelizar por schema**
- Prós: menor mudança; o tempo cai para perto de 50 minutos.
- Contras: "só reduz o tempo; não muda a natureza do problema". O tempo continua crescendo e o estado misto continua. Além disso, índices em paralelo podem derrubar o desempenho para todos (Thiago).

**(b) Banco por clínica**
- Prós: isolamento ainda mais forte (levantada "por completude").
- Contras: 380 bancos para migrar; conexões separadas para cada um; custo e gestão de conexões piores.

**(c) RLS**
- Prós: o filtro fica no banco. Rafael: "a ideia não é ruim em si e pode ser revisitada".
- Contras: conflita com o pool de conexões, pela variável de sessão por request e pelo risco de herdar a clínica da requisição anterior; "ninguém do time domina RLS".

**(d) `tenant_id` + escopo global**
- Prós: migration única; sem estado misto; volta ao `php artisan migrate` normal.
- Contras: uma consulta que fuja do escopo (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica; a separação física deixa de existir.

## Divergências entre fontes

**Sobre o motivo da unificação.** Na ata de 2022-05-20, o motivo é o deploy. O Thiago citou um efeito colateral, menos conexões e uma instância de RDS menor, e a ata diz: "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy". Já no #geral de 2023-10-17, a CEO escreve "a unificação do banco foi pra economizar no RDS", o Thiago responde "sim, a conta caiu bastante depois disso", e a frase vai para o slide do conselho.

**Fonte adotada: a ata de 2022-05-20.** Ela foi escrita no dia da decisão, por quem participou (redação do Marcos Teixeira), e trata do assunto explicitamente, separando motivo de efeito colateral. O postmortem e a ação "Avaliar o modelo de multi-tenancy" também ligam a mudança ao deploy. A mensagem de 2023 é de 17 meses depois, de quem não estava na reunião. A resposta do Thiago confirma só que a conta caiu, o que é compatível com o efeito colateral que ele mesmo previu, e não com um motivo. A economia fica registrada como consequência positiva, não como razão.

## Consequências

### Positivas
- Deploy com uma migration única e sem estado misto: `php artisan migrate`, que o entrypoint do contêiner roda na subida (`docker/entrypoint.sh`).
- Menos conexões e metadados; segundo o Thiago em 2023-10-17, a conta de infraestrutura "caiu bastante" (efeito colateral, ver Divergências).
- A API ficou mais simples: o tenant vem do dono do token Sanctum, e o cabeçalho `X-Clinica` deixou de ser usado ([ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md), `9356b12`).

### Negativas
- O isolamento depende da disciplina da aplicação. A mitigação combinada foi ter testes de isolamento na suíte (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) e revisar todo uso de `withoutGlobalScopes` ou `DB::table`.
- A reescrita do `lembretes:enfileirar` na unificação introduziu um bug de fuso: a comparação usava o `now()` do Postgres em UTC, e os lembretes saíram cerca de 3h adiantados até o hotfix de 2022-11-08 (`81c9949`, #geral).
- **Needs Input:** a ata previa que "os jobs carregam o `tenant_id` no payload". No HEAD, o job de lembrete carrega só o id do agendamento e não ativa o contexto de tenant (`app/Jobs/EnviarLembreteAgendamento.php`). Falta saber se a mudança foi intencional. A análise do risco está no HLD.

## Evidências

- **Commits:** `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no schema public com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento entre clínicas), `827b1b7` (remove o schema por clínica), `9356b12` (tenant identificado pelo dono do token).
- **Arquivos:** `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `app/Console/Commands/UnificarSchemas.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Rastros:** `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-05-20 e 2022-06-27); `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
