# ADR-007: Abstração de canal de lembrete (interface `CanalLembrete`)

- **Status:** Accepted
- **Data:** 2020-03-10
- **Fonte da data:** discussão do #arquitetura de 2020-03-10 (`contexto/slack/arquitetura.md`) e commit `850b301` do mesmo dia
- **Decisores:** Rafael Lima
- **Relações:**
  - depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

Em março de 2020 ficou decidido acrescentar SMS aos lembretes ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)). A CEO pediu para deixar o sistema "preparado" para o WhatsApp no futuro: "e um dia vai ter WhatsApp, deixa preparado". O job da fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)) chamava o envio de e-mail direto. A questão era como o job ia falar com mais de um meio de envio.

## Fatores de decisão

- Entrada prevista de novos canais (SMS agora, WhatsApp "um dia").
- Não acoplar o job a um provedor específico.
- Manter simples a escolha do canal no começo.

## Opções consideradas

1. **O job chama o provedor (Twilio) diretamente.**
2. **Uma interface de canal** com uma implementação por meio de envio; o job depende só da interface.

## Decisão

Opção escolhida: **2, interface `CanalLembrete`**. Rafael: "o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela. [...] quando vier whatsapp é só mais uma". Quanto a quem escolhe o canal, ficou "por enquanto simples: um canal pra todo mundo, configurado no .env". A interface e o canal de e-mail entraram em `850b301`, e o vínculo da interface com a implementação ficou no container do Laravel (`app/Providers/AppServiceProvider.php`).

### Prós e contras das opções

**Chamada direta ao provedor**
- Prós: menos código no curto prazo.
- Contras: cada canal novo mexeria no job; foi a opção recusada explicitamente ("o job não chama o Twilio direto").

**Interface de canal**
- Prós: canal novo é "só mais uma" implementação; o job não muda.
- Contras: uma camada a mais de indireção; com um canal único no `.env`, não havia escolha por clínica nem por paciente.

## Consequências

### Positivas
- Em 2020 o SMS entrou como implementação (`8aad430`), e um canal `log` passou a ser usado em desenvolvimento (`8e6ba6a`).
- Em 2023 o WhatsApp entrou como mais uma implementação, com uma cadeia de fallback, "quase não mexemos no job" (Marcos); "a interface de 2020 se pagou" (Juliana) (#geral, 2023-09-12, [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
- No HEAD, a interface tem `nome`, `aceita` e `enviar` (`app/Lembretes/CanalLembrete.php`) e é montada por `app/Lembretes/FabricaDeCanais.php`.

### Negativas
- A escolha de canal continua global, por configuração, e não por clínica (`config/lembretes.php`). A pergunta da Juliana em 2020 ("a clínica nas configurações?") não ganhou outra resposta nas fontes.

## Evidências

- **Commits:** `850b301` (interface de canal para os lembretes), `8aad430` (canal de SMS sobre a interface), `16d93d2` (interface ganha `aceita` e a cadeia com fallback).
- **Arquivos:** `app/Lembretes/CanalLembrete.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Providers/AppServiceProvider.php`, `app/Lembretes/FabricaDeCanais.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2020-03-10); `contexto/slack/geral.md` (2023-09-12).
