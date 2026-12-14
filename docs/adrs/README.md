# Índice de Decisões Arquiteturais (ADRs) — Horalis

Este índice reúne as decisões arquiteturais reconstruídas da Horalis no período de **2019 a 2025**, a partir do código-fonte, do histórico completo do Git e dos rastros preservados em `docs/` e `contexto/`.

Onde as fontes não informam o motivo ou as alternativas avaliadas, a lacuna está sinalizada explicitamente com **`Needs Input`**. Onde há contradição entre fontes, a divergência e o critério de resolução estão registrados na respectiva ADR.

## Linha do tempo das ADRs

| Nº | Título | Status | Data | Destaques / Relações |
|---|---|---|---|---|
| 001 | [Monólito em PHP/Laravel com renderização server-side em Blade](ADR-001-monolito-laravel-com-blade-ssr.md) | `Accepted` | 2019-04-02 | `relates to` ADR-009; `Needs Input` (PostgreSQL) |
| 002 | [Isolamento multi-tenant com um schema PostgreSQL por clínica](ADR-002-multi-tenancy-schema-por-clinica.md) | `Superseded` | 2019-04-02 | `superseded by` ADR-013 |
| 003 | [Envio síncrono de lembretes por e-mail via comando agendado no cron](ADR-003-lembretes-sincronos-por-email-via-cron.md) | `Superseded` | 2019-06-04 | `superseded by` ADR-005; `relates to` ADR-006 |
| 004 | [Monitoramento de erros em produção com Sentry](ADR-004-monitoramento-de-erros-com-sentry.md) | `Accepted` | 2019-09-10 | `Needs Input` (motivação e alternativas) |
| 005 | [Processamento assíncrono de lembretes com filas no Redis e worker dedicado](ADR-005-fila-assincrona-redis-e-worker-dedicado.md) | `Accepted` | 2020-02-12 | `supersedes` ADR-003 |
| 006 | [Abstração de canais de lembrete (`CanalLembrete`) e envio por SMS via Twilio](ADR-006-abstracao-canal-lembrete-e-sms-twilio.md) | `Accepted` | 2020-03-10 | `depends on` ADR-005; `relates to` ADR-003; `amended by` ADR-015 |
| 007 | [API REST no monólito com versionamento na URL (`/api/v1`) para o app do paciente](ADR-007-api-rest-versionada-na-url-no-monolito.md) | `Accepted` | 2021-02-17 | `depends on` ADR-001; `Needs Input` (descarte de GraphQL/microsserviço) |
| 008 | [Autenticação da API do paciente com Laravel Sanctum e tokens opacos](ADR-008-autenticacao-api-pacientes-laravel-sanctum.md) | `Accepted` | 2021-02-17 | `depends on` ADR-007; `relates to` ADR-013 |
| 009 | [Migração de infraestrutura da VPS única para serviços gerenciados na AWS com contêineres](ADR-009-migracao-infraestrutura-vps-para-aws.md) | `Accepted` | 2021-06-07 | `relates to` ADR-001; `Needs Input` (motivação e alternativas de nuvem) |
| 010 | [Armazenamento de anexos no Amazon S3 com URLs pré-assinadas temporárias](ADR-010-armazenamento-anexos-s3-com-url-temporaria.md) | `Accepted` | 2021-08-10 | `depends on` ADR-009; `relates to` ADR-011; `Needs Input` (alternativas) |
| 011 | [Centralização de sessões web e cache no Redis](ADR-011-sessoes-e-cache-centralizados-no-redis.md) | `Accepted` | 2021-08-10 | `depends on` ADR-005 e ADR-009; `relates to` ADR-010; `Needs Input` (alternativas) |
| 012 | [Criptografia em nível de campo para CPF e notas clínicas com busca via HMAC-SHA256](ADR-012-criptografia-em-nivel-de-campo-cpf-e-notas-clinicas.md) | `Accepted` | 2022-05-04 | Pré-requisito formal da ADR-013 |
| 013 | [Unificação do multi-tenancy para schema único com coluna `tenant_id` e escopo global](ADR-013-multi-tenancy-schema-unico-com-tenant-id.md) | `Accepted` | 2022-05-20 | `supersedes` ADR-002; `depends on` ADR-012; `relates to` ADR-008; divergência registrada |
| 014 | [Desacoplamento de mudanças de status de agendamento via evento de domínio e listeners](ADR-014-eventos-de-dominio-mudanca-status-agendamento.md) | `Accepted` | 2022-10-04 | `Needs Input` (motivação e alternativas) |
| 015 | [WhatsApp via Meta Cloud API direta como canal principal com fallback para SMS](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) | `Accepted` | 2023-09-12 | `amends` ADR-006; `depends on` ADR-005 |

