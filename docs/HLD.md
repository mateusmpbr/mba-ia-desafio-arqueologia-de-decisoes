# HLD: Horalis, estado atual

- **Referência:** HEAD da `main` (último commit do sistema: `989d7cc`, 2025-11-18). Os commits posteriores são só de documentação.
- **Escopo:** o sistema como está hoje, conferido no código. A história de cada escolha está nas [ADRs](adrs/README.md).
- **Fontes de produção:** o repositório contém só o ambiente de desenvolvimento (`docker-compose.yml`). O que este documento diz sobre produção vem dos rastros mais recentes que tratam do assunto (#arquitetura de 2021, postmortem de 2022, ata de 2022) e está marcado como tal.

Diagramas C4 deste mesmo estado: [C1](c4/horalis-c1.puml), [C2](c4/horalis-c2.puml) e [C3](c4/horalis-c3.puml).

---

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. Do ponto de vista técnico, o sistema precisa:

1. dar à equipe da clínica (recepção, profissionais, admin) um painel web para gerir agenda, pacientes, anexos e lista de espera;
2. expor ao app do paciente uma API estável e versionada para ver horários livres, marcar, remarcar, listar e cancelar agendamentos;
3. enviar lembretes automáticos de consulta pelo canal com mais chance de leitura (WhatsApp, com SMS de reserva);
4. manter isolados os dados de cada clínica, com proteção extra para os dados sensíveis (CPF e notas clínicas), por exigência da LGPD;
5. permitir deploy com migration única e várias instâncias da aplicação.

## 2. Arquitetura geral

Monólito Laravel 10 / PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)). A mesma base de código roda em três papéis:

| Processo | Comando | Função |
|---|---|---|
| **app** (PHP-FPM, atrás do nginx) | `php-fpm` | painel Blade (`routes/web.php`) e API REST `/api/v1` (`routes/api.php`) |
| **worker** | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | processa os jobs de lembrete ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)) |
| **scheduler** | `php artisan schedule:work` | dispara `lembretes:enfileirar` a cada 10 minutos (`app/Console/Kernel.php`) |

Serviços de apoio: **PostgreSQL** ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)), em schema único com `tenant_id` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)); **Redis**, para fila, cache e sessão ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-013](adrs/ADR-013-sessoes-no-redis.md)); e **armazenamento de objetos S3**, para anexos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

Integrações externas: **WhatsApp Cloud API (Meta)** e **Twilio (SMS)** para lembretes ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md), [ADR-008](adrs/ADR-008-sms-via-twilio-como-canal-de-lembrete.md)), e **Sentry** para erros.

```
 Recepção/profissional ──HTTPS──► [balanceador]* ──► nginx ──FastCGI──► app (Laravel: painel Blade + API v1)
 App do paciente ───HTTPS/JSON──►        │                                 │      │        │
                                                                     PostgreSQL  Redis   S3 (anexos)
 Navegador ◄── URL pré-assinada (10 min) ─────────────────────────────────────────────────┘
 scheduler ──(a cada 10 min) lembretes:enfileirar ──► Redis (fila notificacoes) ──► worker ──► WhatsApp Cloud API / Twilio
 app, worker, scheduler ──► Sentry
 * produção (AWS), segundo os rastros; não está no repositório
```

**Desenvolvimento** (`docker-compose.yml`): sete contêineres, `nginx` (porta 8080), `app`, `worker`, `scheduler`, `postgres` (16), `redis` (7.2) e `s3` (S3Mock da Adobe, porta 9090, bucket `horalis-anexos`). O `app` aguarda o Postgres e roda `migrate` e `db:seed` na subida (`docker/entrypoint.sh`). Os canais de lembrete usam o driver `log`.

**Produção** (segundo os rastros, [ADR-011](adrs/ADR-011-migracao-da-infraestrutura-para-aws.md)): AWS, com Postgres no RDS (uma instância), Redis no ElastiCache, bucket S3 privado com criptografia e uma role restrita a put/get, duas ou mais instâncias da aplicação atrás de um balanceador, contêiner de worker e deploy por pipeline. O repositório não contém infraestrutura como código; ver Riscos.

