# ADR-016: WhatsApp via Meta Cloud API direta como canal principal com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Marcos Teixeira, Beatriz Nogueira
- **Relações:**
  - `amends`: [ADR-006: Abstração de canais de lembrete (`CanalLembrete`) e envio por SMS via Twilio](ADR-006-abstracao-canal-lembrete-e-sms-twilio.md)
  - `depends on`: [ADR-005: Processamento assíncrono de lembretes com filas no Redis e worker dedicado](ADR-005-fila-assincrona-redis-e-worker-dedicado.md)

## Contexto

Apesar de o SMS via Twilio ([ADR-006](ADR-006-abstracao-canal-lembrete-e-sms-twilio.md)) ter superado o e-mail em 2020, o canal continuava apresentando custo elevado por mensagem e menor taxa de leitura em comparação ao WhatsApp — durante um piloto em 40 clínicas realizado em julho e agosto de 2023, o grupo em SMS registrava 18% de faltas, enquanto o envio via WhatsApp reduziu as faltas para **11%**.

Com a disponibilização da **WhatsApp Cloud API oficial da Meta**, tornou-se viável integrar diretamente sem a burocracia existente em 2020, respeitando o consentimento (opt-in) do paciente e mantendo resiliência para pacientes sem aceite ou em caso de falha na entrega.

## Opções consideradas

1. **Manter apenas SMS via Twilio**
   - Descartada pelo custo por mensagem e pela taxa de faltas mais alta (18% no piloto vs 11% com WhatsApp), pois pacientes leem muito menos SMS que WhatsApp.
2. **Integrar WhatsApp por meio de um BSP (Business Solution Provider)**
   - Dois BSPs foram avaliados pelo time.
   - Descartada por dois motivos: (a) cobrança adicional por mensagem em cima da tarifa da Meta e (b) introdução de mais um intermediário externo armazenando dados de pacientes (preocupação de privacidade/LGPD).
3. **Integração direta com a WhatsApp Cloud API da Meta como canal principal (com opt-in) e cadeia de fallback para SMS (Twilio)**
   - Escolhida pela simplicidade (template aprovado no gerenciador da Meta + chamada HTTP direta), menor custo unitário, redução de intermediários com dados de pacientes e preservação da entrega quando não há opt-in ou ocorre erro na API da Meta.

## Decisão

Emendar a arquitetura de canais de lembretes definida na [ADR-006](ADR-006-abstracao-canal-lembrete-e-sms-twilio.md), promovendo o **WhatsApp via Meta Cloud API direta (`App\Lembretes\Canais\WhatsAppCloud`)** a canal principal de lembretes em todas as clínicas, com **fallback automático para SMS (`App\Lembretes\Canais\SmsTwilio`)**:

- **Evolução da abstração:** extensão da interface `CanalLembrete` com os métodos `nome(): string` e `aceita(Paciente $paciente): bool`, introdução do compositor `App\Lembretes\CanalComFallback` e da fábrica `App\Lembretes\FabricaDeCanais` lendo a cadeia ordenada `config('lembretes.canais') = ['whatsapp', 'sms']`.
- **Opt-in do paciente:** adição da coluna booleana `pacientes.aceita_whatsapp` (padrão `false`, preenchida no cadastro pelo painel; com previsão de entrada no app em versão futura). O canal `WhatsAppCloud` só envia se `aceita_whatsapp === true` e houver telefone; caso contrário ou em caso de exceção HTTP, o `CanalComFallback` registra `Log::warning` e tenta o próximo canal (`sms`). Se todos os canais falharem, lança `FalhaNoEnvioDoLembrete` para acionar retentativa do job no worker.
- **Integração direta Meta:** requisição HTTP POST autenticada por Bearer token (`WHATSAPP_TOKEN`) para `https://graph.facebook.com/{versao_api}/{phone_number_id}/messages` usando template aprovado (`lembrete_consulta`, idioma `pt_BR`) com timeout de 10 segundos.
- **Descontinuação do e-mail nos lembretes:** após a consolidação da cadeia WhatsApp -> SMS, o canal residual `app/Lembretes/Canais/EmailCanal.php` foi removido em `5b4aca3` (2023-12-05) e o Mailhog foi removido do `docker-compose.yml` em `9ca4b39` (2024-06-11). **Needs Input:** nenhum rastro em `contexto/` confirma se houve comunicação formal às clínicas ou algum critério específico na data de remoção definitiva de `app/Lembretes/Canais/EmailCanal.php` e do Mailhog.

## Consequências

### Positivas

- Redução comprovada de absenteísmo no piloto (40 clínicas, jul–ago/2023): faltas caíram de **18% para 11%**.
- Menor custo por mensagem em relação a SMS exclusivo ou uso de BSP, sem adicionar um novo intermediário externo manipulando dados de pacientes.
- Continuidade garantida de entrega via fallback transparente para SMS quando o paciente não tem opt-in de WhatsApp ou quando a Cloud API da Meta falha.
- Aproveitamento direto da interface `CanalLembrete` criada em 2020, quase sem alterações em `EnviarLembreteAgendamento`.

### Negativas

- Dependência de aprovação prévia de templates no gerenciador da Meta (`WHATSAPP_TEMPLATE`) e de gestão de token/versão da Graph API (`v18.0` em `config/lembretes.php`).
- Pacientes sem opt-in marcado (incluindo pacientes que só usam o app enquanto a opção de opt-in não existe na API v1) continuam caindo no SMS, mais caro.
- Manutenção simultânea de dois provedores externos de mensageria (Meta Cloud API e Twilio), com credenciais, monitoramento e tratamento de falhas independentes.

## Evidências

- **Commits:**
  - `174d1ba` (2023-09-05) — criação de `app/Lembretes/Canais/WhatsAppCloud.php` e configuração em `config/lembretes.php`.
  - `e1dc55f` (2023-09-06) — adição da coluna `aceita_whatsapp` em `pacientes` e opt-in no cadastro do painel.
  - `16d93d2` (2023-09-12) — criação de `CanalComFallback`, `FabricaDeCanais`, `FalhaNoEnvioDoLembrete` e cadeia `['whatsapp', 'sms']`.
  - `0e38e8f` (2023-09-19) — testes unitários e de integração do fallback (`tests/Unit/CanalComFallbackTest.php`).
  - `5b4aca3` (2023-12-05) — remoção de `app/Lembretes/Canais/EmailCanal.php`.
  - `9ca4b39` (2024-06-11) — remoção do serviço `mailhog` do `docker-compose.yml`.
- **Arquivos no repositório:**
  - `app/Lembretes/CanalLembrete.php`
  - `app/Lembretes/CanalComFallback.php`
  - `app/Lembretes/FabricaDeCanais.php`
  - `app/Lembretes/Canais/WhatsAppCloud.php`
  - `app/Lembretes/Canais/SmsTwilio.php`
  - `config/lembretes.php`
  - `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`
- **Rastros:**
  - `contexto/slack/geral.md` (2023-09-12) — anúncio do rollout global, números do piloto (18% -> 11% em 40 clínicas), regra de opt-in + fallback para SMS, justificativa contra SMS exclusivo e contra BSPs (custo e privacidade de dados).
