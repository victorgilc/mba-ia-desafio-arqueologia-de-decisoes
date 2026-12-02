# ADR-009: Migração de infraestrutura da VPS única para serviços gerenciados na AWS com contêineres

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Rafael Lima (CTO) — **Needs Input:** confirmar quem mais participou da decisão e execução antes da entrada de Thiago Fonseca em 2021-06-07
- **Relações:**
  - `relates to`: [ADR-001: Monólito em PHP/Laravel com renderização server-side em Blade](ADR-001-monolito-laravel-com-blade-ssr.md)

## Contexto

Desde o lançamento do MVP em julho de 2019 (`docs/ARQUITETURA.md`), toda a produção da Horalis rodava em uma única VPS (nginx, PHP-FPM, PostgreSQL, Redis/worker adicionados em 2020 e cron no mesmo servidor), com deploy manual via SSH (`scripts/deploy.sh`). Em 2020, sinais isolados já apareciam no Slack, como o PostgreSQL "apertado na VPS de tarde" (`2020-02-12`) e disco da VPS chegando a 85% por dumps antigos (`2020-05-06`).

Em `2021-06-07`, Rafael Lima registrou no `#arquitetura` que a migração da VPS para a AWS havia sido concluída na sexta-feira anterior, passando a operar com RDS (PostgreSQL gerenciado), ElastiCache (Redis gerenciado), aplicação e worker em nuvem, e desligamento da VPS previsto para o dia 30. Os commits de maio e junho de 2021 mostram a preparação da aplicação para rodar atrás de balanceador de carga (`LOG_CHANNEL=stderr`, `TrustProxies`), a remoção dos scripts de VPS (`scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`), o isolamento do `scheduler` em contêiner próprio (`schedule:work`) e a criação da rota `/health`.

- **Needs Input:** conforme alertado em `contexto/LEIA-ME.md`, esta é uma decisão registrada nos rastros **apenas depois de tomada**. As fontes não documentam qual gatilho específico (limites de disponibilidade, SLA comercial, incidentes na VPS ou projeção de escala) determinou o momento da migração, nem a arquitetura exata de computação/orquestração usada na AWS (ex.: ECS, EC2 com Docker, EKS ou Beanstalk) ou os detalhes da pipeline de deploy.

## Opções consideradas

- **Needs Input:** as fontes não registram nenhuma alternativa comparada à migração para a AWS (como upgrade vertical da VPS, múltiplos servidores em provedor de VPS, Google Cloud Platform, Azure ou PaaS como Heroku/Render), nem os critérios de custo ou operacionais que definiram a escolha da AWS.

## Decisão

Migrar a infraestrutura de produção da **VPS única** para a **AWS com serviços gerenciados e execução conteinerizada** atrás de um balanceador de carga:

- **Banco de dados:** PostgreSQL gerenciado no **AWS RDS** (com criptografia em repouso em disco, conforme mencionado no e-mail da DPO de 2022-05-03).
- **Fila e cache/sessões:** Redis gerenciado no **AWS ElastiCache**.
- **Computação e processos separados:** instâncias da aplicação web atrás de balanceador de carga, contêiner dedicado de `worker` para filas e contêiner dedicado de `scheduler` executando `php artisan schedule:work` (substituindo o `crontab` da VPS).
- **Adequação da aplicação para nuvem/contêineres:** logs direcionados para `stderr` (`LOG_CHANNEL=stderr`), criação de endpoint de health check (`GET /health`) e remoção dos scripts legados de deploy via SSH na VPS (`scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`).

## Consequências

### Positivas

- Eliminação da operação manual de servidor único (VPS), backups manuais via dump em disco e deploy via SSH com `php artisan down`.
- Separação clara entre camada web, worker, scheduler, banco gerenciado (RDS) e Redis gerenciado (ElastiCache), viabilizando escalabilidade horizontal da camada web (segunda instância adicionada em agosto de 2021).
- Observabilidade de integridade padronizada via endpoint `/health` e logs em `stderr`.

### Negativas

- Exigiu externalizar rapidamente todo estado local restante da aplicação (anexos em disco local e sessões em arquivo) assim que a segunda instância foi ativada atrás do balanceador em agosto de 2021 ([ADR-010](ADR-010-armazenamento-anexos-s3-com-url-temporaria.md) e [ADR-011](ADR-011-sessoes-e-cache-centralizados-no-redis.md)).
- Aumento de complexidade de infraestrutura e dependência de provedor de nuvem (AWS), levando inclusive à contratação de pessoa dedicada à infraestrutura (Thiago Fonseca, a partir de 2021-06-07).
- Limites de conexões do RDS e custo da instância passaram a ser preocupações operacionais relevantes (registradas na ata de 2022-05-20).

## Evidências

- **Commits:**
  - `69b2887` (2021-05-11) — configuração para rodar atrás de load balancer (`LOG_CHANNEL=stderr` em `.env.example` e `TrustProxies`).
  - `cad4e26` (2021-06-08) — remoção de `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`.
  - `d93c79b` (2021-06-15) — separação do `scheduler` em contêiner próprio (`php artisan schedule:work`) no `docker-compose.yml`.
  - `3f8c39d` (2021-06-22) — criação da rota `GET /health` em `routes/web.php` e `tests/Feature/HealthTest.php`.
- **Arquivos no repositório:**
  - `docker-compose.yml`
  - `routes/web.php`
  - `.env.example`
  - `app/Http/Middleware/TrustProxies.php`
  - `scripts/deploy.sh` (removido em `cad4e26`)
- **Rastros:**
  - `contexto/slack/arquitetura.md` (2021-06-07) — registro da conclusão da migração VPS -> AWS (RDS, ElastiCache, aplicação e worker).
  - `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura") — detalhamento do ambiente em produção na AWS (RDS, 2 instâncias atrás de balanceador, contêiner worker, ElastiCache).
  - `contexto/emails/2022-05-03-dpo-criptografia.md` — confirmação de criptografia de disco ativada no banco gerenciado na AWS.
  - `contexto/LEIA-ME.md` — alerta sobre decisões presentes apenas depois de tomadas.
