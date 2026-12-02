# ADR-002: Isolamento multi-tenant com um schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO), com orientação jurídica de Dr. Otávio
- **Relações:**
  - `superseded by`: [ADR-013: Unificação do multi-tenancy para schema único com coluna `tenant_id` e escopo global](ADR-013-multi-tenancy-schema-unico-com-tenant-id.md)

## Contexto

A Horalis armazena dados de saúde de pacientes de múltiplas clínicas parceiras e clientes. Durante o kickoff técnico de 2019-04-02, a CEO Helena Duarte trouxe a orientação do advogado da empresa (Dr. Otávio): como dados de saúde são classificados como dados sensíveis pela LGPD, os dados de cada clínica deveriam ser isolados da forma mais forte que fosse viável, evitando que um erro de programação expusesse registros de pacientes de uma clínica para outra.

## Opções consideradas

1. **Um schema PostgreSQL por clínica (`clinica_<slug>`) no mesmo banco**
   - Mantém o schema `public` apenas com tabelas globais (`tenants` e `users`) e replica as tabelas operacionais (`profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `pacientes`, `agendamentos`, `anexos`) dentro do schema exclusivo de cada clínica.
   - Um middleware (`DefinirSchemaTenant`) ajusta o `search_path` da conexão PostgreSQL por requisição.
2. **Banco único com schema compartilhado e coluna `clinica_id` em cada tabela**
   - Exigiria filtrar todas as consultas pela coluna da clínica.
   - Descartada no kickoff pelo risco de vazamento entre clínicas caso alguma consulta omitisse o filtro.

## Decisão

Adotar o modelo de **um schema PostgreSQL por clínica (`clinica_<slug>`)** dentro de uma única instância PostgreSQL.

Na implementação:
- O schema `public` manteve as tabelas compartilhadas (`tenants` com a coluna `schema`, e `users`).
- As migrations das tabelas de clínica foram separadas em `database/migrations/tenant/`.
- O componente `App\Tenancy\GerenciadorSchemas` e o middleware `App\Http\Middleware\DefinirSchemaTenant` alteravam o `search_path` da conexão para `clinica_<slug>, public` conforme o usuário autenticado.
- Foram criados os comandos Artisan `tenants:migrate` (para aplicar migrations sequencialmente em todos os schemas) e `tenants:criar` (para provisionar registro, schema e usuário admin de novas clínicas).

Esta decisão foi posteriormente substituída em 2022 pela [ADR-013](ADR-013-multi-tenancy-schema-unico-com-tenant-id.md) após o incidente de deploy de 2022-04-12.

## Consequências

### Positivas

- Isolamento lógico-estrutural forte no nível de schema PostgreSQL: uma consulta SQL sem filtro explícito não consegue ler dados de outra clínica.
- Atendimento direto à recomendação jurídica inicial relativa à LGPD no lançamento do MVP.

### Negativas

- Complexidade adicional no fluxo de migrations: toda tabela da clínica exigia migration em `database/migrations/tenant/` e execução dedicada via `php artisan tenants:migrate`.
- Tempo de execução de migrations crescendo linearmente com o número de clínicas (`O(N)`): em 2022-04-12, com 380 schemas, a criação da coluna `convenio` com índice em `agendamentos` levou aproximadamente 5h30.
- Janela prolongada de estado misto durante deploys, na qual o código novo convivia com schemas ainda não migrados, causando erros 500 no painel, na API e nos jobs de lembrete.
- Crescimento do volume de metadados e pressão sobre conexões no PostgreSQL/RDS à medida que a base de clínicas cresceu.

## Evidências

- **Commits:**
  - `3b304c1` (2019-05-06) — início da implementação de tenancy e criação da tabela `tenants` com coluna `schema`.
  - `7a4da6a` (2019-05-08) — separação de migrations em `database/migrations/tenant/`, `DefinirSchemaTenant` e `GerenciadorSchemas`.
  - `797ec44` (2019-05-10) — criação do comando `tenants:migrate` (`app/Console/Commands/TenantsMigrate.php`).
  - `47031f4` (2019-05-17) — criação do comando `tenants:criar` (`app/Console/Commands/CriarTenant.php`).
  - `827b1b7` (2022-06-28) — remoção definitiva do modelo de schema por clínica.
- **Arquivos no repositório:**
  - `database/migrations/2019_05_06_140000_create_tenants_table.php`
  - `app/Http/Middleware/DefinirSchemaTenant.php` (removido em `827b1b7`)
  - `app/Tenancy/GerenciadorSchemas.php` (removido em `827b1b7`)
  - `app/Console/Commands/TenantsMigrate.php` (removido em `827b1b7`)
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3) — orientação do advogado (Dr. Otávio), decisão e alternativa `clinica_id` descartada.
  - `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas") — descrição detalhada do `search_path` e dos comandos `tenants:*`.
  - `contexto/slack/arquitetura.md` (2019-05-14) — confirmação do funcionamento do middleware e do `tenants:migrate`.
  - `docs/postmortems/2022-04-12-deploy-travado.md` — documentação do incidente que expôs os limites estruturais dessa decisão.
