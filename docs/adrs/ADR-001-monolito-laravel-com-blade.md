# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Fonte da data:** ata do kickoff técnico (`contexto/atas/2019-04-02-kickoff-tecnico.md`), item 2
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO)
- **Relações:**
  - relates to [ADR-009](ADR-009-api-rest-versionada-na-url-no-monolito.md)

## Contexto e problema

Em abril de 2019 a Horalis precisava pôr um MVP no ar em três meses para três clínicas parceiras, com o prazo amarrado à primeira mensalidade, que começava a contar em julho. O escopo era agenda por profissional, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório simples. App do paciente, pagamento e prontuário ficaram de fora. O time tinha duas pessoas: Rafael e Juliana.

A pergunta era como construir o sistema: um monólito com telas no servidor, ou um back-end separado de um front-end SPA.

## Fatores de decisão

- Prazo de três meses, que a ata chama de "inegociável".
- O time domina PHP e Laravel e já entregou projetos assim.
- Não havia espaço para manter dois projetos (API + front).
- As telas do MVP são formulários e listagens, sem interface muito dinâmica.

## Opções consideradas

1. **Monólito PHP/Laravel com views Blade renderizadas no servidor**, sem front-end separado.
2. **Back-end em Node com uma SPA em React.**

## Decisão

Opção escolhida: **1, monólito Laravel com Blade**. A ata registra os motivos: domínio do time, prazo e telas simples. No dia 2019-04-01 o projeto foi criado em Laravel 5.8 (`c5c258b`), e o scaffolding de front-end do skeleton (Vue, Sass, webpack) saiu logo em seguida (`92b00f0`, "vamos de blade puro"). O documento de arquitetura de 2019 confirma: "Não existe front-end separado nem build de JavaScript".

### Prós e contras das opções

**Monólito Laravel + Blade**
- Prós: usa o que o time já sabe; um único projeto para construir, testar e publicar; dá conta de telas de formulário e listagem.
- Contras: interface pouco dinâmica; Rafael registrou que "pode fazer sentido rever no futuro se houver app ou front mais rico".

**Node + SPA React**
- Prós: front mais rico (citado de forma indireta, como motivo para rever no futuro).
- Contras: "ninguém do time tem experiência real com essa combinação" e o prazo do MVP não comportava a curva de aprendizado; seriam dois projetos para manter.

## Consequências

### Positivas
- O MVP foi ao ar para as três parceiras em 2019-07-01 (`contexto/slack/arquitetura.md`).
- Quando o app do paciente chegou em 2021, a API entrou no mesmo monólito, em `routes/api.php` ([ADR-009](ADR-009-api-rest-versionada-na-url-no-monolito.md)). Não foi preciso criar um segundo serviço.
- A decisão continua valendo no HEAD: Laravel 10 e PHP 8.2 (`composer.json`), com upgrades de versão ao longo do caminho (`5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`) sem troca de forma de construir.

### Negativas
- O painel continua sem interatividade no cliente: o visual vem de um CSS simples em `public/css/painel.css`.
- Painel, API, worker e scheduler compartilham o mesmo código e a mesma imagem, então são publicados sempre juntos (ver `docker-compose.yml`).

## Needs Input

- **Needs Input:** a seção "Próximos passos" do `docs/ARQUITETURA.md` (julho de 2019) previa "separar a agenda num microsserviço em 2020, quando o número de clínicas justificar". Nada no histórico mostra essa separação, e nenhum rastro diz se ela foi descartada formalmente, nem por quê. Falta saber se a ideia foi abandonada por decisão ou apenas esquecida.

## Evidências

- **Commits:** `c5c258b` (projeto inicial, Laravel 5.8, 2019-04-01), `92b00f0` (remove o front-end do skeleton, "vamos de blade puro"), `40d1dc9` (upgrade para Laravel 10 e PHP 8.2, que segue monólito).
- **Arquivos:** `composer.json`, `routes/web.php`, `resources/views/agenda/index.blade.php`, `public/css/painel.css`, `docs/ARQUITETURA.md`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2, com decisão, motivos e alternativa descartada); `docs/ARQUITETURA.md` (seção "Visão geral").
