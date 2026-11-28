# ADR-005: Envio síncrono de lembretes por um comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **Fonte da data:** mensagem do #arquitetura de 2019-06-03 (`contexto/slack/arquitetura.md`): "por enquanto síncrono mesmo, são 3 clínicas"
- **Decisores:** Juliana Prado, Rafael Lima
- **Relações:**
  - superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O escopo do MVP incluía lembrar o paciente da consulta por e-mail. A ata do kickoff já previa "Lembretes: comando agendado no cron". Faltava definir como o envio aconteceria dentro desse comando.

## Fatores de decisão

- Volume pequeno: três clínicas parceiras.
- Simplicidade: aproveitar o cron da VPS ([ADR-004](ADR-004-hospedagem-em-vps-unica.md)) e o agendador do Laravel.
- **Needs Input:** o "por enquanto" do Rafael sugere que um envio assíncrono passou pela cabeça dele, mas nenhuma fonte registra uma avaliação formal de alternativas em 2019.

## Opções consideradas

1. **Comando agendado que envia na hora (síncrono)**, a opção registrada.
2. **Needs Input:** as fontes não citam outra opção para 2019, como fila. A fila só aparece na discussão de 2020.

## Decisão

Opção escolhida: **comando `lembretes:enviar`** agendado no `app/Console/Kernel.php` para rodar a cada 10 minutos. O cron chama o `schedule:run` a cada minuto. O comando percorre todas as clínicas, busca os agendamentos das próximas 24 horas que ainda não tiveram lembrete, envia o e-mail na hora pelo SMTP e grava `lembrete_enviado_em` (`2187466`, `docs/ARQUITETURA.md`, "Lembretes"). Rafael aprovou o comportamento como provisório: "por enquanto síncrono mesmo, são 3 clínicas".

### Prós e contras das opções

**Envio síncrono no comando**
- Prós: nenhuma infraestrutura nova; "rodava em 20 segundos" com três clínicas (Juliana, 2020-02-11).
- Contras: o tempo de execução cresce com o volume e com a lentidão do SMTP, porque é uma conexão SMTP por e-mail.

## Consequências

### Positivas
- Atendeu o MVP e o primeiro ano de operação.

### Negativas
- Em fevereiro de 2020 uma execução levou 14 minutos. Com o cron a cada 10, a execução seguinte começava antes de a anterior acabar, e pacientes recebiam o lembrete duas ou três vezes (#arquitetura, 2020-02-11).
- O `withoutOverlapping` foi descartado como solução isolada: "resolve a duplicação, não o tempo" (Juliana). Essa limitação levou à substituição desta decisão pela fila com worker dedicado ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)). O comando virou `lembretes:enfileirar` em `d79772d`.

## Evidências

- **Commits:** `2187466` (lembrete de consulta por e-mail, 2019-06-04), `4115d91` (não manda lembrete para agendamento cancelado), `d79772d` (o comando vira `lembretes:enfileirar`, fim desta decisão).
- **Arquivos:** `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php`, `app/Console/Kernel.php`, `docs/ARQUITETURA.md`.
- **Rastros:** `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11); `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2, "Lembretes: comando agendado no cron"); `docs/ARQUITETURA.md` ("Lembretes").
