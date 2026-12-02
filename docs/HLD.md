# High Level Design (HLD) — Horalis (Estado Atual)

Este documento descreve a arquitetura vigente da **Horalis** conforme conferida diretamente no `HEAD` do repositório. Ele substitui como referência atual o documento histórico `docs/ARQUITETURA.md` (de julho de 2019, preservado no repositório apenas como registro histórico) e referencia as ADRs vigentes em [`docs/adrs/`](adrs/README.md).

---

## 1. Objetivo técnico

A Horalis é um SaaS multi-tenant de agendamento para clínicas médicas e odontológicas, operando com:

- **Painel Web (SSR em Blade)** para equipes das clínicas (administradores, recepção e profissionais) gerenciarem agenda diária, profissionais, disponibilidade, bloqueios, cadastro/busca de pacientes, agendamentos, lista de espera e anexos clínicos ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade-ssr.md));
- **API HTTP REST versionada (`/api/v1`)** para o aplicativo mobile do paciente consultar horários livres, visualizar agendamentos, marcar, reagendar e cancelar consultas ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url-no-monolito.md), [ADR-008](adrs/ADR-008-autenticacao-api-pacientes-laravel-sanctum.md));
- **Pipeline assíncrono de lembretes automáticos** disparado a cada 10 minutos para consultas nas próximas 24 horas, com entrega prioritária via WhatsApp (Meta Cloud API) mediante opt-in e fallback automático para SMS via Twilio ([ADR-005](adrs/ADR-005-fila-assincrona-redis-e-worker-dedicado.md), [ADR-006](adrs/ADR-006-abstracao-canal-lembrete-e-sms-twilio.md), [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).

O sistema opera sobre **uma única base de código monolítica em PHP 8.2 / Laravel 10**, multi-tenant em **schema único PostgreSQL** com isolamento lógico na aplicação e criptografia em nível de campo para dados sensíveis ([ADR-012](adrs/ADR-012-criptografia-em-nivel-de-campo-cpf-e-notas-clinicas.md), [ADR-013](adrs/ADR-013-multi-tenancy-schema-unico-com-tenant-id.md)).

---

## 2. Arquitetura geral

A arquitetura vigente segue um modelo de **monólito modularizado em contêineres com estado externalizado**, rodando em infraestrutura gerenciada na AWS em produção ([ADR-009](adrs/ADR-009-migracao-infraestrutura-vps-para-aws.md)) e espelhada no `docker-compose.yml` de desenvolvimento.

### Contêineres / serviços vigentes

| Contêiner / Serviço | Tecnologia (`HEAD`) | Responsabilidade | ADRs vigentes |
|---|---|---|---|
| **Nginx** (`nginx`) | Nginx 1.27.5 (`docker/nginx/default.conf`) | Proxy reverso HTTP, compressão gzip, entrega de estáticos (`public/`) e encaminhamento FastCGI (`app:9000`) com limite de upload de 20 MB. | [ADR-001](adrs/ADR-001-monolito-laravel-com-blade-ssr.md), [ADR-009](adrs/ADR-009-migracao-infraestrutura-vps-para-aws.md) |
| **Aplicação Web** (`app`) | PHP 8.2.34-FPM + Laravel 10 (`composer.json`, `docker/Dockerfile`) | Serve o painel Blade (`routes/web.php`), a API REST (`/api/v1` em `routes/api.php`) e o health check (`GET /health`). Opera de forma stateless com múltiplas instâncias atrás de balanceador em produção. | [ADR-001](adrs/ADR-001-monolito-laravel-com-blade-ssr.md), [ADR-007](adrs/ADR-007-api-rest-versionada-na-url-no-monolito.md), [ADR-008](adrs/ADR-008-autenticacao-api-pacientes-laravel-sanctum.md), [ADR-009](adrs/ADR-009-migracao-infraestrutura-vps-para-aws.md) |
| **Worker de Filas** (`worker`) | Mesma imagem `app` executando `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Consome jobs assíncronos do Redis, em especial `EnviarLembreteAgendamento` na fila `notificacoes`, disparando requisições HTTPS para Meta WhatsApp Cloud API e Twilio. | [ADR-005](adrs/ADR-005-fila-assincrona-redis-e-worker-dedicado.md), [ADR-006](adrs/ADR-006-abstracao-canal-lembrete-e-sms-twilio.md), [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) |
| **Scheduler** (`scheduler`) | Mesma imagem `app` executando `php artisan schedule:work` | Executa o agendador do Laravel (`App\Console\Kernel`), rodando `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping()`. | [ADR-005](adrs/ADR-005-fila-assincrona-redis-e-worker-dedicado.md), [ADR-009](adrs/ADR-009-migracao-infraestrutura-vps-para-aws.md) |
| **PostgreSQL** (`postgres`) | PostgreSQL 16 (AWS RDS em produção; `postgres:16.15-alpine` em dev) | Banco relacional único (`public`) contendo todas as tabelas da aplicação com coluna `tenant_id`, tokens Sanctum (`personal_access_tokens`) e `failed_jobs`. | [ADR-009](adrs/ADR-009-migracao-infraestrutura-vps-para-aws.md), [ADR-012](adrs/ADR-012-criptografia-em-nivel-de-campo-cpf-e-notas-clinicas.md), [ADR-013](adrs/ADR-013-multi-tenancy-schema-unico-com-tenant-id.md) |
| **Redis** (`redis`) | Redis 7 (AWS ElastiCache em produção; `redis:7.2.16-alpine` em dev, cliente `predis/predis`) | Armazenamento em memória compartilhado para: filas (`QUEUE_CONNECTION=redis`, DB `0`), cache/locks (`CACHE_DRIVER=redis`, DB `1`) e sessões web (`SESSION_DRIVER=redis`). | [ADR-005](adrs/ADR-005-fila-assincrona-redis-e-worker-dedicado.md), [ADR-009](adrs/ADR-009-migracao-infraestrutura-vps-para-aws.md), [ADR-011](adrs/ADR-011-sessoes-e-cache-centralizados-no-redis.md) |
| **Armazenamento de Objetos S3** (`s3`) | Amazon S3 privado em produção (`adobe/s3mock:4.7.0` em dev, bucket `horalis-anexos`) | Guarda exames e documentos anexados a agendamentos, entregues ao navegador via URLs pré-assinadas com validade de 10 minutos. | [ADR-010](adrs/ADR-010-armazenamento-anexos-s3-com-url-temporaria.md) |

### Sistemas externos integrados hoje

- **App do Paciente (Mobile):** cliente externo consumidor da API `/api/v1` (fora deste repositório).
- **Meta WhatsApp Cloud API (`graph.facebook.com`):** canal primário de envio de lembretes via template aprovado (`lembrete_consulta`).
- **Twilio SMS API (`api.twilio.com`):** canal de fallback de envio de lembretes por SMS.
- **Sentry:** plataforma SaaS externa para coleta e agrupamento de exceções não tratadas (`sentry/sentry-laravel` v4, [ADR-004](adrs/ADR-004-monitoramento-de-erros-com-sentry.md)).

> **Nota sobre legado removido:** não existem mais no sistema vigente o envio de lembretes por e-mail/SMTP (`EmailCanal` e `mailhog` removidos), o isolamento por schema PostgreSQL por clínica (`GerenciadorSchemas`, `DefinirSchemaTenant`, `tenants:migrate` removidos), o armazenamento de anexos em disco local (`storage/app/anexos`), sessões em arquivo, VPS única nem a PoC de busca com Laravel Scout / Meilisearch.

---

## 3. Componentes internos da aplicação

Os diagramas C4 em [`docs/c4/`](c4/) detalham a visão de contexto ([`horalis-c1.puml`](c4/horalis-c1.puml)), contêineres ([`horalis-c2.puml`](c4/horalis-c2.puml)) e componentes ([`horalis-c3.puml`](c4/horalis-c3.puml)). Internamente, o contêiner da aplicação (`app` / `worker` / `scheduler`) é organizado nos seguintes componentes:

1. **Painel Web (Controllers Blade + Views)**
   - `Auth\LoginController`, `AgendaController`, `AgendamentoController`, `AnexoController`, `PacienteController`, `ProfissionalController`, `ListaEsperaController` e views em `resources/views/`.
   - Renderização server-side com CSS estático (`public/css/painel.css`) e autenticação por sessão no Redis ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade-ssr.md), [ADR-011](adrs/ADR-011-sessoes-e-cache-centralizados-no-redis.md)).
2. **API REST v1 (Controllers API + Resource)**
   - `Api\V1\AuthController`, `Api\V1\HorarioController`, `Api\V1\AgendamentoController` e `AgendamentoResource`.
   - Expõe endpoints JSON sob `/api/v1` com rate limit de 60 req/min (`RouteServiceProvider`) e autenticação Bearer via Sanctum ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url-no-monolito.md), [ADR-008](adrs/ADR-008-autenticacao-api-pacientes-laravel-sanctum.md)).
3. **Núcleo de Multi-Tenancy (`App\Tenancy\*` + Middleware `IdentificarTenant`)**
   - `IdentificarTenant` (alias `tenant`) lê `$request->user()->tenant_id`, carrega `Tenant` e popula o singleton `TenantContext`.
   - `BelongsToTenant` registra `TenantScope` (global scope filtrando `tenant_id` quando `TenantContext::ativo()` é verdadeiro) e preenche `tenant_id` automaticamente na criação de registros ([ADR-013](adrs/ADR-013-multi-tenancy-schema-unico-com-tenant-id.md)).
4. **Serviço de Disponibilidade (`App\Agenda\Disponibilidade`)**
   - Centraliza o cálculo de horários livres (`horariosLivres`), detecção de sobreposição (`conflita`) e verificação de dias bloqueados (`diaBloqueado`, combinando `config/feriados.php` e tabela `bloqueios`), compartilhado entre o Painel Web e a API v1.
5. **Gestão de Anexos (`App\Anexos\ArmazenamentoAnexos`)**
   - Faz upload de arquivos validados (máx. 10 MB; `pdf,jpg,jpeg,png,txt`) para o disco `s3` com chave `tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}`, grava metadados em `anexos` e gera URLs pré-assinadas com validade de 10 minutos ([ADR-010](adrs/ADR-010-armazenamento-anexos-s3-com-url-temporaria.md)).
6. **Criptografia e Validação de Dados Sensíveis (`App\Criptografia\HashCpf`, `App\Rules\Cpf`)**
   - Valida dígitos verificadores de CPF (`Rules\Cpf`), calcula blind index HMAC-SHA256 com `CPF_HASH_KEY` (`HashCpf::gerar`) no hook `Paciente::saving` e utiliza casts `encrypted` (`AES-256-CBC` com `APP_KEY`) em `Paciente.cpf` e `Agendamento.notas_clinicas` ([ADR-012](adrs/ADR-012-criptografia-em-nivel-de-campo-cpf-e-notas-clinicas.md)).
7. **Eventos de Domínio e Listeners (`App\Events\*`, `App\Listeners\*`, `EventServiceProvider`)**
   - `Agendamento::alterarStatus()` dispara `AgendamentoStatusAlterado`, consumido sincronamente por `RegistrarMudancaDeStatus` (log estruturado) e `AvisarListaEspera` (marcação de `avisado_em` e log quando há cancelamento) ([ADR-014](adrs/ADR-014-eventos-de-dominio-mudanca-status-agendamento.md)).
8. **Motor de Lembretes e Canais (`App\Console\Commands\EnfileirarLembretes`, `App\Jobs\EnviarLembreteAgendamento`, `App\Lembretes\*`)**
   - `EnfileirarLembretes` consulta agendamentos ativos nas próximas 24h (no fuso de cada `Tenant`) e despacha `EnviarLembreteAgendamento` na fila `notificacoes` com trava de deduplicação em Redis (`Cache::add`, TTL 1h).
   - `AppServiceProvider` vincula `CanalLembrete` à `FabricaDeCanais::criar()`, que compõe `CanalComFallback` na ordem `['whatsapp', 'sms']` (`WhatsAppCloud` -> `SmsTwilio`, encapsulados por `LogCanal` quando o driver configurado é `log`), utilizando `Telefone::e164()` ([ADR-005](adrs/ADR-005-fila-assincrona-redis-e-worker-dedicado.md), [ADR-006](adrs/ADR-006-abstracao-canal-lembrete-e-sms-twilio.md), [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
9. **Comandos Operacionais CLI (`App\Console\Commands\*`)**
   - `RelatorioFaltas` (`relatorios:faltas {clinica} {--mes=}`) calcula taxa de faltas por profissional considerando apenas status `realizado` e `faltou`.
   - `CriptografarDadosPacientes` (`pacientes:criptografar`) realiza conversão idempotente de registros em texto claro.
10. **Camada de Persistência (Models Eloquent)**
    - `Tenant`, `User`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio`, `Paciente`, `Agendamento`, `Anexo` e `ListaEspera`.

