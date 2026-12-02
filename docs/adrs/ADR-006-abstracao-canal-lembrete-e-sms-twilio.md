# ADR-006: Abstração de canais de lembrete (`CanalLembrete`) e envio por SMS via Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - `depends on`: [ADR-005: Processamento assíncrono de lembretes com filas no Redis e worker dedicado](ADR-005-fila-assincrona-redis-e-worker-dedicado.md)
  - `relates to`: [ADR-003: Envio síncrono de lembretes por e-mail via comando agendado no cron](ADR-003-lembretes-sincronos-por-email-via-cron.md)
  - `amended by`: [ADR-016: WhatsApp via Meta Cloud API direta como canal principal com fallback para SMS](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)

## Contexto

Em março de 2020, conversas de Helena Duarte com seis clínicas indicaram que os pacientes não liam os e-mails de lembrete; a Odonto Vila Mariana mediu um aumento de faltas para 22% em fevereiro de 2020. As clínicas passaram a demandar lembretes por SMS e, frequentemente, por WhatsApp.

Naquele momento, a integração oficial com WhatsApp era considerada muito burocrática, enquanto o envio de SMS podia ser colocado em produção rapidamente, mas já era esperado que o WhatsApp fosse incorporado no futuro.

## Opções consideradas

1. **Manter apenas e-mail e ajustar texto/horários (ex.: 24h e 2h antes)**
   - Proposta levantada por Marcos Teixeira, mas descartada porque o problema era o paciente não abrir e-mails, não o horário do disparo.
2. **Adotar WhatsApp oficial imediatamente**
   - Descartada em 2020 pelo alto grau de burocracia na aprovação e operação da API oficial naquela época.
3. **Acoplar chamadas do provedor de SMS (Twilio) diretamente no job `EnviarLembreteAgendamento`**
   - Descartada por dificultar a adição futura do WhatsApp e a manutenção do e-mail como canal alternativo.
4. **Criar interface `CanalLembrete` e implementar SMS via provedor externo (Twilio), com seleção global via `.env`**
   - Isola o job da tecnologia de entrega, permitindo plugar novos canais (como WhatsApp no futuro ou canal de log em desenvolvimento) sem reescrever o fluxo de fila.
   - **Needs Input:** as fontes registram que Rafael avaliou o Twilio pela API simples e disponibilidade de número brasileiro, mas não listam se outros gateways de SMS (como Zenvia, TotalVoice, AWS SNS ou Vonage) foram comparados.

## Decisão

Introduzir a abstração **`App\Lembretes\CanalLembrete`** desacoplando o job `EnviarLembreteAgendamento` do meio de envio, transformar o envio por e-mail em uma implementação dessa interface (`EmailCanal`) e adotar **SMS via Twilio (`App\Lembretes\Canais\SmsTwilio`)** como novo canal de entrega de lembretes, inicialmente com configuração global por variável de ambiente (`.env` / `config/lembretes.php`), sem configuração individual por clínica.

Posteriormente, em `8e6ba6a` (2020-07-08), a mesma interface permitiu adicionar `LogCanal` para desenvolvimento local e testes sem disparar mensagens reais. Em setembro de 2023, esta decisão foi emendada pela [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md), que evoluiu a interface `CanalLembrete`, promoveu o WhatsApp Cloud API a canal principal e manteve o `SmsTwilio` como fallback.

## Consequências

### Positivas

- Desacoplamento duradouro que validou seu valor anos depois: em 2023, a entrada do WhatsApp e do encadeamento com fallback ocorreu praticamente sem alterar `EnviarLembreteAgendamento` ("a interface de 2020 se pagou", Juliana Prado em 2023-09-12).
- Rapidez na entrada em produção do SMS (rollout inicial nas 3 parceiras em 2020-03-16, seis dias após a decisão) sem construir infraestrutura de telefonia própria.
- Facilidade de simulação em ambiente de desenvolvimento e testes via driver `log` (`LogCanal`).

### Negativas

- Custo variável por mensagem enviada via Twilio, que passou a pesar financeiramente com o crescimento do volume de clínicas e agendamentos.
- Dependência de API HTTP externa (Twilio): instabilidades do provedor impactam diretamente a fila `notificacoes` (como observado no episódio de timeouts em 2024-03-12).
- Necessidade de normalização de números de telefone para o padrão E.164 (correção para telefones sem DDD em `13eb367`).

## Evidências

- **Commits:**
  - `850b301` (2020-03-10) — criação da interface `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php` e injeção no `EnviarLembreteAgendamento`.
  - `8aad430` (2020-03-12) — implementação de `app/Lembretes/Canais/SmsTwilio.php` e criação de `config/lembretes.php`.
  - `ecca671` (2020-03-16) — configuração das variáveis de ambiente de lembretes/Twilio.
  - `8e6ba6a` (2020-07-08) — implementação de `app/Lembretes/Canais/LogCanal.php`.
  - `13eb367` (2020-09-09) — tratamento de telefone sem DDD no envio de SMS (`app/Lembretes/Telefone.php`).
- **Arquivos no repositório:**
  - `app/Lembretes/CanalLembrete.php`
  - `app/Lembretes/Canais/SmsTwilio.php`
  - `app/Lembretes/Canais/LogCanal.php`
  - `app/Lembretes/Telefone.php`
  - `config/lembretes.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16) — discussão completa sobre faltas (22%), descarte de manter só e-mail, burocracia do WhatsApp em 2020, escolha do Twilio e desenho da interface `CanalLembrete`.
  - `contexto/slack/geral.md` (2023-09-12) — confirmação retrospectiva de que a interface de 2020 viabilizou o WhatsApp sem reescrever o job.
