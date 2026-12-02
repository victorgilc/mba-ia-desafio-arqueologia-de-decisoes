# ADR-003: Envio síncrono de lembretes por e-mail via comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-04
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora)
- **Relações:**
  - `superseded by`: [ADR-005: Processamento assíncrono de lembretes com filas no Redis e worker dedicado](ADR-005-fila-assincrona-redis-e-worker-dedicado.md)
  - `relates to`: [ADR-006: Abstração de canais de lembrete (`CanalLembrete`) e envio por SMS via Twilio](ADR-006-abstracao-canal-lembrete-e-sms-twilio.md)

## Contexto

Um dos requisitos do MVP combinado com as três clínicas parceiras era o envio de lembrete de consulta para o paciente por e-mail, com até 24 horas de antecedência. Em junho de 2019, a aplicação rodava em uma única VPS com apenas três clínicas parceiras e utilizando o servidor SMTP do próprio provedor da VPS.

Com o volume inicial muito baixo, o comando completo levava cerca de 20 segundos para executar, e o time priorizava simplicidade para cumprir o prazo de lançamento do MVP em julho de 2019.

## Opções consideradas

1. **Comando Artisan síncrono (`lembretes:enviar`) executado pelo cron a cada 10 minutos, enviando e-mails diretamente via SMTP**
   - Não exige infraestrutura adicional de fila nem processos de worker dedicados na VPS.
   - Implementação direta dentro do agendador padrão do Laravel (`app/Console/Kernel.php`).
2. **Processamento assíncrono em fila dedicada**
   - **Needs Input:** as fontes registram que o modo síncrono foi escolhido "por enquanto" devido ao baixo volume de 3 clínicas (`contexto/slack/arquitetura.md`, 2019-06-03), mas não detalham se alguma tecnologia específica de fila ou provedor de e-mail transacional foi avaliado formalmente em 2019.

## Decisão

Implementar o envio de lembretes de forma **síncrona por e-mail (SMTP)** por meio do comando `php artisan lembretes:enviar` (`App\Console\Commands\EnviarLembretes`), agendado no `app/Console/Kernel.php` para rodar a cada 10 minutos via `cron` do servidor (`php artisan schedule:run`).

A cada execução, o comando percorria todos os schemas de clínicas, buscava agendamentos nas próximas 24 horas com `lembrete_enviado_em` nulo, disparava o e-mail (`App\Mail\LembreteConsulta`) de forma síncrona abrindo uma conexão SMTP por mensagem e gravava o timestamp `lembrete_enviado_em`.

Esta decisão foi substituída no aspecto de execução assíncrona em fevereiro de 2020 pela [ADR-005](ADR-005-fila-assincrona-redis-e-worker-dedicado.md), e o canal de e-mail deixou de ser o meio principal em março de 2020 ([ADR-006](ADR-006-abstracao-canal-lembrete-e-sms-twilio.md)), sendo removido definitivamente do código em `5b4aca3` (2023-12-05).

## Consequências

### Positivas

- Entrega rápida do requisito de lembretes no MVP sem adicionar novos serviços (Redis, broker ou worker) na VPS inicial.
- Operação trivial enquanto o volume era pequeno (~20 segundos por execução para 3 clínicas).

### Negativas

- Não escalou com o aumento do número de clínicas e a lentidão do SMTP da VPS no período da tarde: em fevereiro de 2020, o comando passou a levar 14 minutos para rodar, excedendo o intervalo de 10 minutos do cron.
- Como não havia `withoutOverlapping` nem trava por agendamento, execuções concorrentes selecionavam os mesmos agendamentos e enviavam lembretes duplicados (2 a 3 vezes) ao mesmo paciente.
- Baixa taxa de leitura pelos pacientes: o e-mail mostrou-se ineficaz para reduzir faltas (posteriormente medidas em 22% na Odonto Vila Mariana em fevereiro de 2020).

## Evidências

- **Commits:**
  - `2187466` (2019-06-04) — implementação de `EnviarLembretes`, `LembreteConsulta`, view `resources/views/emails/lembrete.blade.php` e coluna `lembrete_enviado_em`.
  - `4115d91` (2019-07-05) — filtro para não enviar lembrete a agendamentos cancelados.
  - `d79772d` (2020-02-17) — substituição de `EnviarLembretes` por `EnfileirarLembretes`.
  - `5b4aca3` (2023-12-05) — remoção definitiva de `app/Lembretes/Canais/EmailCanal.php`.
- **Arquivos no repositório:**
  - `app/Console/Commands/EnviarLembretes.php` (removido em `d79772d`)
  - `app/Mail/LembreteConsulta.php` (removido em `850b301`)
  - `app/Console/Kernel.php`
  - `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2) — definição de SMTP do provedor da VPS e comando agendado no cron.
  - `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11) — decisão pelo envio síncrono "por enquanto" (3 clínicas) e posterior relato da sobreposição de 14 minutos e duplicação de e-mails.
  - `docs/ARQUITETURA.md` (seção "Lembretes") — descrição do fluxo síncrono via cron e SMTP.