---

## 4. Fluxos de requisição

### 4.1 Requisição autenticada no Painel Web (e download de anexos)

1. O navegador envia requisição HTTP ao **Nginx** (`:8080` em dev / atrás de Load Balancer em produção).
2. O Nginx encaminha via FastCGI (`app:9000`) ao **PHP-FPM / Laravel**.
3. A pilha `web` descriptografa cookies, carrega a sessão do **Redis** (`SESSION_DRIVER=redis`) e valida token CSRF (`VerifyCsrfToken`).
4. O middleware `auth` resolve `User`; em seguida, `tenant` (`IdentificarTenant`) carrega `Tenant` via `$user->tenant_id` e define `TenantContext`.
5. O controller consulta/grava no **PostgreSQL** com filtro automático `WHERE tenant_id = ?` aplicado por `TenantScope`.
   - Em `GET /pacientes/busca`, o CPF digitado passa por `HashCpf::gerar()` e consulta `pacientes.cpf_hash`.
   - Em `POST /agendamentos/{id}/anexos`, `ArmazenamentoAnexos::guardar()` envia o arquivo ao **S3** e persiste metadados no **PostgreSQL**.
   - Em `GET /anexos/{id}`, `AnexoController::show()` gera URL pré-assinada de 10 minutos e retorna HTTP `302` redirecionando o navegador diretamente ao **S3**.
