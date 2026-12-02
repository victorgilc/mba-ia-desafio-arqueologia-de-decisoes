# ADR-004: Monitoramento de erros em produção com Sentry

- **Status:** Accepted
- **Data:** 2019-09-10
- **Decisores:** Rafael Lima (CTO) — **Needs Input:** confirmar se outros membros participaram da escolha
- **Relações:** Nenhuma relação formal registrada com outras ADRs.

## Contexto

Em julho de 2019 o MVP entrou em produção para as clínicas parceiras e, em 2019-08-20 (`abd9fdd`), o logging local foi ajustado para rotação diária (`LOG_CHANNEL=daily`). Menos de um mês depois, em 2019-09-10 (`2bc64ae`), o pacote `sentry/sentry-laravel` foi integrado ao manipulador global de exceções da aplicação (`app/Exceptions/Handler.php`).

- **Needs Input:** nenhum rastro em `contexto/` ou `docs/` registra o evento disparador exato nem os critérios técnicos ou financeiros que levaram à adoção do Sentry em setembro de 2019. As fontes apenas comprovam sua presença contínua em produção (atualizado para `sentry/sentry-laravel` v4 em `4e03756`, 2024-09-24) e seu papel operacional na detecção rápida de incidentes, como o de 2022-04-12.

## Opções consideradas

- **Needs Input:** as fontes não registram nenhuma alternativa considerada para rastreamento de erros em produção (como Bugsnag, Rollbar, Flare, Datadog ou centralização apenas em logs/CloudWatch).

## Decisão

Adotar o **Sentry** (via SDK oficial `sentry/sentry-laravel`) como serviço externo de monitoramento e agrupamento de exceções não tratadas da aplicação Laravel, reportando falhas em `App\Exceptions\Handler` (atualizado para `Integration::captureUnhandledException($e)` no Laravel 10 / Sentry SDK 4) e configurável por variáveis de ambiente (`SENTRY_LARAVEL_DSN` e `SENTRY_TRACES_SAMPLE_RATE`).

Na configuração atual (`config/sentry.php`), o envio padrão de PII (`send_default_pii`) e de bindings de consultas SQL (`sql_bindings`) vem desabilitado por padrão (`false`), enquanto breadcrumbs de logs, queries SQL, fila e requisições HTTP permanecem habilitados.

## Consequências

### Positivas

- Detecção e agrupamento rápidos de erros em produção: no incidente de 2022-04-12 (`docs/postmortems/2022-04-12-deploy-travado.md`), o Sentry alertou em dois minutos e agrupou os erros por mensagem, identificando imediatamente a ausência da coluna `convenio`.
- Desacoplamento da observabilidade de exceções em relação aos arquivos locais de log da infraestrutura.
- Capacidade de configurar alertas por volume de ocorrências (ação do postmortem de 2022: alerta ao ultrapassar 500 eventos do mesmo erro em 5 minutos).

### Negativas

- Dependência de serviço SaaS externo para visibilidade de erros em produção (e custo recorrente — **Needs Input:** plano/custo não consta nas fontes).
- Risco de exposição acidental de dados sensíveis de saúde (LGPD) em mensagens de exceção ou breadcrumbs caso configurações de PII/bindings sejam alteradas sem cautela (na configuração inicial de `2bc64ae`, `sql_bindings` chegou a ser habilitado como `true`, tendo sido posteriormente padronizado como `false` na versão atual de `config/sentry.php`).

## Evidências

- **Commits:**
  - `2bc64ae` (2019-09-10) — instalação de `sentry/sentry-laravel`, criação de `config/sentry.php`, adição de `SENTRY_LARAVEL_DSN` em `.env.example` e captura de exceções em `app/Exceptions/Handler.php`.
  - `4e03756` (2024-09-24) — atualização para `sentry/sentry-laravel` 4 e atualização de `config/sentry.php`.
- **Arquivos no repositório:**
  - `composer.json`
  - `app/Exceptions/Handler.php`
  - `config/sentry.php`
  - `.env.example`
- **Rastros:**
  - `docs/postmortems/2022-04-12-deploy-travado.md` — comprovação do uso do Sentry em produção, detecção em 2 minutos e criação de alerta por volume.
  - `contexto/slack/arquitetura.md` (2022-04-12 e 2022-06-27) — referências operacionais ao Sentry durante incidentes e janelas de migração.