## 3. Componentes

Componentes do container da aplicação (detalhados no [C3](c4/horalis-c3.puml)):

| Componente | Onde | Responsabilidade |
|---|---|---|
| **Painel web** | `app/Http/Controllers/AgendaController.php`, `app/Http/Controllers/AgendamentoController.php`, `app/Http/Controllers/PacienteController.php`, `app/Http/Controllers/ProfissionalController.php`, `app/Http/Controllers/ListaEsperaController.php`, `app/Http/Controllers/AnexoController.php`, `resources/views/` | telas Blade da recepção: agenda do dia, novo agendamento, mudança de status, pacientes (cadastro, ficha, busca por nome e por CPF), profissionais, lista de espera, upload e download de anexos |
| **Autenticação do painel** | `app/Http/Controllers/Auth/LoginController.php` | login por e-mail e senha, com sessão no Redis ([ADR-013](adrs/ADR-013-sessoes-no-redis.md)) |
| **API v1** | `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php` | REST para o app ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url-no-monolito.md)) |
| **Autenticação da API** | `app/Http/Controllers/Api/V1/AuthController.php`, Sanctum | emite um token opaco por dispositivo para o paciente ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)) |
| **Tenancy** | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/` | identifica a clínica pelo usuário logado ou pelo dono do token, guarda o tenant em `TenantContext` e aplica `TenantScope` e o preenchimento de `tenant_id` pela trait `BelongsToTenant` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)) |
| **Disponibilidade** | `app/Agenda/Disponibilidade.php` | horários livres, conflito de horário, bloqueios e feriados (`config/feriados.php`); usada pelo painel e pela API |
| **Armazenamento de anexos** | `app/Anexos/ArmazenamentoAnexos.php` | grava no S3 com prefixo por clínica e agendamento; gera URL temporária de 10 minutos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)) |
| **Criptografia** | casts `encrypted` em `app/Models/Paciente.php` e `app/Models/Agendamento.php`; `app/Criptografia/HashCpf.php` | CPF e notas clínicas cifrados; `cpf_hash` HMAC-SHA256 para busca e unicidade ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)) |
| **Eventos de agendamento** | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | a cada mudança de status, registra no log e, em cancelamento, marca como avisadas as entradas da lista de espera do mesmo dia e profissional (síncrono) |
| **Enfileirador de lembretes** | `app/Console/Commands/EnfileirarLembretes.php` | por clínica, no fuso da clínica, seleciona agendamentos `agendado`/`confirmado` das próximas 24h sem lembrete e despacha um job por agendamento, com trava no cache de 1h |
| **Envio de lembretes** | `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | job na fila `notificacoes` (`timeout` 30s, `tries` 3, `backoff` 30/120/300s). Monta a mensagem e envia por `CanalLembrete` ([ADR-007](adrs/ADR-007-abstracao-de-canais-de-lembrete.md)); `FabricaDeCanais` monta `CanalComFallback` com `WhatsAppCloud` e `SmsTwilio`, ou `LogCanal` com o driver `log` |
| **Comandos operacionais** | `app/Console/Commands/RelatorioFaltas.php`, `app/Console/Commands/CriptografarDadosPacientes.php` | `relatorios:faltas <clinica> --mes=` (taxa de faltas por profissional); `pacientes:criptografar` (conversão de dados legados) |
| **Health check** | `routes/web.php` (`GET /health`) | responde `{"status":"ok"}` para o balanceador |

## 4. Fluxo de requisição

### 4.1 Painel: criar agendamento

1. O navegador envia `POST /agendamentos` → balanceador → nginx → PHP-FPM.
2. O grupo `web` aplica cookies criptografados, sessão (Redis) e CSRF.
3. `auth` resolve o `User` da sessão; `tenant` (`IdentificarTenant`) carrega o `Tenant` de `user.tenant_id` e o guarda no `TenantContext`. Sem usuário, 401; sem clínica, 403.
4. `AgendamentoController@store` valida a entrada, com `exists` restrito ao `tenant_id`, e usa `Disponibilidade` para recusar dia bloqueado ou conflito de horário.
5. `Agendamento::create` recebe o `tenant_id` do contexto pela trait `BelongsToTenant`, e as notas clínicas são cifradas pelo cast.
6. A resposta é um redirect para a agenda do dia.