6. A resposta HTML renderizada em Blade (ou redirect) retorna pelo Nginx ao navegador.

### 4.2 Marcação / reagendamento pela API REST v1 (App do Paciente)

1. **Login (`POST /api/v1/auth/token`):** o app envia `{email, senha, clinica, dispositivo?}`. `AuthController` localiza `Tenant` pelo `slug`, ativa `TenantContext`, valida a senha de `Paciente` (`Hash::check`) e emite token opaco Sanctum gravado em `personal_access_tokens` (HTTP `201`).
2. **Requisições autenticadas (`GET /api/v1/horarios`, `GET/POST /api/v1/agendamentos`, `DELETE /api/v1/agendamentos/{id}`):**
   - Passam por `throttle:api` (60 req/min), `auth:sanctum` (valida token Bearer no PostgreSQL e resolve `Paciente`) e `tenant` (`IdentificarTenant` define `TenantContext` a partir de `$paciente->tenant_id`).
   - No `POST /api/v1/agendamentos`, abre-se `DB::transaction`, aplica-se `lockForUpdate()` no registro do `Profissional`, valida-se conflito e grade via `App\Agenda\Disponibilidade`, cria-se o novo agendamento (retornando `409` em caso de conflito ou `422` se fora da grade) e, quando `reagendar_de` é informado, cancela-se o agendamento anterior via `alterarStatus(CANCELADO)`.

