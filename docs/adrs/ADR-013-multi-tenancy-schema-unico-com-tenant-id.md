# ADR-013: Unificação do multi-tenancy para schema único com coluna `tenant_id` e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - `supersedes`: [ADR-002: Isolamento multi-tenant com um schema PostgreSQL por clínica](ADR-002-multi-tenancy-schema-por-clinica.md)
  - `depends on`: [ADR-012: Criptografia em nível de campo para CPF e notas clínicas com busca via HMAC-SHA256](ADR-012-criptografia-em-nivel-de-campo-cpf-e-notas-clinicas.md)
  - `relates to`: [ADR-008: Autenticação da API do paciente com Laravel Sanctum e tokens opacos](ADR-008-autenticacao-api-pacientes-laravel-sanctum.md)

## Contexto

Em 2022-04-12, o deploy da release 2.14 (adição da coluna indexada `convenio` em `agendamentos`) precisou executar `php artisan tenants:migrate` sequencialmente em **380 schemas de clínicas**, levando aproximadamente **5h30** (das 10h12 às 15h44). Como o código novo já estava ativo nas duas instâncias antes da conclusão das migrations, todas as 380 clínicas sofreram erros 500 no painel e na API durante a janela de estado misto, além de cerca de 1.900 lembretes atrasados, ~300 não enviados e 112 chamados de suporte (`docs/postmortems/2022-04-12-deploy-travado.md`).

Com previsão comercial de ultrapassar 600 clínicas até o fim de 2023 (chegando a 900 clínicas ativas em fevereiro de 2025), o postmortem abriu a ação de reavaliar o modelo de multi-tenancy. Qualquer solução precisava resolver dois problemas estruturais: (1) o tempo de migration crescendo linearmente com o número de clínicas e (2) a existência de estado misto durante o deploy.

### Registro de divergência entre fontes

Há uma **divergência explícita entre as fontes** sobre o motivo real desta decisão:

- **Fonte A (adotada):** `contexto/atas/2022-05-20-reuniao-tenancy.md` e `docs/postmortems/2022-04-12-deploy-travado.md`. A ata formal contemporânea da reunião de decisão registra que o motivo foi **resolver o problema de deploy e migrations** (`5h30` e estado misto em 380 schemas). Thiago Fonseca mencionou a possível redução de conexões, metadados e tamanho da instância RDS apenas como *"efeito colateral bem-vindo"*, e a ata registra expressamente: **"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."**
- **Fonte B (divergente, descartada como motivação):** `contexto/slack/geral.md` (2023-10-17). Dezessete meses depois, montando slides para o conselho, Helena Duarte afirmou: *"a unificação do banco foi pra economizar no RDS"*, ao que Thiago respondeu apenas *"sim, a conta caiu bastante depois disso"*, sem corrigir a premissa sobre o motivo.

**Justificativa da fonte adotada:** adota-se a ata de 2022-05-20 combinada ao postmortem de 2022-04-14 por serem documentos técnicos primários, contemporâneos à decisão e assinados pelos participantes da reunião decisória. A troca de mensagens no `#geral` em outubro de 2023 é uma reconstrução tardia de memória feita por alguém que não participou da reunião de 2022-05-20 (alinhado ao aviso de `contexto/LEIA-ME.md`: *"As pessoas falam de memória"*), confundindo um efeito colateral positivo (queda na conta do RDS) com a causa raiz da decisão.

## Opções consideradas

1. **(a) Manter um schema por clínica, executando migrations em paralelo por schema**
   - Protótipo de Juliana Prado mostrou que 8 workers em paralelo reduziriam 5h30 para ~50 minutos.
   - **Descartada:** apenas reduz o tempo sem alterar a natureza do problema (`O(N)` continua crescendo com o número de clínicas), mantém estado misto durante o deploy e corre risco de degradar o banco para todos com criação concorrente de índices em tabelas grandes.
2. **(b) Um banco de dados por clínica**
   - Levantada por Thiago Fonseca por completude.
   - **Descartada:** agrava o problema de migrations (380 bancos com conexões separadas) e piora custo e limites de conexões no RDS.
3. **(c) Schema único com Row Level Security (RLS) do PostgreSQL**
   - Proposta por Beatriz Nogueira (políticas de RLS filtrando linhas por variável de sessão da clínica).
   - **Descartada:** conflita com pool de conexões (risco de uma requisição ou job herdar a variável de sessão de outra clínica em conexões reaproveitadas) e o time não dominava RLS, considerando arriscado operar políticas difíceis de validar em testes.
4. **(d) Schema único (`public`) com coluna `tenant_id` e escopo global na aplicação (`BelongsToTenant`)**
   - Proposta por Rafael Lima e Marcos Teixeira: todas as tabelas operacionais unificadas com `tenant_id`, filtro automático via global scope nos models, identificação da clínica por middleware e retorno ao `php artisan migrate` padrão.

## Decisão

Adotar o modelo de **schema único (`public`) com coluna `tenant_id` em todas as tabelas de clínica e isolamento lógico aplicado na aplicação** (opção **d**), condicionado à conclusão prévia da criptografia de `cpf` e `notas_clinicas` ([ADR-012](ADR-012-criptografia-em-nivel-de-campo-cpf-e-notas-clinicas.md)):

