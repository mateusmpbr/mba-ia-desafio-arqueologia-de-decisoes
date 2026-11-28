# ADR-010: Autenticação da API com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Fonte da data:** discussão do #arquitetura de 2021-02-17 (`contexto/slack/arquitetura.md`), "topo Sanctum" e "fechado: REST, /api/v1, Sanctum com um token por dispositivo"
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:**
  - depends on [ADR-009](ADR-009-api-rest-versionada-na-url-no-monolito.md)
  - relates to [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e problema

A nova API do app ([ADR-009](ADR-009-api-rest-versionada-na-url-no-monolito.md)) precisava autenticar pacientes. Até então só a equipe da clínica fazia login, por sessão do painel. Um requisito apareceu na discussão: poder derrubar o acesso quando o paciente perde o celular ou quando a clínica bloqueia o paciente.

## Fatores de decisão

- Revogar o acesso de forma simples e imediata.
- Não "reinventar sessão em cima de jwt" (Rafael).
- Preferir um pacote oficial do Laravel a uma dependência de terceiro.

## Opções consideradas

1. **JWT com o pacote jwt-auth (tymon)**, que a Beatriz usava no emprego anterior, com revogação por blacklist no cache ou por token curto com refresh.
2. **Laravel Sanctum**, com token opaco guardado no banco.

## Decisão

Opção escolhida: **2, Sanctum, com um token por dispositivo**. Rafael: "o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha". Beatriz: "é oficial do laravel, menos uma dependência de terceiro. topo Sanctum". O Sanctum foi instalado em `4381c6b`, e o login do paciente por token entrou em `e75f608`. O nome do dispositivo vira o nome do token (`app/Http/Controllers/Api/V1/AuthController.php`).

### Prós e contras das opções

**JWT (pacote jwt-auth, da tymon)**
- Prós: familiar para a Beatriz; stateless.
- Contras: "jwt stateless é chato de revogar" (Juliana); a revogação exigiria blacklist ou refresh, que é reinventar sessão.

**Sanctum**
- Prós: revogar é apagar a linha; pacote oficial; menos dependência de terceiro.
- Contras: cada requisição consulta o banco para validar o token (consequência do token "guardado no banco", não discutida nas fontes).

## Consequências

### Positivas
- Os tokens ficam na tabela `personal_access_tokens`, ligados ao paciente (`app/Models/Paciente.php` usa `HasApiTokens`).
- Com a unificação de 2022 ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)), a clínica passou a ser identificada pelo dono do token, e o cabeçalho `X-Clinica` deixou de ser necessário (`9356b12`).

### Negativas
- Com o schema por clínica ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)), a tabela de tokens ficou no schema da clínica. O app precisava mandar o slug no login e no cabeçalho `X-Clinica` para o middleware ajustar o `search_path` antes do Sanctum (Rafael, 2021-02-18). Essa complexidade só saiu em 2022.
- **Needs Input:** a migration `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php` criou a coluna de expiração no upgrade para o Laravel 10, mas `config/sanctum.php` segue com `expiration` nulo. Falta saber se os tokens sem expiração foram uma escolha ou um detalhe que ficou para trás. O risco está no HLD.

## Evidências

- **Commits:** `4381c6b` (instala o Sanctum), `e75f608` (login do paciente por token), `7e10085` (senha do app na ficha do paciente), `9356b12` (tenant identificado pelo dono do token).
- **Arquivos:** `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `app/Models/Paciente.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