### 4.3 Fluxo assíncrono de lembretes

```mermaid
sequenceDiagram
    participant S as Scheduler (schedule:work)
    participant PG as PostgreSQL
    participant R as Redis (Cache + Fila)
    participant W as Worker (queue:work)
    participant WA as Meta WhatsApp Cloud API
    participant TW as Twilio SMS API

    loop A cada 10 minutos (withoutOverlapping)
        S->>PG: Busca tenants e agendamentos ativos (próximas 24h no fuso do tenant, lembrete_enviado_em IS NULL)
        loop Para cada agendamento
            S->>R: Cache::add("lembretes:enfileirado:{id}", 1h)
            opt Chave inédita
                S->>R: Enfileira EnviarLembreteAgendamento (fila notificacoes)
            end
        end
    end

    W->>R: Consome job da fila notificacoes (tries=3, timeout=30s/60s, backoff 30/120/300s)
    W->>PG: Carrega agendamento, paciente, profissional, servico, tenant
    alt Paciente tem aceita_whatsapp=true e telefone
        W->>WA: POST /{versao}/{phone_number_id}/messages (timeout 10s)
        alt Falha HTTP ou timeout na Meta
            W->>TW: Fallback POST /Messages.json (timeout 10s)
        end
    else Sem opt-in WhatsApp
        W->>TW: POST /Messages.json (timeout 10s)
    end
    W->>PG: Atualiza agendamentos.lembrete_enviado_em = now()
```

### 4.4 Fluxo de mudança de status de agendamento

1. Painel (`PATCH /agendamentos/{id}/status`) ou API (`DELETE /api/v1/agendamentos/{id}` ou `POST /api/v1/agendamentos` com `reagendar_de`) chamam `Agendamento::alterarStatus($novoStatus)`.
2. O status é salvo no PostgreSQL e `AgendamentoStatusAlterado` é despachado sincronamente.
3. `RegistrarMudancaDeStatus` grava entrada estruturada em `Log::info`.
4. `AvisarListaEspera` verifica se o novo status é `cancelado`; em caso afirmativo, busca entradas pendentes (`avisado_em IS NULL`) em `lista_espera` para a mesma clínica, data e profissional (ou sem preferência de profissional), ordenadas por `created_at`, marca `avisado_em = now()` e registra `Log::info`.

---