- **Escopo global nos models:** criação de `App\Tenancy\TenantContext` (singleton por ciclo de requisição), `App\Tenancy\TenantScope` (global scope filtrando `where('tenant_id', ...)`) e trait `App\Tenancy\BelongsToTenant` (aplica o scope e preenche `tenant_id` no evento `creating`) em todos os models de clínica (`Agendamento`, `Anexo`, `Bloqueio`, `Disponibilidade`, `Paciente`, `Profissional`, `Servico`, `User` e posteriormente `ListaEspera`).
- **Identificação do tenant:** middleware `App\Http\Middleware\IdentificarTenant` (alias `tenant`) resolve o tenant a partir de `$request->user()->tenant_id` tanto no painel web quanto na API (após `9356b12` remover `IdentificarTenantPorCabecalho`, eliminando a dependência do header `X-Clinica` nas rotas autenticadas da API).
- **Migrations e migração de dados:** movimentação das migrations de `database/migrations/tenant/` para `database/migrations/`, adição da chave estrangeira indexada `tenant_id` e unicidade composta `(tenant_id, email)` em `pacientes`, cópia dos dados via comando temporário `UnificarSchemas` em janela de sábado (concluída em 2022-06-27 com verificação de contagens) e remoção de `GerenciadorSchemas`, `DefinirSchemaTenant`, `TenantsMigrate`, `CriarTenant` e da coluna `tenants.schema` (`827b1b7`).
- **Mitigação de risco de vazamento:** criação de suíte dedicada de testes de isolamento entre clínicas (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) e regra de revisão obrigatória para uso de `withoutGlobalScopes` ou `DB::table`.

## Consequências

### Positivas

- Migrations passaram a executar em passo único (`php artisan migrate`), com tempo independente do número de clínicas e sem estado misto entre clínicas durante o deploy — sustentando o crescimento até 900 clínicas ativas em 2025.
- Simplificação substancial da operação de banco, provisionamento de clínicas e pipeline de deploy (extinção de `tenants:migrate` e `tenants:criar`).
- Efeito colateral positivo confirmado posteriormente: redução do número de conexões, metadados e custo da instância AWS RDS (`contexto/slack/geral.md`, 2023-10-17).
- Eliminação do header `X-Clinica` nas rotas autenticadas da API (`9356b12`), derivando o tenant de forma segura do dono do token Sanctum.

### Negativas

- Perda do isolamento físico por schema no banco: qualquer consulta que contorne o Eloquent (`DB::table`, SQL cru, `withoutGlobalScopes`) ou rode fora de contexto HTTP sem `TenantContext` ativo (como jobs e comandos CLI) depende estritamente de filtros manuais por `tenant_id` e de disciplina de revisão/testes.
- A reescrita do comando `EnfileirarLembretes` durante a unificação introduziu temporariamente um bug de fuso horário (comparação com `now()` em UTC do Postgres), causando lembretes enviados 3 horas adiantados até o hotfix `81c9949` em 2022-11-08.
- Exigiu janela de manutenção planejada (sábado, 2022-06-25/27) e ensaio prévio em cópia de produção para migração de dados sem perda.

## Evidências

- **Commits:**
  - `396964c` (2022-06-07) — `TenantContext`, `TenantScope`, `BelongsToTenant` e aplicação nos models.
  - `e75b0d0` (2022-06-08) — middleware `IdentificarTenant` e helper `Controller::tenant()`.
  - `08fab1a` (2022-06-09) — movimentação das migrations para o schema `public` e adição de `tenant_id`.
  - `f60eb60` (2022-06-14) — comando `UnificarSchemas` para cópia e conferência de contagens (removido após uso em `d7a7363`).
  - `f61f605` (2022-06-21) — testes de isolamento entre clínicas (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`).
  - `827b1b7` (2022-06-28) — remoção de schema por clínica (`GerenciadorSchemas`, `DefinirSchemaTenant`, `TenantsMigrate`, `CriarTenant`, coluna `tenants.schema`).
  - `9356b12` (2022-07-12) — tenant da API identificado diretamente pelo dono do token Sanctum.
- **Arquivos no repositório:**
  - `app/Tenancy/BelongsToTenant.php`
  - `app/Tenancy/TenantContext.php`
  - `app/Tenancy/TenantScope.php`
  - `app/Http/Middleware/IdentificarTenant.php`
  - `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
  - `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`
  - `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`
- **Rastros:**
  - `docs/postmortems/2022-04-12-deploy-travado.md` — incidente gatilho e ação de reavaliação do multi-tenancy.
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` — avaliação das 4 opções, decisão, riscos, pré-condição de criptografia e nota explícita de que economia no RDS não foi o motivo.
  - `contexto/slack/arquitetura.md` (2022-05-20 e 2022-06-27) — conclusão bem-sucedida da janela de migração de sábado.
  - `contexto/slack/geral.md` (2023-10-17) — fonte divergente atribuindo retrospectivamente a unificação à economia no RDS.
