# ADR-008: SMS via Twilio como canal dos lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Fonte da data:** discussão do #arquitetura de 2020-03-10 (`contexto/slack/arquitetura.md`), "vamos de SMS"
- **Decisores:** Rafael Lima, Helena Duarte (CEO)
- **Relações:**
  - depends on [ADR-007](ADR-007-abstracao-de-canais-de-lembrete.md)
  - amended by [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)

## Contexto e problema

Em março de 2020 a CEO relatou que seis clínicas diziam a mesma coisa: "paciente não lê e-mail". A Odonto Vila Mariana mediu as faltas, que subiram para 22% em fevereiro. As clínicas pediam SMS, e muitas pediam WhatsApp. O lembrete existia só por e-mail.

## Fatores de decisão

- Reduzir as faltas, que é o objetivo de negócio do lembrete.
- Prazo: "sms dá pra fazer rápido"; "whatsapp oficial hoje é bem burocrático" (Juliana).
- Usar um provedor externo em vez de construir: "provedor externo, não vou inventar nada" (Rafael).
- **Needs Input:** custo por mensagem. Marcos fala em "uns centavos, te mando a planilha", mas a planilha não está entre os rastros.

## Opções consideradas

1. **Continuar só no e-mail**, melhorando o texto ou o horário (por exemplo, 24h antes e de novo 2h antes), proposta do Marcos.
2. **SMS por um provedor externo (Twilio).**
3. **WhatsApp.**

## Decisão

Opção escolhida: **2, SMS pelo Twilio**, "API simples e tem número brasileiro" (Rafael). O SMS entrou como implementação da interface de canal ([ADR-007](ADR-007-abstracao-de-canais-de-lembrete.md)) em `8aad430`. O canal padrão no `config/lembretes.php` passou a ser `sms` (`ecca671`), com um canal para todos, escolhido pelo `.env`. A entrada em produção foi gradual: "nas 3 parceiras primeiro", em 2020-03-16.

**Needs Input:** as fontes não mostram se outros provedores de SMS foram comparados ao Twilio.

### Prós e contras das opções

**Só e-mail, com ajuste de texto e horário**
- Prós: nenhuma integração nova.
- Contras: "o paciente não abre o e-mail, não é questão de horário" (Helena); "ficar só no e-mail não resolve as faltas" (Rafael).

**SMS (Twilio)**
- Prós: rápido de integrar; API simples; número brasileiro.
- Contras: custo por mensagem (valor **Needs Input**); dependência de um provedor externo.

**WhatsApp**
- Prós: pedido por muitas clínicas.
- Contras: "bem burocrático" em 2020; ficou para depois, com a interface preparada.

## Consequências

### Positivas
- O SMS virou o canal padrão dos lembretes de 2020 a 2023.

### Negativas
- Surgiu a preocupação com o formato dos telefones: a correção de números sem DDD levou ao helper `app/Lembretes/Telefone.php` (`13eb367`).
- Instabilidade do provedor afeta a fila. Em 2024-03-11 o Twilio "estourando timeout direto" gerou jobs presos e SMS repetidos, e os timeouts foram ajustados (`83763e2`).
- Em 2023 o SMS mostrou limites de custo e de leitura: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael, #geral 2023-09-12). Por isso esta decisão foi emendada pela [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md): o SMS continua, mas como fallback do WhatsApp.

## Evidências

- **Commits:** `8aad430` (canal de SMS pelo Twilio), `ecca671` (configuração dos lembretes no env, padrão `sms`), `13eb367` (corrige telefone sem DDD no SMS), `4c4d6a8` (testes dos canais de lembrete).
- **Arquivos:** `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `app/Lembretes/Telefone.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16; 2024-03-12); `contexto/slack/geral.md` (2023-09-12).