## 5. Modelo de dados

Todas as tabelas residem no schema `public` do PostgreSQL 16 ([ADR-013](adrs/ADR-013-multi-tenancy-schema-unico-com-tenant-id.md)).

```mermaid
erDiagram
    tenants ||--o{ users : possui
    tenants ||--o{ profissionais : possui
    tenants ||--o{ servicos : possui
    tenants ||--o{ disponibilidades : possui
    tenants ||--o{ bloqueios : possui
    tenants ||--o{ pacientes : possui
    tenants ||--o{ agendamentos : possui
    tenants ||--o{ anexos : possui
    tenants ||--o{ lista_espera : possui

    profissionais ||--o{ disponibilidades : "define grade"
    profissionais ||--o{ bloqueios : "pode ter"
    profissionais ||--o{ agendamentos : atende
    profissionais ||--o{ lista_espera : "preferido em"

    servicos ||--o{ agendamentos : "define duracao"
    servicos ||--o{ lista_espera : "desejado em"

    pacientes ||--o{ agendamentos : realiza
    pacientes ||--o{ lista_espera : aguarda
    pacientes ||--o{ personal_access_tokens : "autentica via"

    agendamentos ||--o{ anexos : contem

    tenants {
        bigint id PK
        string nome
        string slug UK
        string timezone
    }
    users {
        bigint id PK
        bigint tenant_id
        string name
        string email UK
        string password
        string papel
    }
    profissionais {
        bigint id PK
        bigint tenant_id FK
        string nome
        string especialidade
        string registro
        string email
        boolean ativo
    }
    servicos {
        bigint id PK
        bigint tenant_id FK
        string nome
        smallint duracao_minutos
    }
    disponibilidades {
        bigint id PK
        bigint tenant_id FK
        bigint profissional_id FK
        tinyint dia_semana
        time hora_inicio
        time hora_fim
    }
    bloqueios {
        bigint id PK
        bigint tenant_id FK
        bigint profissional_id FK "nullable (clinica toda)"
        date data
        date data_fim "nullable"
        string motivo
    }
    pacientes {
        bigint id PK
        bigint tenant_id FK
        string nome
        text cpf "encrypted (AES-256-CBC)"
        string cpf_hash "HMAC-SHA256 indexado"
        string telefone
        string email "unique(tenant_id, email)"
        date data_nascimento
        string senha "hashed (app)"
        boolean aceita_whatsapp
    }
    agendamentos {
        bigint id PK
        bigint tenant_id FK
        bigint paciente_id FK
        bigint profissional_id FK
        bigint servico_id FK
        datetime inicio
        datetime fim
        string status
        string link_teleconsulta
        string convenio
        text notas_clinicas "encrypted (AES-256-CBC)"
        timestamp lembrete_enviado_em
    }
    anexos {
        bigint id PK
        bigint tenant_id FK
        bigint agendamento_id FK
        string caminho "chave no S3"
        string nome_original
        string tipo
        int tamanho
    }
    lista_espera {
        bigint id PK
        bigint tenant_id FK
        bigint paciente_id FK
        bigint profissional_id FK "nullable"
        bigint servico_id FK "nullable"
        date data_desejada
        string observacao
        timestamp avisado_em
    }
    personal_access_tokens {
        bigint id PK
        string tokenable_type
        bigint tokenable_id
        string name
        string token UK
        text abilities
        timestamp last_used_at
        timestamp expires_at
    }
```

Tabelas técnicas adicionais no schema `public`:
- `failed_jobs` (`id`, `uuid` único, `connection`, `queue`, `payload`, `exception`, `failed_at`) — registro de falhas definitivas de jobs da fila Redis ([ADR-005](adrs/ADR-005-fila-assincrona-redis-e-worker-dedicado.md)).
- `password_resets` (`email`, `token`, `created_at`) — tabela padrão do skeleton inicial do Laravel (nota: `config/auth.php` referencia `password_reset_tokens`, e não há rotas de recuperação de senha ativas em `routes/web.php`).

---

## 6. Interfaces públicas

### 6.1 API REST do App do Paciente (`/api/v1`, `routes/api.php`)

Todas as rotas sob `/api` passam pelo rate limiter `api` (60 requisições/minuto por usuário autenticado ou IP). Exceto `/auth/token`, exigem `Authorization: Bearer <token>` ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url-no-monolito.md), [ADR-008](adrs/ADR-008-autenticacao-api-pacientes-laravel-sanctum.md)).

