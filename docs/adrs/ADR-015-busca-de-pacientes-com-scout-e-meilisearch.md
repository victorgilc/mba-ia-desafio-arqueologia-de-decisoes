# ADR-015: Busca de pacientes com Laravel Scout e Meilisearch

- **Status:** Rejected
- **Data:** 2023-06-06
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Thiago Fonseca
- **Relações:** Nenhuma relação formal registrada com outras ADRs.

## Contexto

Em maio de 2023, clínicas de maior porte reclamaram da busca de pacientes por nome no painel (`PacienteController::index`, que utiliza `where('nome', 'ilike', ...)` no PostgreSQL): quando a recepção digitava o nome com erro de digitação ou sem acento (ex.: "Joao Sauza" para encontrar "João Souza"), o registro não era localizado.

Em 2023-05-09 (`contexto/slack/geral.md`), Marcos Teixeira e Thiago Fonseca propuseram avaliar um motor de busca dedicado com **Laravel Scout + Meilisearch** rodando em contêiner ao lado do worker. Rafael Lima autorizou a iniciativa explicitamente como um **experimento (PoC) de duas semanas**, após o qual o time decidiria pela adoção ou reversão com base em resultados reais.

Durante o teste, em 2023-05-24, o Meilisearch reiniciou de madrugada e as atualizações de pacientes daquele período foram perdidas, deixando o índice da clínica Instituto Ortopédico Serra Azul desatualizado (pacientes novos não apareciam na busca até reindexação manual).

## Opções consideradas

1. **Adotar motor de busca dedicado com Laravel Scout + Meilisearch**
   - Oferece tolerância a erros de digitação (typo tolerance) e busca sem acentos de forma nativa.
   - Avaliada na prática entre 2023-05-16 e 2023-06-06 via PoC em produção/compose (`a08461f`, `0494bd3`, `8629f57`).
2. **Manter a busca diretamente no PostgreSQL (melhorando o filtro por nome quando necessário)**
   - Sem serviços adicionais para operar, manter sincronizados ou monitorar, e com consistência transacional imediata com os dados dos pacientes.

## Decisão

**Rejeitar** a adoção de **Laravel Scout + Meilisearch** após o encerramento da PoC de duas semanas e **reverter completamente** os três commits do experimento (`a9de541`, `307e564`, `c99efbb`), desligando o contêiner do Meilisearch em produção (2023-06-07) e mantendo a busca de pacientes diretamente no PostgreSQL.

A decisão baseou-se no custo operacional desproporcional em relação ao ganho real para a escala atual da Horalis: a maior clínica possuía cerca de 30 mil pacientes, volume em que a consulta no PostgreSQL dá conta e pode ser aprimorada no próprio banco (por exemplo, normalização/filtro por nome) sem adicionar um novo serviço stateful.

## Consequências

### Positivas

- Evitou introduzir permanentemente mais um serviço stateful na infraestrutura (sem sobrecarga de sincronização de índice, reindexação após falhas, backups, alertas e monitoramento adicional).
- Eliminou o risco operacional de inconsistência entre banco de dados e índice externo (como o ocorrido na clínica Serra Azul em 2023-05-24).
- Reduziu dependências no `composer.json` e na topologia do ambiente local e de produção.

### Negativas

- A busca por nome no painel permaneceu baseada em `ilike` no PostgreSQL (`app/Http/Controllers/PacienteController.php`), mantendo a limitação de não tolerar erros de digitação nem divergências de acentuação até que uma melhoria no próprio PostgreSQL (ex.: `unaccent` / `pg_trgm`) seja implementada.

## Evidências

- **Commits:**
  - `a08461f` (2023-05-16) — PoC com Laravel Scout no model `Paciente`, `composer.json` e `config/scout.php`.
  - `0494bd3` (2023-05-16) — inclusão do serviço Meilisearch no `docker-compose.yml` e `.env.example`.
  - `8629f57` (2023-05-18) — uso do Scout na busca de pacientes em `app/Http/Controllers/PacienteController.php`.
  - `a9de541` (2023-06-06) — revert de `8629f57` (busca de pacientes volta ao PostgreSQL).
  - `307e564` (2023-06-06) — revert de `0494bd3` (remoção do Meilisearch do compose).
  - `c99efbb` (2023-06-06) — revert de `a08461f` (remoção do Laravel Scout e `config/scout.php`).
- **Arquivos no repositório:**
  - `app/Http/Controllers/PacienteController.php`
  - `app/Models/Paciente.php`
  - `docker-compose.yml`
  - `config/scout.php` (criado em `a08461f` e removido em `c99efbb`)
- **Rastros:**
  - `contexto/slack/geral.md` (2023-05-09, 2023-05-18, 2023-05-24, 2023-06-06 e 2023-06-07) — proposta da PoC de duas semanas, incidente de índice desatualizado após reinício do Meilisearch, avaliação de custo-benefício (maior clínica ~30 mil pacientes), rejeição e desligamento do contêiner.
