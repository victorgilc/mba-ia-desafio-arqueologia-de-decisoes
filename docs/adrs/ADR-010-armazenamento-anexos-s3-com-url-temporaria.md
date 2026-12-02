# ADR-010: Armazenamento de anexos no Amazon S3 com URLs pré-assinadas temporárias

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:**
  - `depends on`: [ADR-009: Migração de infraestrutura da VPS única para serviços gerenciados na AWS com contêineres](ADR-009-migracao-infraestrutura-vps-para-aws.md)
  - `relates to`: [ADR-011: Centralização de sessões web e cache no Redis](ADR-011-sessoes-e-cache-centralizados-no-redis.md)

## Contexto

Desde junho de 2019 (`33e9bfb`), exames e documentos anexados a agendamentos pela recepção eram gravados no disco local do servidor (`storage/app/anexos`, disco `anexos` no `config/filesystems.php`) e baixados através do Laravel (`GET /anexos/{id}`).

Em 2021-08-09, Thiago Fonseca colocou no ar uma segunda instância da aplicação atrás do balanceador de carga na AWS. Na manhã de 2021-08-10, a Clínica Movimento reportou que "o anexo sumiu" (erro 404 intermitente ao abrir exames enviados naquele dia): o upload era gravado no disco local de uma instância e o download caía na outra. A segunda instância foi temporariamente retirada do balanceador até que o armazenamento de arquivos fosse externalizado.

## Opções consideradas

1. **Armazenamento de objetos no Amazon S3 (bucket privado) com download via URL pré-assinada temporária (`temporaryUrl`)**
   - Elimina dependência de disco local das instâncias web, aproveita a conta AWS já em uso e mantém arquivos privados com acesso temporário autenticado pela aplicação.
2. **Outras alternativas de armazenamento compartilhado (ex.: AWS EFS / NFS compartilhado, armazenamento em banco de dados ou proxy de streaming pelo Laravel)**
   - **Needs Input:** as fontes não registram avaliação nem discussão de alternativas ao S3 em 2021-08-10, tampouco a justificativa específica para a validade de **10 minutos** (`VALIDADE_MINUTOS = 10`) das URLs temporárias definida em `app/Anexos/ArmazenamentoAnexos.php`.

## Decisão

Mover o armazenamento de anexos de agendamentos do disco local para um **bucket privado no Amazon S3** (`league/flysystem-aws-s3-v3`, encapsulado em `App\Anexos\ArmazenamentoAnexos`), com as seguintes características:

- Bucket configurado em produção com bloqueio de acesso público, criptografia em repouso e role IAM restrita a operações `put`/`get` pela aplicação.
- Organização dos objetos por tenant e agendamento com UUID (`tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}`) e `ContentType` preservado no upload (`6ac7756`).
- Download via `GET /anexos/{id}` protegido por autenticação e escopo do tenant, redirecionando o navegador (`redirect()->away(...)`) para uma **URL pré-assinada temporária (`temporaryUrl`) válida por 10 minutos**, sem expor o bucket publicamente nem trafegar o binário pelo PHP-FPM no download.
- Migração dos ~41 mil anexos existentes do disco local para o S3 via comando temporário `anexos:migrar-para-s3` (executado em 2021-08-18 e removido em `d7a7363`, 2022-08-09).
- Emulação local de S3 no ambiente de desenvolvimento via `docker-compose.yml` (inicialmente MinIO em `72295a3`, substituído posteriormente por `adobe/s3mock` em `23ac85a` para auto-criação do bucket `horalis-anexos`).

## Consequências

### Positivas

- Permitiu reativar múltiplas instâncias da aplicação atrás do balanceador de carga sem erros 404 por arquivos presos em disco local (verificado em 2021-08-18).
- Anexos com dados clínicos sensíveis permanecem privados no bucket S3, acessíveis apenas por URLs assinadas de curta duração geradas após validação de login e tenant.
- Retira do PHP-FPM e do nginx da aplicação a carga de servir o streaming binário dos downloads de exames.

### Negativas

- Introduz dependência operacional do Amazon S3 (e necessidade de serviço S3 local no Docker Compose de desenvolvimento, incluindo diferenciação entre `AWS_ENDPOINT` interno e `AWS_PUBLIC_ENDPOINT` para gerar URLs acessíveis pelo navegador em dev).
- Durante a validade de 10 minutos, qualquer pessoa que receba a URL pré-assinada copiada pode baixar o arquivo sem nova validação de sessão.
- Exigiu janela de migração de ~41 mil arquivos legados e ajuste posterior na atualização para Flysystem 3 (`d83fcc2`, 2022-09-15).

## Evidências

- **Commits:**
  - `33e9bfb` (2019-06-07) — implementação original de anexos em disco local (`storage/app/anexos`).
  - `72295a3` (2021-08-10) — configuração do disco `s3`, pacote Flysystem S3 e serviço S3 local no `docker-compose.yml`.
  - `1eec607` (2021-08-11) — criação de `app/Anexos/ArmazenamentoAnexos.php` e alteração de `app/Http/Controllers/AnexoController.php` para URLs temporárias.
  - `220dd2e` (2021-08-12) — criação do comando `anexos:migrar-para-s3` (`app/Console/Commands/MigrarAnexosParaS3.php`, removido em `d7a7363`).
  - `6ac7756` (2021-08-24) — envio explícito do `ContentType` no upload ao S3.
- **Arquivos no repositório:**
  - `app/Anexos/ArmazenamentoAnexos.php`
  - `app/Http/Controllers/AnexoController.php`
  - `config/filesystems.php`
  - `docker-compose.yml`
  - `.env.example`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19) — relato do 404 intermitente com 2 instâncias, decisão pelo S3 privado + `temporaryUrl`, migração dos ~41 mil arquivos e remoção dos arquivos locais.
  - `docs/ARQUITETURA.md` (seção "Anexos") — registro do modelo anterior em disco local.
