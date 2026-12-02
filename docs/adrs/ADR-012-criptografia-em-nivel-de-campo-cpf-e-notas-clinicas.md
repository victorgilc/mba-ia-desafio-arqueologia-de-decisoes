# ADR-012: Criptografia em nível de campo para CPF e notas clínicas com busca via HMAC-SHA256

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), sob orientação de Paula Mendes (DPO externa)
- **Relações:** Nenhuma relação de saída formal (esta ADR é pré-requisito referenciado por `depends on` na [ADR-013](ADR-013-multi-tenancy-schema-unico-com-tenant-id.md)).

## Contexto

Após o incidente de deploy de 2022-04-12 (`docs/postmortems/2022-04-12-deploy-travado.md`), a equipe passou a avaliar abandonar o isolamento por schema PostgreSQL por clínica e unificar os dados de todas as clínicas em uma única estrutura de tabelas. Antes de tomar a decisão arquitetural sobre multi-tenancy, Rafael Lima e Helena Duarte consultaram a Encarregada de Dados (DPO externa, Paula Mendes) sobre os impactos frente à LGPD.

Em e-mail de 2022-05-03 (`contexto/emails/2022-05-03-dpo-criptografia.md`), a DPO esclareceu que a unificação não é proibida pela LGPD, mas remove a proteção adicional que o isolamento por schema fornecia "de graça". Para mitigar o risco de exposição de dados pessoais e dados sensíveis de saúde em caso de acesso direto ao banco ou de consulta mal escrita entre clínicas, ela estabeleceu como **condição prévia obrigatória** antes de qualquer unificação: criptografar `cpf` e `notas_clinicas` na camada da aplicação e viabilizar a busca por CPF por meio de um hash com chave secreta separada do banco.

Em 2022-05-04, Rafael Lima aceitou formalmente a recomendação e acionou a equipe para implementar a criptografia antes da reunião de multi-tenancy de 2022-05-20.

## Opções consideradas

1. **Confiar apenas na criptografia em repouso do AWS RDS (criptografia de disco)**
   - Rejeitada pela DPO: protege apenas contra furto físico de disco ou cópia não autorizada de backup, não protegendo contra consultas SQL, acesso direto ao banco ou vazamento lógico entre clínicas pela aplicação.
2. **Criptografar `cpf` na aplicação sem índice derivado (blind index)**
   - Descartada porque o texto cifrado não é pesquisável diretamente em SQL, quebrando o fluxo rotineiro da recepção de buscar pacientes por CPF.
3. **Criptografia em nível de campo pela aplicação (`encrypted` cast do Laravel) + blind index `cpf_hash` (HMAC-SHA256 com chave dedicada)**
   - Escolhida por atender integralmente às exigências da DPO: dados gravados cifrados na aplicação, busca por CPF preservada via hash determinístico com chave fora do banco (`CPF_HASH_KEY`), e conversão dos dados legados antes da unificação dos schemas.

## Decisão

Implementar **criptografia em nível de campo na camada da aplicação** para dados sensíveis e identificadores críticos, com **blind index HMAC-SHA256** para busca exata por CPF:

- **Criptografia de campos:** uso do cast `encrypted` do Laravel (`AES-256-CBC` com `APP_KEY`, conforme `config/app.php`) nos atributos `Paciente.cpf` (com alteração da coluna `pacientes.cpf` de `varchar(14)` para `text`) e `Agendamento.notas_clinicas`.
- **Busca por CPF (`cpf_hash`):** adição da coluna indexada `pacientes.cpf_hash` (`varchar(64)`), preenchida automaticamente no evento `saving` do model `Paciente` por `App\Criptografia\HashCpf::gerar()` utilizando `hash_hmac('sha256', $digitos, config('app.cpf_hash_key'))`, com chave própria (`CPF_HASH_KEY`) separada do banco e distinta da `APP_KEY`.
- **Conversão prévia de legado:** criação do comando idempotente `php artisan pacientes:criptografar` (`App\Console\Commands\CriptografarDadosPacientes`) para cifrar registros existentes em todos os schemas antes da unificação do banco.
- **Proteção na serialização:** inclusão de `cpf` e `cpf_hash` em `Paciente::$hidden`.

## Consequências

### Positivas

- Dados sensíveis de saúde (`notas_clinicas`) e CPF passam a ser armazenados cifrados no PostgreSQL, ilegíveis a consultas diretas no banco ou dumps sem acesso às chaves da aplicação (`APP_KEY`).
- A busca de pacientes por CPF na recepção (`GET /pacientes/busca`) e a validação de unicidade de CPF por clínica continuam rápidas e indexadas usando `cpf_hash`.
- Viabilizou com respaldo formal da DPO a posterior unificação para schema único ([ADR-013](ADR-013-multi-tenancy-schema-unico-com-tenant-id.md)), mantendo a atualização do RIPD prevista.

### Negativas

- Impossibilita buscas parciais, ordenação ou filtros por intervalo diretamente no banco sobre `cpf` e `notas_clinicas` (apenas igualdade exata via `cpf_hash` para CPF).
- Introduz dependência crítica de gestão e rotação segura de duas chaves fora do banco (`APP_KEY` e `CPF_HASH_KEY`): perda de `APP_KEY` torna `cpf` e `notas_clinicas` irrecuperáveis; mudança de `CPF_HASH_KEY` sem reprocessamento quebra buscas e detecção de duplicidade de CPF.
- Sobrecarga computacional na aplicação ao criptografar/descriptografar campos em cada leitura/escrita e necessidade de migração prévia dos registros legados.

## Evidências

- **Commits:**
  - `1be1d22` (2022-05-10) — casts `encrypted` em `Paciente.cpf` e `Agendamento.notas_clinicas`, e alteração da coluna `cpf` para `text`.
  - `98ff77d` (2022-05-12) — criação de `app/Criptografia/HashCpf.php`, coluna `cpf_hash`, `config('app.cpf_hash_key')` e busca por CPF em `PacienteController.php`.
  - `1896d92` (2022-05-17) — criação do comando `pacientes:criptografar` (`app/Console/Commands/CriptografarDadosPacientes.php`).
  - `0b019de` (2022-05-24) — testes automatizados de criptografia e busca por CPF (`tests/Feature/CriptografiaTest.php`, `tests/Unit/HashCpfTest.php`).
- **Arquivos no repositório:**
  - `app/Criptografia/HashCpf.php`
  - `app/Models/Paciente.php`
  - `app/Models/Agendamento.php`
  - `app/Console/Commands/CriptografarDadosPacientes.php`
  - `config/app.php`
  - `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`
  - `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
- **Rastros:**
  - `contexto/emails/2022-05-03-dpo-criptografia.md` — parecer formal da DPO Paula Mendes (2022-05-03) e aceite/encaminhamento por Rafael Lima (2022-05-04).
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração") — confirmação de que a unificação só começaria após a criptografia e conversão estarem concluídas.