### 4.2 App: login e marcação

1. `POST /api/v1/auth/token` com `{email, senha, clinica}`: o slug define o tenant, o paciente é buscado no escopo dessa clínica, a senha é conferida e um token Sanctum é emitido com o nome do dispositivo.
2. `GET /api/v1/horarios?profissional_id&servico_id&data`: `auth:sanctum` resolve o `Paciente` dono do token, e `tenant` define a clínica pelo `tenant_id` dele. A data no passado é rejeitada, e `Disponibilidade::horariosLivres` calcula as faixas no fuso da clínica.
3. `POST /api/v1/agendamentos`: em uma transação, faz `lockForUpdate` no profissional, confere conflito (409) e se o horário pertence à agenda (422), e cria o agendamento. Com `reagendar_de`, cancela o anterior, o que dispara o evento de status.
4. `DELETE /api/v1/agendamentos/{id}`: só encontra agendamentos do próprio paciente (404 para os de outro) e muda o status para `cancelado`.

### 4.3 Lembrete

1. O `scheduler` roda `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping`.
2. Para cada clínica: calcula o "agora" no fuso dela, seleciona os agendamentos da janela de 24h e, se `Cache::add` conseguir a trava, despacha o job `EnviarLembreteAgendamento` na fila `notificacoes` do Redis.
3. O `worker` executa o job: recarrega o agendamento, ignora se ele foi cancelado ou já lembrado e envia por `CanalComFallback`. O WhatsApp vai se o paciente tem `aceita_whatsapp` e telefone; se falhar ou não houver aceite, vai SMS. Depois grava `lembrete_enviado_em`.
4. Se nenhum canal conseguir enviar, a falha é lançada, o job volta a ser tentado com backoff e, esgotadas as tentativas, vai para `failed_jobs`.

### 4.4 Anexo

Upload: `POST /agendamentos/{id}/anexos` (PDF, JPG, PNG ou TXT, até 10 MB) → S3 com Content-Type → linha em `anexos`. Download: `GET /anexos/{id}` → confere a clínica pelo escopo → redirect para a URL pré-assinada do S3, válida por 10 minutos.

## 5. Modelo de dados

PostgreSQL, **schema único** (`public`). As tabelas da clínica levam `tenant_id` com FK para `tenants` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).

| Tabela | Principais colunas | Observações |
|---|---|---|
| `tenants` | `nome`, `slug` (único), `timezone` | a clínica; não tem escopo de tenant |
| `users` | `tenant_id`, `name`, `email` (único global), `password`, `papel` (`admin`, `recepcao`, `profissional`) | equipe da clínica |
| `profissionais` | `tenant_id`, `nome`, `especialidade`, `registro`, `ativo` | |
| `servicos` | `tenant_id`, `nome`, `duracao_minutos` | a duração define o fim do agendamento |
| `disponibilidades` | `tenant_id`, `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | faixas semanais |
| `bloqueios` | `tenant_id`, `profissional_id` (nulo = clínica inteira), `data`, `data_fim`, `motivo` | férias, folgas; feriados vêm de `config/feriados.php` |
| `pacientes` | `tenant_id`, `nome`, `cpf` (**cifrado**), `cpf_hash` (HMAC, indexado), `telefone`, `email` (único por clínica), `data_nascimento`, `senha` (hash, para o app), `aceita_whatsapp` | |
| `agendamentos` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `notas_clinicas` (**cifrado**), `link_teleconsulta`, `convenio`, `lembrete_enviado_em` | índice (`profissional_id`, `inicio`); horários gravados no horário local da clínica |
| `anexos` | `tenant_id`, `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | o arquivo fica no S3 |
| `lista_espera` | `tenant_id`, `paciente_id`, `profissional_id?`, `servico_id?`, `data_desejada`, `observacao`, `avisado_em` | |
| `personal_access_tokens` | `tokenable` (paciente), `name` (dispositivo), `token` (hash), `last_used_at`, `expires_at` | Sanctum |
| `failed_jobs`, `password_resets` | padrão do Laravel | |

