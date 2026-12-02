# ADR-005: Processamento assíncrono de lembretes com filas no Redis e worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - `supersedes`: [ADR-003: Envio síncrono de lembretes por e-mail via comando agendado no cron](ADR-003-lembretes-sincronos-por-email-via-cron.md)

## Contexto

Em fevereiro de 2020, com o crescimento da base de clínicas além das três parceiras iniciais, a Clínica Movimento reportou repetidamente que pacientes estavam recebendo o mesmo lembrete de consulta duas ou três vezes.

A investigação de Marcos Teixeira e Juliana Prado em 2020-02-11 mostrou que o comando síncrono `lembretes:enviar` levou 14 minutos para rodar no fim da tarde (devido a uma conexão SMTP por e-mail e lentidão do SMTP da VPS). Como o cron disparava o comando a cada 10 minutos, uma nova execução começava antes do término da anterior, e ambas selecionavam e disparavam os mesmos agendamentos.

## Opções consideradas

1. **Apenas adicionar `withoutOverlapping()` no agendamento mantendo envio síncrono**
   - Evitaria a sobreposição e a duplicação imediata, mas pularia execuções seguintes e atrasaria o envio dos lembretes sem resolver o gargalo de tempo. Descartada como solução definitiva (mantida apenas como proteção complementar no enfileiramento).
2. **Fila do Laravel com driver `database` (tabela `jobs` no PostgreSQL)**
   - Não exigiria subir nenhum serviço novo.
   - Descartada porque o polling e os locks constantes do worker sobrecarregariam o PostgreSQL (que já ficava apertado na VPS à tarde) e introduziriam a dúvida sobre em qual schema (`public` vs `clinica_<slug>`) a tabela `jobs` ficaria.
3. **Amazon SQS**
   - Considerada boa opção técnica, mas descartada porque a empresa ainda operava em VPS e não tinha conta na AWS; não fazia sentido abrir conta na nuvem apenas para fila naquele momento.
4. **Fila do Laravel com Redis e worker dedicado**
   - Serviço leve, fácil de subir em contêiner na VPS e compatível nativamente com as filas do Laravel.

## Decisão

Desacoplar o agendamento do envio de lembretes adotando **filas assíncronas no Redis** (`QUEUE_CONNECTION=redis`, via `predis/predis`) consumidas por um **contêiner `worker` dedicado** (inicialmente gerenciado com Supervisor na VPS e posteriormente como serviço separado em contêiner).

Os elementos estruturais adotados foram:
- Substituição do comando `lembretes:enviar` por `lembretes:enfileirar` (`App\Console\Commands\EnfileirarLembretes`), agendado a cada 10 minutos com `withoutOverlapping()`, cuja única responsabilidade é selecionar agendamentos elegíveis e despachar jobs.
- Criação do job `App\Jobs\EnviarLembreteAgendamento` na fila dedicada `notificacoes` (separada da fila `default` para isolar futuras cargas assíncronas).
- Trava idempotente em cache (`Cache::add("lembretes:enfileirado:...", true, now()->addHour())`) para evitar despachos duplicados caso o worker atrase.
- Persistência de falhas na tabela `failed_jobs` no PostgreSQL para reprocessamento posterior (`queue:retry`).

## Consequências

### Positivas

- O tempo do comando agendado caiu de ~14 minutos para cerca de 3 segundos (`contexto/slack/arquitetura.md`, 2020-02-17), eliminando a sobreposição e as reclamações de lembretes duplicados.
- Isolamento de falhas e resiliência: durante o incidente de 2022-04-12, os jobs de lembrete permaneceram na fila/failed jobs e puderam ser reprocessados após a normalização.
- Base de infraestrutura reaproveitada posteriormente para centralização de cache e sessões web no Redis ([ADR-011](ADR-011-sessoes-e-cache-centralizados-no-redis.md)).

### Negativas

- Introdução de mais dois componentes operacionais na arquitetura: instância Redis (em produção posteriormente no AWS ElastiCache) e processo/contêiner de worker que precisa ser monitorado e reiniciado em deploys.
- Exige calibração coerente entre timeout do job, timeout do worker e `retry_after` da conexão Redis — desalinhamento nesses parâmetros causou jobs presos e envios repetidos durante instabilidade do Twilio em 2024-03-12 (corrigido em `83763e2`).

## Evidências

- **Commits:**
  - `e4cf1d5` (2020-02-12) — adição do Redis e do worker no `docker-compose.yml` e configuração do Supervisor.
  - `2fb26b9` (2020-02-13) — criação do job `app/Jobs/EnviarLembreteAgendamento.php` e configuração de `config/queue.php`.
  - `d79772d` (2020-02-17) — substituição de `lembretes:enviar` por `lembretes:enfileirar` em `app/Console/Commands/EnfileirarLembretes.php` e `app/Console/Kernel.php`.
  - `6252025` (2020-02-19) — tabela `failed_jobs` (`database/migrations/2019_08_19_000000_create_failed_jobs_table.php`).
  - `8142e75` (2020-02-27) — trava por agendamento via `Cache::add` em `app/Console/Commands/EnfileirarLembretes.php`.
- **Arquivos no repositório:**
  - `app/Console/Commands/EnfileirarLembretes.php`
  - `app/Jobs/EnviarLembreteAgendamento.php`
  - `app/Console/Kernel.php`
  - `config/queue.php`
  - `docker-compose.yml`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18) — diagnóstico da duplicação, comparação entre `database`, `sqs` e `redis`, decisão final e resultado (3 segundos).
  - `docs/postmortems/2022-04-12-deploy-travado.md` — confirmação do papel do Redis/worker na fila `notificacoes`.
