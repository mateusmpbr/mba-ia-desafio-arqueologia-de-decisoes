# ADR-014: Criptografia em nível de campo para CPF e notas clínicas, com hash do CPF para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Fonte da data:** resposta do Rafael Lima à DPO em 2022-05-04 (`contexto/emails/2022-05-03-dpo-criptografia.md`): "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu"
- **Decisores:** Rafael Lima, por orientação de Paula Mendes (DPO, consultoria externa), com cópia para Helena Duarte
- **Relações:** nenhuma declarada (a [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) depende desta)

## Contexto e problema

Depois do incidente de 2022-04-12, o time começou a avaliar deixar de separar cada clínica em um schema próprio ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)) e guardar todas juntas. A DPO foi consultada e respondeu por escrito em 2022-05-03. Unificar "não é proibido, mas muda o nível de proteção que hoje vem 'de graça' pela separação". Com tudo numa base só, uma consulta mal escrita ou alguém com acesso ao banco veria em texto claro as notas clínicas, que são dado de saúde, e o CPF de pacientes de outras clínicas.

## Fatores de decisão

- Orientação da DPO, em conformidade com a LGPD, para dados sensíveis.
- A criptografia em repouso do RDS "não basta": protege o disco e o backup, mas não o acesso pela aplicação nem por consultas.
- A busca por CPF "precisa continuar funcionando", porque a recepção busca por CPF o tempo todo.
- A chave do hash deve ficar separada do banco, como a de criptografia.

## Opções consideradas

1. **Contar só com a criptografia em repouso do banco gerenciado.**
2. **Criptografia de campo na aplicação para CPF e notas clínicas, com um hash com chave (HMAC) do CPF para a busca**, antes de qualquer unificação.
3. **Unificar primeiro e "criptografar depois"**, ou fazer as duas coisas ao mesmo tempo.

## Decisão

Opção escolhida: **2**. O Rafael aceitou a orientação em 2022-05-04 e a levou para a reunião de 2022-05-20, que a pôs como condição para a unificação ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). O desenho ficou assim:
- `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel (`1be1d22`; `app/Models/Paciente.php`, `app/Models/Agendamento.php`);
- coluna `cpf_hash` com HMAC-SHA256 e chave própria, `CPF_HASH_KEY` (`98ff77d`; `app/Criptografia/HashCpf.php`);
- conversão dos dados existentes em todos os schemas pelo comando `pacientes:criptografar` (`1896d92`).

### Prós e contras das opções

**Só criptografia em repouso**
- Prós: já ativa, sem esforço.
- Contras: "não protege contra acesso pela aplicação nem contra consultas" (DPO).

**Criptografia de campo + HMAC do CPF**
- Prós: quem olha a tabela "vê apenas um texto embaralhado"; a busca exata por CPF continua pelo hash, que "não permite voltar ao número".
- Contras: CPF e notas não podem ser filtrados nem ordenados no banco; a busca por CPF só funciona com o número completo.

**Unificar antes ou junto**
- Prós: entregaria a unificação mais cedo (citado de forma indireta).
- Contras: "Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'" (DPO).

## Consequências

### Positivas
- Os casts e o `cpf_hash` estavam em produção em 2022-05-17 (ata de 2022-05-20). A unificação só começou depois, como recomendou a DPO.
- No HEAD a busca por CPF no painel e a verificação de CPF duplicado no cadastro usam o hash (`app/Http/Controllers/PacienteController.php`). Há testes em `tests/Feature/CriptografiaTest.php` e `tests/Unit/HashCpfTest.php`.

### Negativas
- Os dados passam a depender de duas chaves fora do banco: a da aplicação, para o cast `encrypted`, e a do hash, `cpf_hash_key` em `config/app.php`. O `.env.example` traz uma chave fixa de desenvolvimento para o hash, porque o seed grava o hash com ela.
- **Needs Input:** a DPO pediu para atualizar o RIPD e restringir e registrar o acesso direto ao banco de produção. Nenhuma fonte confirma que isso foi feito.

## Evidências

- **Commits:** `1be1d22` (criptografia de CPF e notas clínicas), `98ff77d` (busca de paciente por CPF com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes de criptografia e busca por CPF).
- **Arquivos:** `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- **Rastros:** `contexto/emails/2022-05-03-dpo-criptografia.md` (orientação da DPO em 2022-05-03 e aceite do Rafael em 2022-05-04); `contexto/atas/2022-05-20-reuniao-tenancy.md` ("Condição para a migração").