Relações: `tenants 1─N` todas as tabelas da clínica; `pacientes 1─N agendamentos N─1 profissionais/servicos`; `agendamentos 1─N anexos`; `profissionais 1─N disponibilidades/bloqueios`.

Fora do banco: o Redis guarda a fila (`notificacoes`, `default`), o cache (incluindo as travas `lembretes:enfileirado:{id}`) e as sessões; o S3 guarda os arquivos dos anexos.

## 6. Interfaces públicas

### 6.1 API REST v1 (app do paciente)

Base `/api/v1`, JSON, `Authorization: Bearer <token>` em todas as rotas, exceto a de token. Limite de 60 req/min por paciente ou IP (`app/Providers/RouteServiceProvider.php`). A versão fica na URL para não quebrar apps antigos ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url-no-monolito.md)).

| Método | Rota | Entrada | Saída |
|---|---|---|---|
| POST | `/api/v1/auth/token` | `email`, `senha`, `clinica` (slug), `dispositivo?` | 201 `{token, tipo: "Bearer", paciente{id,nome}}`; 422 credenciais inválidas |
| GET | `/api/v1/horarios` | `profissional_id`, `servico_id`, `data` (AAAA-MM-DD, não passada) | `{data, profissional_id, servico_id, horarios: ["HH:MM"]}` |
| GET | `/api/v1/agendamentos` | — | paginado (20), `AgendamentoResource` com profissional e serviço |
| POST | `/api/v1/agendamentos` | `profissional_id`, `servico_id`, `inicio` ("AAAA-MM-DD HH:MM"), `convenio?`, `reagendar_de?` | 201; 409 horário ocupado; 422 fora da agenda |
| DELETE | `/api/v1/agendamentos/{id}` | — | 204; 404 se não for do paciente |

### 6.2 Painel web