## Grafo de relações entre ADRs

O diagrama abaixo representa exatamente todas as relações declaradas nos metadados das ADRs (uma seta por par relacionado).

```mermaid
flowchart TD
    classDef accepted fill:#e6f4ea,stroke:#1e7e34,color:#111
    classDef superseded fill:#f1f3f4,stroke:#5f6368,stroke-dasharray: 5 5,color:#444

    ADR001["ADR-001: Monólito Laravel + Blade"]:::accepted
    ADR002["ADR-002: Multi-tenancy schema por clínica"]:::superseded
    ADR003["ADR-003: Lembretes síncronos via cron/e-mail"]:::superseded
    ADR004["ADR-004: Monitoramento com Sentry"]:::accepted
    ADR005["ADR-005: Fila Redis e worker dedicado"]:::accepted
    ADR006["ADR-006: CanalLembrete e SMS Twilio"]:::accepted
    ADR007["ADR-007: API REST /api/v1 no monólito"]:::accepted
    ADR008["ADR-008: Autenticação API com Sanctum"]:::accepted
    ADR009["ADR-009: Migração VPS para AWS"]:::accepted
    ADR010["ADR-010: Anexos S3 + URL temporária"]:::accepted
    ADR011["ADR-011: Sessões e cache no Redis"]:::accepted
    ADR012["ADR-012: Criptografia CPF/notas + HMAC"]:::accepted
    ADR013["ADR-013: Schema único com tenant_id"]:::accepted
    ADR014["ADR-014: Evento AgendamentoStatusAlterado"]:::accepted
    ADR015["ADR-015: WhatsApp Cloud API + fallback SMS"]:::accepted

    ADR005 -->|"supersedes"| ADR003
    ADR006 -->|"depends on"| ADR005
    ADR006 -.->|"relates to"| ADR003
    ADR007 -->|"depends on"| ADR001
    ADR008 -->|"depends on"| ADR007
    ADR009 -.->|"relates to"| ADR001
    ADR010 -->|"depends on"| ADR009
    ADR010 -.->|"relates to"| ADR011
    ADR011 -->|"depends on"| ADR005
    ADR011 -->|"depends on"| ADR009
    ADR013 -->|"supersedes"| ADR002
    ADR013 -->|"depends on"| ADR012
    ADR013 -.->|"relates to"| ADR008
    ADR015 -->|"amends"| ADR006
    ADR015 -->|"depends on"| ADR005
```

## Candidatos avaliados que não pediam ADR (Regra dos 3 Es)

Para decidir o que entra como ADR, aplicou-se a **regra dos 3 Es**: uma decisão arquitetural precisa ser **Estrutural** (afeta fronteiras, componentes, fluxos, atributos de qualidade ou integrações), **Evidente** (tem trade-off real e alternativas relevantes) e **Estável** (difícil ou custosa de reverter). Os itens abaixo foram analisados nas fontes e descartados como matéria de ADR:

