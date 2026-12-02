# ADR-007: API REST no monólito com versionamento na URL (`/api/v1`) para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Marcos Teixeira
- **Relações:**
  - `depends on`: [ADR-001: Monólito em PHP/Laravel com renderização server-side em Blade](ADR-001-monolito-laravel-com-blade-ssr.md)

## Contexto

Em fevereiro de 2021, Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do aplicativo mobile do paciente (ver horários livres, marcar consulta, listar agendamentos e cancelar). Até então, toda a interface da Horalis era renderizada em Blade para a equipe da clínica, não existindo API pública para pacientes.

Como o cliente seria um aplicativo distribuído em lojas móveis (Apple App Store / Google Play), não seria possível forçar todos os usuários a atualizar o app imediatamente — versões antigas permaneceriam em uso por meses, exigindo uma estratégia de versionamento que impedisse quebras de contrato.

Cabe notar que o documento `docs/ARQUITETURA.md` (julho de 2019, seção "Próximos passos") previa construir uma **API GraphQL** e **separar a agenda em um microsserviço em 2020**. Na prática, em fevereiro de 2021, nenhuma dessas duas diretrizes foi seguida. **Needs Input:** as fontes não registram por que o plano de 2019 (GraphQL + microsserviço de agenda) foi abandonado sem discussão registrada no `#arquitetura`.

## Opções consideradas

1. **API REST no mesmo monólito Laravel com versão no caminho da URL (`/api/v1/...`)**
   - Reaproveita models, regras de agenda, banco e infraestrutura do monólito em `routes/api.php`.
   - Versionamento na URL simplifica roteamento no Laravel, visibilidade em logs e configuração de base URL no app mobile.
2. **Versionamento via cabeçalho HTTP (`Accept` / header customizado)**
   - Levantada por Marcos Teixeira como potencialmente "mais correta" do ponto de vista REST.
   - Descartada em favor da URL pela maior simplicidade de leitura em logs, roteamento e configuração no cliente mobile.
3. **API GraphQL e/ou serviço separado de agenda**
   - Citadas como intenção futura em `docs/ARQUITETURA.md` (2019), mas não adotadas. **Needs Input:** motivos explícitos do descarte não constam nas fontes.

## Decisão

Construir a interface do aplicativo do paciente como uma **API HTTP REST JSON dentro do mesmo monólito Laravel** (`routes/api.php` e `app/Http/Controllers/Api/V1/`), adotando **versionamento explícito na URL sob o prefixo `/api/v1`**.

A estratégia permite evoluir o contrato de forma retrocompatível na `v1` (como ocorreu na adição de paginação em `1cd87ff`, dados de profissional/serviço em `5da94bb` e reagendamento via parâmetro `reagendar_de` em `09c6423`) e reservar `/api/v2` apenas para mudanças incompatíveis, mantendo a `v1` ativa enquanto versões antigas do app estiverem em uso.

## Consequências

### Positivas

- Entrega rápida da primeira versão da API em cerca de um mês (em produção em 2021-03-24) compartilhando o mesmo monólito, banco e testes.
- Alta longevidade do contrato: em agosto de 2023, o app 3.0 continuava consumindo `/api/v1` sem necessidade de criar uma `v2` (`contexto/slack/arquitetura.md`, 2023-08-01).
- Diagnóstico simplificado em logs de acesso e monitoramento, pois a versão consumida fica visível diretamente no path HTTP.

### Negativas

- Inicialmente levou à duplicação de regras de cálculo de horários livres entre os controllers Blade e os controllers da API (mitigada posteriormente em 2025 com a extração de `App\Agenda\Disponibilidade` nos commits `e3b2252` e `8cd4f7d`).
- O monólito passou a atender dois perfis distintos de cliente (painel web stateful e app mobile via API com rate limit de 60 req/min em `RouteServiceProvider`), compartilhando o mesmo pool de recursos PHP-FPM.

## Evidências

- **Commits:**
  - `4381c6b` (2021-03-02) — configuração inicial de `routes/api.php` e Sanctum.
  - `e75f608` (2021-03-04) — criação do prefixo `/api/v1` e endpoint `POST /api/v1/auth/token`.
  - `c1f87bc` (2021-03-09) — `GET /api/v1/horarios`.
  - `5d1b376` (2021-03-11) — `GET` e `POST /api/v1/agendamentos`.
  - `b267361` (2021-03-17) — `DELETE /api/v1/agendamentos/{id}`.
  - `4f09b9c` (2021-03-23) — suíte de testes da API v1.
- **Arquivos no repositório:**
  - `routes/api.php`
  - `app/Providers/RouteServiceProvider.php`
  - `app/Http/Controllers/Api/V1/AuthController.php`
  - `app/Http/Controllers/Api/V1/HorarioController.php`
  - `app/Http/Controllers/Api/V1/AgendamentoController.php`
  - `app/Http/Resources/AgendamentoResource.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24 e 2023-08-01) — definição de REST no monólito, debate URL vs header e longevidade da `v1`.
  - `docs/ARQUITETURA.md` (seção "Próximos passos") — registro anterior de 2019 que previa GraphQL e microsserviço de agenda.
