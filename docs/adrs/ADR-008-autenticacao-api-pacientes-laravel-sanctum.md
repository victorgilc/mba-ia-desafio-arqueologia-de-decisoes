# ADR-008: Autenticação da API do paciente com Laravel Sanctum e tokens opacos

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Juliana Prado
- **Relações:**
  - `depends on`: [ADR-007: API REST no monólito com versionamento na URL (`/api/v1`) para o app do paciente](ADR-007-api-rest-versionada-na-url-no-monolito.md)
  - `relates to`: [ADR-013: Unificação do multi-tenancy para schema único com coluna `tenant_id` e escopo global](ADR-013-multi-tenancy-schema-unico-com-tenant-id.md)

## Contexto

Com a criação da API `/api/v1` para o aplicativo mobile do paciente, tornou-se necessário definir um mecanismo de autenticação adequado para clientes móveis (diferente da autenticação baseada em cookies de sessão usada no painel Blade pela equipe das clínicas).

O mecanismo precisava autenticar pacientes por dispositivo e permitir **revogação imediata** em cenários reais de clínica, como perda/roubo de celular do paciente ou bloqueio de acesso pela clínica.

## Opções consideradas

1. **JWT stateless com `tymon/jwt-auth` (eventualmente combinado com blacklist em cache ou refresh tokens curtos)**
   - Proposta inicial de Beatriz Nogueira por familiaridade prévia.
   - Descartada porque JWT puro dificulta revogação imediata de dispositivos perdidos ou pacientes bloqueados; adicionar blacklist em cache ou fluxo de refresh token acabaria "reinventando sessão em cima de JWT", além de introduzir uma dependência de terceiros.
2. **Laravel Sanctum com tokens pessoais opacos armazenados no banco (`personal_access_tokens`)**
   - Pacote oficial do ecossistema Laravel.
   - Permite emitir um token por dispositivo e revogá-lo instantaneamente removendo o registro na tabela `personal_access_tokens`.

## Decisão

Adotar **Laravel Sanctum (`laravel/sanctum`)** com emissão de **tokens Bearer opacos persistidos no banco de dados** (um token nomeado por dispositivo via `POST /api/v1/auth/token`), tornando `App\Models\Paciente` autenticável (`Authenticatable` + trait `HasApiTokens`) com senha própria (`pacientes.senha`).

Evolução do vínculo com multi-tenancy:
- Na fase inicial com schema por clínica (2021), a tabela `personal_access_tokens` residia em cada schema da clínica, exigindo o cabeçalho `X-Clinica` nas requisições autenticadas para selecionar o `search_path` antes da validação do token.
- Após a unificação para schema único em 2022 ([ADR-013](ADR-013-multi-tenancy-schema-unico-com-tenant-id.md)), o commit `9356b12` (2022-07-12) removeu `IdentificarTenantPorCabecalho`, passando a identificar a clínica nas rotas protegidas diretamente a partir do dono do token (`$request->user()->tenant_id`) via middleware `IdentificarTenant`, mantendo o campo `clinica` (slug) apenas no login (`POST /api/v1/auth/token`).

## Consequências

### Positivas

- Revogação imediata e simples de acesso por dispositivo (basta remover o registro em `personal_access_tokens`), atendendo casos de celular perdido ou paciente bloqueado.
- Redução de risco de manutenção por utilizar biblioteca oficial do Laravel em vez de pacote de terceiros (`tymon/jwt-auth`).
- Após a unificação do banco em 2022, simplificou a segurança multi-tenant da API ao derivar o tenant diretamente do paciente autenticado pelo token, eliminando dependência de cabeçalho enviado pelo cliente nas rotas autenticadas.

### Negativas

- Toda requisição autenticada na API realiza consulta ao banco PostgreSQL para validar o token opaco (não é stateless).
- Na configuração atual (`config/sanctum.php`), `expiration` está definido como `null` (tokens sem expiração automática global, embora a coluna `expires_at` exista na tabela desde `40d1dc9` / `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`) e não há endpoint exposto de logout/revogação pelo próprio paciente na `v1`.

## Evidências

- **Commits:**
  - `4381c6b` (2021-03-02) — instalação do `laravel/sanctum`, criação de `config/sanctum.php` e migration `create_personal_access_tokens_table`.
  - `e75f608` (2021-03-04) — implementação de `AuthController::store`, adição de `HasApiTokens` em `Paciente` e coluna `senha`.
  - `7e10085` (2021-04-20) — definição de senha do app na ficha do paciente.
  - `9356b12` (2022-07-12) — identificação do tenant pelo dono do token e remoção de `IdentificarTenantPorCabecalho`.
- **Arquivos no repositório:**
  - `composer.json`
  - `config/sanctum.php`
  - `app/Http/Controllers/Api/V1/AuthController.php`
  - `app/Models/Paciente.php`
  - `routes/api.php`
  - `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18) — debate Sanctum vs `tymon/jwt-auth`, justificativa de revogação e decisão de um token por dispositivo.