| Método e Rota | Autenticação | Entrada | Retorno principal |
|---|---|---|---|
| `POST /api/v1/auth/token` | Pública | JSON `{email, senha, clinica, dispositivo?}` | `201` `{token, tipo: "Bearer", paciente: {id, nome}}` ou `422` |
| `GET /api/v1/horarios` | `auth:sanctum`, `tenant` | Query `profissional_id`, `servico_id`, `data` (`AAAA-MM-DD`, `>= hoje` no fuso da clínica) | `200` `{data, profissional_id, servico_id, horarios: ["HH:MM", ...]}` |
| `GET /api/v1/agendamentos` | `auth:sanctum`, `tenant` | Paginação padrão Laravel (20 itens/página) | `200` coleção paginada `AgendamentoResource` (inclui `profissional` e `servico`) |
| `POST /api/v1/agendamentos` | `auth:sanctum`, `tenant` | JSON `{profissional_id, servico_id, inicio: "AAAA-MM-DD HH:MM", convenio?, reagendar_de?}` | `201` `AgendamentoResource`, `409` (horário ocupado) ou `422` (fora da agenda) |
| `DELETE /api/v1/agendamentos/{id}` | `auth:sanctum`, `tenant` | Path `id` numérico (escopo do paciente autenticado) | `204 No Content` ou `404` |

### 6.2 Rotas Web e Health Check (`routes/web.php`)

- **Pública:** `GET /health` -> `200 {"status": "ok"}`.
- **Visitante (`guest`):** `GET /login`, `POST /login`.
- **Autenticada (`auth`):** `POST /logout`.
- **Autenticada + Tenant (`auth`, `tenant`):**
  - `GET /` (redireciona para `/agenda`), `GET /agenda` (filtros `data`, `profissional_id`)
  - `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`
  - `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}` (redireciona para URL temporária S3)
  - `GET /pacientes` (filtro `q` por nome com `ilike`), `GET /pacientes/busca` (busca por `cpf` via `cpf_hash`), `GET /pacientes/{id}`, `POST /pacientes`
  - `GET /profissionais`, `GET /lista-espera`

### 6.3 Comandos CLI (Artisan)

- `php artisan lembretes:enfileirar` — agendado no `scheduler` a cada 10 minutos (`withoutOverlapping()`).
- `php artisan relatorios:faltas {clinica} {--mes=AAAA-MM}` — relatório tabular de taxa de faltas por profissional.
- `php artisan pacientes:criptografar` — utilitário idempotente para cifrar CPFs e notas clínicas em texto claro.

---

## 7. Escalabilidade

- **Camada web horizontalmente escalável (stateless):** sessões web (`SESSION_DRIVER=redis`), cache (`CACHE_DRIVER=redis`) e anexos (`s3`) ficam fora das instâncias PHP-FPM, permitindo rodar múltiplas instâncias atrás do balanceador de carga ([ADR-009](adrs/ADR-009-migracao-infraestrutura-vps-para-aws.md), [ADR-010](adrs/ADR-010-armazenamento-anexos-s3-com-url-temporaria.md), [ADR-011](adrs/ADR-011-sessoes-e-cache-centralizados-no-redis.md)).
- **Evolução de schema independente do nº de clínicas:** o schema único com `tenant_id` permite aplicar migrations em passo único para centenas de clínicas (900 clínicas ativas em fevereiro de 2025), eliminando o gargalo `O(N)` de `tenants:migrate` ([ADR-013](adrs/ADR-013-multi-tenancy-schema-unico-com-tenant-id.md)).
- **Processamento assíncrono desacoplado:** o `worker` processa envios externos (WhatsApp/SMS) independentemente da camada web, com fila dedicada `notificacoes`, `tries=3`, `$timeout=30` (worker `--timeout=60`, `retry_after=90`), backoff escalonado `[30, 120, 300]` e lock em Redis (`Cache::add`) contra duplicação ([ADR-005](adrs/ADR-005-fila-assincrona-redis-e-worker-dedicado.md)).
- **Controle de concorrência e carga:** rate limiting de 60 req/min na API (`RouteServiceProvider`), `lockForUpdate()` no profissional durante agendamento na API (`Api\V1\AgendamentoController`), downloads de anexos servidos direto pelo S3 sem sobrecarregar PHP-FPM, e compressão gzip no Nginx (`docker/nginx/default.conf`).
- **Limites estruturais atuais:** uma única instância lógica de PostgreSQL (RDS) e Redis (ElastiCache) compartilhada entre todas as clínicas; `EnfileirarLembretes` itera todas as clínicas em um único comando cron a cada 10 minutos (`Tenant::query()->orderBy('id')->each(...)`), executando uma consulta por tenant.

