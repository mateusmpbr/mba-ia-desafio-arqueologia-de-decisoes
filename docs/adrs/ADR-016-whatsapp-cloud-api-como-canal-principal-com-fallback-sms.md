# ADR-016: WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Fonte da data:** anúncio no #geral de 2023-09-12 (`contexto/slack/geral.md`) e commit `16d93d2` do mesmo dia
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira (anúncio do Rafael; a avaliação dos BSPs é relatada pela Juliana)
- **Relações:**
  - amends [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)
  - depends on [ADR-007](ADR-007-abstracao-de-canais-de-lembrete.md)

## Contexto e problema

Desde 2020 os lembretes saíam por SMS ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)). Já em 2020 as clínicas pediam WhatsApp, que na época era "bem burocrático". Em julho e agosto de 2023 houve um piloto com WhatsApp em 40 clínicas, e as faltas caíram de 18% para 11%. A questão era adotar o WhatsApp para todas as clínicas e decidir por qual integração.

## Fatores de decisão

- Reduzir faltas: 18% com SMS contra 11% com WhatsApp no piloto.
- Custo e leitura: o SMS "é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael).
- Não pôr mais um intermediário guardando dado de paciente (Juliana).
- Simplicidade da integração: "template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).
- Consentimento: só envia WhatsApp para paciente com aceite (`aceita_whatsapp`).

## Opções consideradas

1. **Continuar só no SMS.**
2. **WhatsApp por um BSP** (Business Solution Provider), "o caminho mais comum", segundo o Thiago.
3. **WhatsApp direto pela Cloud API da Meta.**

## Decisão

Opção escolhida: **3, Cloud API da Meta, como canal principal, com SMS de fallback**. "o whatsapp só vai pra paciente com `aceita_whatsapp` marcado. sem aceite, ou se a mensagem falhar, sai SMS como antes" (Rafael). O WhatsApp entrou como mais uma implementação de `CanalLembrete` ([ADR-007](ADR-007-abstracao-de-canais-de-lembrete.md)), com "uma cadeia que tenta o whatsapp e cai pro sms" (Marcos). A ordem é definida em `config/lembretes.php` (`canais` = whatsapp, sms).

### Prós e contras das opções

**Só SMS**
- Prós: já funcionava.
- Contras: "o SMS é o 18% do piloto"; caro por mensagem; pouco lido.

**BSP**
- Prós: caminho mais comum de mercado (Thiago).
- Contras: "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana).

**Cloud API direta**
- Prós: sem intermediário; integração simples (template + HTTP).
- Contras: depende de template aprovado pela Meta e do opt-in do paciente; o paciente sem aceite continua no SMS.

**Needs Input:** quais foram os dois BSPs avaliados, e quando e por quem foi decidido rodar o piloto de julho e agosto. As fontes só trazem o resultado.

## Consequências

### Positivas
- Faltas menores nas clínicas do piloto, número que a empresa passou a divulgar como "nas clínicas do piloto".
- A emenda manteve a decisão de 2020: o SMS continua como fallback, e o job quase não mudou.
- Com o e-mail fora da cadeia de canais desde `16d93d2`, o canal de e-mail virou código morto e foi removido em `5b4aca3` (2023-12-05).

### Negativas
- Cada envio pode passar por dois provedores (Meta e Twilio), e a falha dos dois gera `FalhaNoEnvioDoLembrete` e uma nova tentativa do job (`app/Lembretes/CanalComFallback.php`).
- O aceite de WhatsApp só existe no cadastro do painel (`e1dc55f`). A Beatriz disse em 2023-09-12 que no app ele "entra na próxima versão", mas a API v1 no HEAD não expõe esse campo.

## Evidências

- **Commits:** `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in de WhatsApp no cadastro do paciente), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes do fallback), `5b4aca3` (remove o canal de e-mail).
- **Arquivos:** `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- **Rastros:** `contexto/slack/geral.md` (2023-09-12); `contexto/slack/arquitetura.md` (2020-03-10, o pedido original de WhatsApp).