Rotas em `routes/web.php`, com sessão e CSRF: `/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `/anexos/{id}`, `/pacientes`, `/pacientes/busca` (por CPF), `/pacientes/{id}`, `POST /pacientes`, `/profissionais`, `/lista-espera`. `GET /health` é público.

### 6.3 Interfaces de saída

| Destino | Protocolo | Uso |
|---|---|---|
| WhatsApp Cloud API (endpoint de mensagens do Graph API da Meta, versão em `WHATSAPP_API_VERSION`) | HTTPS/JSON, bearer token | lembrete por template aprovado (`WHATSAPP_TEMPLATE`, padrão `lembrete_consulta`) |
| Twilio (API REST de mensagens, versão 2010-04-01) | HTTPS form, basic auth | lembrete por SMS (fallback) |
| S3 | HTTPS (API S3) | anexos e URLs pré-assinadas |
| Sentry | HTTPS (SDK `sentry-laravel` 4) | exceções |

### 6.4 Comandos Artisan

`lembretes:enfileirar` (agendado), `relatorios:faltas {clinica} --mes=AAAA-MM`, `pacientes:criptografar`.

## 7. Escalabilidade

- **App sem estado local:** sessão no Redis ([ADR-013](adrs/ADR-013-sessoes-no-redis.md)), anexos no S3 ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)) e logs em `stderr`. Isso permite várias instâncias atrás do balanceador ([ADR-011](adrs/ADR-011-migracao-da-infraestrutura-para-aws.md)). `TrustProxies` aceita qualquer proxy.
- **Envio assíncrono:** o envio de lembretes é desacoplado do agendamento. O enfileirar só seleciona IDs, e o worker escala de forma independente ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).
- **Migrations:** com schema único, o custo de uma migration não cresce com o número de clínicas; antes eram 380 schemas e 5h30 ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). Em 2025-02 eram 900 clínicas ativas (#geral, 2025-02-03).
- **Limites conhecidos:** um único Postgres para todas as clínicas; um único Redis para três papéis; `lembretes:enfileirar` percorre as clínicas em sequência, em um processo, a cada 10 minutos; o scheduler precisa rodar em uma instância só, porque o `withoutOverlapping` usa trava no cache; a busca de pacientes por nome é `ilike '%termo%'` sem índice de texto (com 30 mil pacientes na maior clínica, foi considerada suficiente em 2023).

## 8. Segurança

- **Isolamento entre clínicas:** `IdentificarTenant` + `TenantScope` em todos os models da clínica + preenchimento automático de `tenant_id`. A validação `exists` no painel também é restrita ao `tenant_id`. Testes em `tests/Feature/Tenancy/` cobrem paciente, agenda, busca por CPF, anexo e cancelamento pela API ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Dados sensíveis:** `cpf` e `notas_clinicas` são cifrados pela aplicação (cast `encrypted`, com `APP_KEY`). O `cpf_hash` usa HMAC-SHA256 com `CPF_HASH_KEY`, separada do banco. Os dois ficam ocultos na serialização do paciente ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)). Em produção, segundo o e-mail da DPO, o RDS tem criptografia de disco.
- **Autenticação:** a equipe entra por sessão, com regeneração no login e CSRF. Pacientes usam token opaco Sanctum por dispositivo, revogável apagando a linha ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)). A senha do paciente usa o cast `hashed`. A API tem rate limit de 60 req/min.
- **Anexos:** bucket privado. O download é por URL pré-assinada de 10 minutos, gerada só depois da checagem de login e clínica. Upload restrito a PDF, JPG, PNG e TXT, até 10 MB.
- **Consentimento:** WhatsApp só para paciente com `aceita_whatsapp` ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
- **Segredos:** por variável de ambiente (`APP_KEY`, `CPF_HASH_KEY`, `WHATSAPP_TOKEN`, `TWILIO_*`, `AWS_*`, `SENTRY_LARAVEL_DSN`). O `.env.example` traz só valores de desenvolvimento.

## 9. Observabilidade

- **Erros:** Sentry (SDK sentry-laravel ^4.1, `config/sentry.php`), em uso desde 2019 (`2bc64ae`). `send_default_pii` desligado por padrão e traces com amostragem 0 no `.env.example`. No incidente de 2022, foi o Sentry que detectou o problema, em 2 minutos.
- **Logs:** canal `stderr` (`LOG_CHANNEL=stderr`), para coleta pelo ambiente de contêiner. Eventos de negócio registrados: mudança de status do agendamento (id, tenant, de/para, usuário), aviso à lista de espera, falha de canal de lembrete (warning com o canal e o erro) e, no driver `log`, o conteúdo do lembrete.
- **Fila:** jobs que esgotam as tentativas vão para `failed_jobs` (driver `database-uuids`) e podem ser reprocessados com `queue:retry`.
- **Saúde:** `GET /health` para o balanceador; o healthcheck do compose usa o arquivo `/tmp/horalis-pronto`.
- **Lacunas:** não há métricas de fila nem de latência de lembretes no código. Os alertas do postmortem (500 eventos em 5 minutos) e o monitoramento de produção ficam fora do repositório.

## 10. Riscos

Riscos e problemas observados no HEAD. São leituras deste levantamento e não decisões registradas.

| # | Risco | Evidência no código | Impacto |
|---|---|---|---|
| R1 | **Vazamento entre clínicas por consulta fora do escopo global.** `TenantScope` só filtra quando há contexto ativo; em comandos e jobs o contexto não é definido e o filtro depende de `where('tenant_id', …)` explícito. Há uso de `DB::table` em `CriptografarDadosPacientes` e de `DB::raw` em `RelatorioFaltas`. | `app/Tenancy/TenantScope.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Commands/RelatorioFaltas.php` | dado sensível de uma clínica exposto a outra; é o risco que a ata de 2022 aceitou e que depende de revisão e testes |
| R2 | **`TenantContext` é singleton.** Em processo longo (worker), um tenant definido por um job continuaria valendo para o próximo, porque nada chama `limpar()`. Hoje o job não define contexto, mas o desenho contradiz a ata ("jobs carregam o `tenant_id` no payload"). | `app/Providers/AppServiceProvider.php`, `app/Tenancy/TenantContext.php`, `app/Jobs/EnviarLembreteAgendamento.php` | um job futuro que defina o tenant contaminaria os seguintes |
| R3 | **Tokens da API sem expiração.** `expiration` nulo, apesar da coluna `expires_at`. | `config/sanctum.php` | um token vazado vale até ser revogado manualmente |
| R4 | **Papéis sem autorização.** `papel` existe (`admin`, `recepcao`, `profissional`), mas nenhuma rota ou ação confere o papel. Qualquer usuário da clínica faz tudo, inclusive ver notas clínicas. | `app/Models/User.php`, `routes/web.php` | acesso excessivo a dado sensível dentro da clínica |
| R5 | **Corrida na marcação pelo painel.** A API trava o profissional (`lockForUpdate`) antes de conferir conflito; o painel confere e cria sem transação nem trava. | `app/Http/Controllers/AgendamentoController.php` vs `app/Http/Controllers/Api/V1/AgendamentoController.php` | dois agendamentos sobrepostos para o mesmo profissional |
| R6 | **Lista de espera "avisada" sem aviso real.** O listener só marca `avisado_em` e escreve no log; nenhum canal notifica o paciente. | `app/Listeners/AvisarListaEspera.php` | a tela mostra como avisado quem não recebeu nada |
| R7 | **Lembrete duplicado ou perdido em falha parcial.** Se o WhatsApp falhar depois de entregar, ou o SMS sair e o `save` falhar, a nova tentativa reenvia. A trava de enfileiramento dura 1h, e o job verifica `lembrete_enviado_em` só antes de enviar. | `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/CanalComFallback.php` | reincidência do problema de 2020 e 2024 em cenários de instabilidade |
| R8 | **Tempo e fuso.** Os horários são gravados no horário local da clínica, sem fuso no banco, e a comparação depende de calcular o "agora" no fuso de cada clínica. O bug de 2022 (lembretes 3h adiantados) veio daí. | `app/Models/Tenant.php` (`agora()`), migrations de `agendamentos` | regressões quando alguém comparar horários pelo `now()` do banco |
| R9 | **Redis como ponto único para fila, cache e sessão.** | `config/session.php`, `config/cache.php`, `config/queue.php` | uma queda derruba o login do painel e os lembretes ao mesmo tempo |
| R10 | **Gestão de chaves.** Trocar `APP_KEY` torna `cpf` e `notas_clinicas` ilegíveis; trocar `CPF_HASH_KEY` quebra a busca e a unicidade por CPF. Não há rotina de rotação no código. | `config/app.php`, `app/Criptografia/HashCpf.php` | perda de acesso a dados ou rotação inviável |
| R11 | **Infraestrutura de produção fora do repositório.** O retrato de produção vem de rastros de 2021 e 2022; não há IaC nem pipeline versionados aqui. A documentação de 2019 (`docs/ARQUITETURA.md`) está desatualizada: ainda descreve schema por clínica, VPS, e-mail e disco local. | `docker-compose.yml` (só dev), `docs/ARQUITETURA.md` | agentes e pessoas novas tratam como vigente o que mudou; produção não é reproduzível a partir do repositório |
| R12 | **Escopo de LGPD pendente.** Nenhuma fonte confirma a atualização do RIPD nem a restrição e o registro de acesso direto ao banco, pedidos pela DPO em 2022. | `contexto/emails/2022-05-03-dpo-criptografia.md` | não conformidade documental |
| R13 | **Escala do enfileirador.** Um único processo percorre todas as clínicas (900+) a cada 10 minutos; se a execução passar de 10 minutos, o `withoutOverlapping` pula ciclos e os lembretes atrasam. | `app/Console/Kernel.php`, `app/Console/Commands/EnfileirarLembretes.php` | atraso de lembretes, como em 2020 |
| R14 | **Opt-in de WhatsApp só no painel.** O app não consegue registrar o aceite; a API v1 não expõe o campo. | `app/Http/Resources/AgendamentoResource.php`, `routes/api.php` | pacientes do app ficam no SMS, o canal mais caro |
