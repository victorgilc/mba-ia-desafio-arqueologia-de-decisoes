# ADR-011: Centralização de sessões web e cache no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:**
  - `depends on`: [ADR-005: Processamento assíncrono de lembretes com filas no Redis e worker dedicado](ADR-005-fila-assincrona-redis-e-worker-dedicado.md)
  - `depends on`: [ADR-009: Migração de infraestrutura da VPS única para serviços gerenciados na AWS com contêineres](ADR-009-migracao-infraestrutura-vps-para-aws.md)
  - `relates to`: [ADR-010: Armazenamento de anexos no Amazon S3 com URLs pré-assinadas temporárias](ADR-010-armazenamento-anexos-s3-com-url-temporaria.md)

## Contexto

Desde o MVP de 2019 (`docs/ARQUITETURA.md`), o painel web da equipe utilizava o driver padrão de sessões em arquivo do Laravel (`storage/framework/sessions`). Quando a segunda instância da aplicação foi colocada atrás do balanceador de carga na AWS em 2021-08-09, usuários passaram a ser desconectados aleatoriamente ("gente sendo deslogada do nada", `contexto/slack/arquitetura.md`, 2021-08-10) sempre que requisições subsequentes eram roteadas para a instância que não possuía o arquivo de sessão local.

A aplicação já operava com uma instância gerenciada de Redis no AWS ElastiCache para as filas assíncronas ([ADR-005](ADR-005-fila-assincrona-redis-e-worker-dedicado.md) e [ADR-009](ADR-009-migracao-infraestrutura-vps-para-aws.md)).

## Opções consideradas

1. **Centralizar sessões (e cache) no Redis já existente no ElastiCache (`SESSION_DRIVER=redis`, `CACHE_DRIVER=redis`)**
   - Reaproveita infraestrutura já operada em produção sem adicionar novo serviço nem acoplar requisições a uma instância específica.
2. **Outras alternativas (ex.: sticky sessions no balanceador de carga, driver `database` no PostgreSQL ou sessões em cookie)**
   - **Needs Input:** as fontes não registram se sticky sessions, sessões em banco ou cookies criptografados foram avaliados antes da escolha do Redis em 2021-08-10.

## Decisão

Alterar o armazenamento de sessões web e de cache padrão da aplicação para **Redis** (`SESSION_DRIVER=redis` em `config/session.php` e `CACHE_DRIVER=redis` em `config/cache.php`), reutilizando o serviço Redis (ElastiCache em produção, contêiner `redis` no desenvolvimento) já provisionado para as filas.

Com isso, as instâncias web da aplicação tornaram-se efetivamente stateless no que diz respeito a sessões autenticadas do painel e cache compartilhado (incluindo o lock `Cache::add` de enfileiramento de lembretes).

## Consequências

### Positivas

- Eliminou as desconexões aleatórias de usuários do painel ao operar múltiplas instâncias atrás do balanceador de carga.
- Zero custo adicional de provisionamento de novo serviço, por reutilizar o ElastiCache já existente.
- Unifica cache distribuído (usado também para deduplicação de lembretes em `EnfileirarLembretes`) e sessões web em um único armazenamento em memória compartilhado entre todas as instâncias.

### Negativas

- Aumenta a criticidade do Redis como ponto único de impacto: uma indisponibilidade ou reinício sem persistência do Redis afeta simultaneamente sessões ativas do painel (deslogando usuários), cache/locks e filas de lembretes.
- Compartilhamento da mesma instância Redis para três funções distintas (fila na DB `0`, cache na DB `1` e sessões — ver `config/database.php` e `config/cache.php`) exige atenção a políticas de memória e eviction no ElastiCache.

## Evidências

- **Commits:**
  - `4e96d46` (2021-08-17) — mudança de `SESSION_DRIVER` e `CACHE_DRIVER` para `redis` em `.env.example`, `config/session.php` e `config/cache.php`.
- **Arquivos no repositório:**
  - `config/session.php`
  - `config/cache.php`
  - `config/database.php`
  - `.env.example`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18) — diagnóstico das desconexões em 2 instâncias, decisão de mover sessões para o Redis já existente no ElastiCache e retorno das 2 instâncias ao balanceador.
  - `docs/postmortems/2022-04-12-deploy-travado.md` — confirmação de Redis gerenciado (ElastiCache) usado para fila e sessões em produção.
  - `docs/ARQUITETURA.md` (seção "Autenticação") — registro do modelo anterior com sessão em `storage/framework/sessions`.