| Candidato avaliado | Evidências (commits / rastros) | Análise pela regra dos 3 Es |
|---|---|---|
| **Troca de `php-cs-fixer` pelo Laravel Pint** | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | **Não Estrutural / Não Estável:** ferramenta de formatação de código (`pint.json`) sem impacto na arquitetura em tempo de execução, fácil de substituir. Pertence a diretrizes de engenharia (engineering guidelines), não a ADR. |
| **Hotfix de fuso horário nos lembretes (3h adiantados)** | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | **Não Estrutural / Não Evidente:** correção de bug (defeito introduzido na reescrita de junho de 2022 ao usar `now()` em UTC do Postgres). Corrigir um defeito não envolve trade-off arquitetural entre alternativas válidas. |
| **Calibração de `timeout`, `tries` e `backoff` dos jobs de lembrete** | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Não Estrutural / Não Estável:** ajuste operacional de parâmetros (`$timeout = 30`, `$tries = 3`, `$backoff = [30, 120, 300]`, `--timeout=60`) sobre uma arquitetura de filas já existente ([ADR-005](ADR-005-fila-assincrona-redis-e-worker-dedicado.md)), trivial de recalibrar sem mudar fronteiras do sistema. |
| **Upgrades rotineiros de versão (Laravel 6/8/9/10, PHP 7.4–8.2, Postgres 13/15/16, Redis 7, Sentry 4)** | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `ea99585`, `3962b4f`, `c83bd4a`, `4e03756`; `contexto/slack/arquitetura.md` (2023-07-05, 2024-02-07) | **Não Estrutural:** manutenção preventiva de ciclo de vida de dependências que preserva a mesma stack e os mesmos contratos externos (como resumido por Rafael em 2023-07-05: *"nada, só dependência"*). |
| **Convenções de processo do time (prefixo de branch `feat/`/`fix/` e política de não fazer deploy na sexta)** | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2021-07-14, 2021-08-13) | **Não Estrutural:** normas de fluxo de trabalho e governança de equipe (engineering practices), fora do escopo estrutural de arquitetura de software. |
| **Extração do serviço interno `App\Agenda\Disponibilidade`** | `e3b2252`, `a09664a`, `8cd4f7d` | **Não Estrutural / Não Estável:** refatoração interna (DRY) para eliminar duplicação de cálculo de horários livres entre controllers Blade e API dentro do mesmo monólito, sem alterar contratos externos, banco ou topologia, e facilmente reversível. |
| **Experimento (PoC) de busca de pacientes com Laravel Scout e Meilisearch** | `a08461f`, `0494bd3`, `8629f57`, `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09, 2023-05-18, 2023-05-24, 2023-06-06 e 2023-06-07) | **Não Estável:** aprovado explicitamente como teste temporário de duas semanas (*"ok, mas é teste. duas semanas e a gente decide"*) e integralmente revertido em junho de 2023 (três reverts e desligamento do contêiner) porque o custo operacional não compensou para o volume (~30 mil pacientes na maior clínica), sem consolidar decisão duradoura nem deixar qualquer vestígio no código ou na arquitetura atual. |
| **Funcionalidades incrementais de domínio (link de teleconsulta, campo convênio, status `faltou`/`realizado`, CRUD lista de espera, reagendamento via `reagendar_de`, relatório CLI de faltas)** | `e28ebbc`, `fc66a73`, `bc6e413`, `7af58ab`, `09c6423`, `da7e7f6` | **Não Estrutural:** evoluções funcionais de produto implementadas diretamente sobre o modelo relacional, painel e API já estabelecidos, sem alterar decisões arquiteturais de base. |
| **Ajustes pontuais de ambiente de desenvolvimento e configuração (gzip no nginx, entrypoint com migrate/seed, `adobe/s3mock`, banco `horalis_test`, tags fixas no Compose)** | `239b90b`, `eff7ee9`, `23ac85a`, `5bedfc9`, `989d7cc`; `contexto/slack/arquitetura.md` (2025-03-11) | **Não Estrutural / Não Estável:** melhorias de ergonomia de desenvolvimento (DX) e ajustes localizados de configuração/infraestrutura de baixo custo de reversão. |