---

## 8. Segurança

- **Isolamento multi-tenant lógico:** aplicado na camada de aplicação pelo middleware `IdentificarTenant` + global scope `TenantScope` (`BelongsToTenant`) em todos os models de clínica, validado por suíte automatizada (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) ([ADR-013](adrs/ADR-013-multi-tenancy-schema-unico-com-tenant-id.md)).
- **Proteção de dados sensíveis (LGPD):** `Paciente.cpf` e `Agendamento.notas_clinicas` são criptografados em nível de campo com `AES-256-CBC` (`APP_KEY`) antes de gravar no banco; `cpf_hash` usa HMAC-SHA256 com chave segregada (`CPF_HASH_KEY`) fora do banco; `cpf`, `cpf_hash` e `senha` ficam ocultos em `Paciente::$hidden` ([ADR-012](adrs/ADR-012-criptografia-em-nivel-de-campo-cpf-e-notas-clinicas.md)).
- **Autenticação:**
  - *Painel web:* sessões no Redis com regeneração de sessão no login e invalidação/rotação de token CSRF no logout (`LoginController`), cookies `http_only = true` e `same_site = lax` (`config/session.php`), proteção CSRF (`VerifyCsrfToken`) e senhas com hash (`hashed` cast / bcrypt).
  - *API v1:* tokens Bearer opacos via Laravel Sanctum persistidos em `personal_access_tokens` com revogação direta por registro e tenant derivado do dono do token ([ADR-008](adrs/ADR-008-autenticacao-api-pacientes-laravel-sanctum.md)).
- **Anexos privados:** bucket S3 com bloqueio de acesso público, criptografia em repouso, IAM role restrita a `put`/`get`, validação de extensão/MIME (`pdf,jpg,jpeg,png,txt`) e tamanho máximo (10 MB na validação Laravel, 20 MB no Nginx/PHP) e download exclusivamente via URL pré-assinada temporária de 10 minutos ([ADR-010](adrs/ADR-010-armazenamento-anexos-s3-com-url-temporaria.md)).
- **Privacidade em erros:** `config/sentry.php` define `send_default_pii = false` e `sql_bindings = false` por padrão ([ADR-004](adrs/ADR-004-monitoramento-de-erros-com-sentry.md)).

---

## 9. Observabilidade

- **Monitoramento de exceções (Sentry):** `App\Exceptions\Handler` envia exceções não tratadas ao Sentry (`sentry/sentry-laravel` v4) via `Integration::captureUnhandledException($e)`. Breadcrumbs de logs, queries SQL (sem bindings), fila, comandos e chamadas HTTP vêm habilitados em `config/sentry.php`; `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example` (tracing de performance desabilitado por padrão) ([ADR-004](adrs/ADR-004-monitoramento-de-erros-com-sentry.md)).
- **Logs estruturados em `stderr`:** `.env.example` define `LOG_CHANNEL=stderr` (adequado a ambientes conteinerizados na nuvem, [ADR-009](adrs/ADR-009-migracao-infraestrutura-vps-para-aws.md)). Eventos de negócio e falhas são registrados via `Log`:
  - `RegistrarMudancaDeStatus`: `Log::info` com `agendamento_id`, `tenant_id`, `de`, `para` e `usuario_id` ([ADR-014](adrs/ADR-014-eventos-de-dominio-mudanca-status-agendamento.md)).
  - `AvisarListaEspera`: `Log::info` com `lista_espera_id` e `agendamento_id`.
  - `CanalComFallback`: `Log::warning` com canal que falhou, `paciente_id` e mensagem de erro antes de acionar fallback ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
  - `LogCanal`: `Log::info` em ambientes com driver `log`.
- **Health check e falhas assíncronas:** `GET /health` para sondas de disponibilidade (`routes/web.php`) e tabela `failed_jobs` no PostgreSQL para inspeção e reprocessamento (`queue:retry`) de falhas definitivas de lembretes ([ADR-005](adrs/ADR-005-fila-assincrona-redis-e-worker-dedicado.md), [ADR-009](adrs/ADR-009-migracao-infraestrutura-vps-para-aws.md)).

---

## 10. Riscos

Os riscos abaixo foram identificados diretamente na inspeção do código em `HEAD` e nos rastros históricos:

1. **Regressão em `TrustProxies` após upgrade para Laravel 10 (Alto):** `app/Http/Middleware/TrustProxies.php` teve `protected $proxies = '*'` (configurado em `69b2887` para o load balancer da AWS) sobrescrito de volta para `protected $proxies;` (nulo) no commit `40d1dc9`. Atrás de um load balancer, isso pode impedir o reconhecimento correto de `X-Forwarded-Proto` (HTTPS) e `X-Forwarded-For` (fazendo o rate limiting por IP da API contar todos os clientes sob o IP do balanceador).
2. **Ausência de controle de autorização (RBAC) no painel (Alto):** embora `users.papel` defina `admin`, `recepcao` e `profissional` e `User::ehAdmin()` exista, `AuthServiceProvider::$policies` está vazio e nenhum controller/middleware restringe acesso por papel. Qualquer usuário autenticado da clínica (incluindo recepção) tem acesso irrestrito às mesmas rotas e a dados sensíveis como `notas_clinicas`.
3. **Isolamento multi-tenant estritamente dependente da aplicação (Alto):** `TenantScope` só filtra quando `TenantContext::ativo()` é verdadeiro; em jobs, comandos CLI ou qualquer consulta usando `DB::table` / `withoutGlobalScopes()`, não há proteção no banco (RLS foi descartado na [ADR-013](adrs/ADR-013-multi-tenancy-schema-unico-com-tenant-id.md)). Adicionalmente, `tenant_id` ainda é `nullable` nas 7 tabelas migradas em `2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, permitindo integridade fraca caso algum fluxo omita o preenchimento.
4. **Feriados móveis congelados em 2020 (Médio):** `config/feriados.php` lista feriados móveis (`moveis`) apenas para **2019 e 2020**. Desde 2021, Carnaval, Sexta-Feira Santa e Corpus Christi não bloqueiam automaticamente a agenda em `App\Agenda\Disponibilidade::diaBloqueado()`, dependendo de bloqueio manual por cada clínica.
5. **Condição de corrida na marcação pelo painel web (Médio):** diferentemente da API v1 (que usa `DB::transaction` + `Profissional::lockForUpdate()`), `App\Http\Controllers\AgendamentoController::store()` verifica conflito e cria o agendamento sem transação nem lock pessimista, permitindo agendamentos simultâneos sobrepostos para o mesmo profissional.
6. **Ponto único de impacto no Redis compartilhado (Médio):** uma única instância Redis atende simultaneamente filas (`notificacoes`), cache/locks de deduplicação e sessões web ([ADR-011](adrs/ADR-011-sessoes-e-cache-centralizados-no-redis.md)). Uma queda ou eviction agressiva de memória derruba sessões ativas, perde locks de deduplicação (gerando risco de lembretes duplicados) e interrompe o enfileiramento.
7. **Tokens Sanctum sem expiração nem revogação pelo app (Médio):** `config/sanctum.php` define `'expiration' => null` e não existe rota na API v1 para logout/revogação de token pelo paciente (`routes/api.php`), mantendo tokens válidos indefinidamente até remoção manual no banco.
8. **Notificação da lista de espera incompleta e listeners síncronos (Médio):** `App\Listeners\AvisarListaEspera` marca `avisado_em` e apenas escreve em `Log::info`, sem disparar notificação real ao paciente; além disso, ambos os listeners de `AgendamentoStatusAlterado` rodam sincronamente na requisição HTTP ([ADR-014](adrs/ADR-014-eventos-de-dominio-mudanca-status-agendamento.md)).
9. **Health check superficial e rota ignorada incorreta no Sentry (Baixo):** `GET /health` retorna `{"status": "ok"}` sem verificar PostgreSQL ou Redis, podendo manter uma instância degradada no balanceador; em `config/sentry.php`, `ignore_transactions` ignora `/up` (padrão Laravel 11) em vez de `/health`.
10. **Gestão de chaves criptográficas, cookies seguros e CORS permissivo (Médio):** a perda de `APP_KEY` torna `cpf` e `notas_clinicas` irrecuperáveis, e não há rotina documentada de rotação de `APP_KEY` ou `CPF_HASH_KEY` ([ADR-012](adrs/ADR-012-criptografia-em-nivel-de-campo-cpf-e-notas-clinicas.md)). Em `config/session.php`, `SESSION_SECURE_COOKIE` depende de variável não explicitada em `.env.example`, e `config/cors.php` mantém `allowed_origins => ['*']` para `api/*`.
11. **Documentação histórica legada no repositório (Baixo):** `docs/ARQUITETURA.md` (de 2019) permanece no repositório descrevendo uma arquitetura obsoleta (VPS, schema por clínica, SMTP síncrono, disco local), exigindo que humanos e agentes de IA sejam direcionados a este HLD e ao índice de ADRs como fonte vigente.
