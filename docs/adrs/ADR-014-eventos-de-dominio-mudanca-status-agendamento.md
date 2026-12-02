# ADR-014: Desacoplamento de mudanças de status de agendamento via evento de domínio e listeners

- **Status:** Accepted
- **Data:** 2022-10-04
- **Decisores:** Marcos Teixeira — **Needs Input:** confirmar se Rafael Lima ou outros membros participaram da decisão
- **Relações:** Nenhuma relação formal registrada com outras ADRs.

## Contexto

Até outubro de 2022, alterações de status de um agendamento (confirmar, cancelar, marcar falta ou realização) eram gravadas diretamente pelos controllers web (`App\Http\Controllers\AgendamentoController`) e da API (`App\Http\Controllers\Api\V1\AgendamentoController`), sem ponto centralizado para disparar efeitos colaterais decorrentes da transição de estado.

Nos commits `8aad4ed` (2022-10-04) e `9c5c3ab` (2022-10-06), foi introduzido o método `Agendamento::alterarStatus()` disparando o evento `App\Events\AgendamentoStatusAlterado`, inicialmente consumido pelo listener síncrono `App\Listeners\RegistrarMudancaDeStatus` (log de auditoria). Mais de um ano depois, em `3f24942` (2023-11-14), o mesmo evento passou a ser usado para plugar um segundo listener síncrono: `App\Listeners\AvisarListaEspera` (que identifica e marca entradas da lista de espera quando um agendamento é cancelado).

- **Needs Input:** nenhum arquivo em `contexto/` ou `docs/` menciona a criação de `AgendamentoStatusAlterado` nem explica a motivação arquitetural de adotar eventos/listeners do Laravel nesse ponto (por exemplo, se já havia planejamento para futuros consumidores como a lista de espera ou necessidade regulatória/auditoria de mudanças de status).

## Opções consideradas

- **Needs Input:** as fontes não registram alternativas avaliadas — por exemplo:
  - Encapsular a transição e seus efeitos colaterais em um serviço de aplicação com chamadas diretas;
  - Usar Eloquent Model Observers (`AgendamentoObserver`);
  - Processar listeners de forma assíncrona (`ShouldQueue`) via Redis em vez de execução síncrona na mesma requisição HTTP.

## Decisão

Centralizar todas as transições de status de agendamento no método **`Agendamento::alterarStatus(string $status)`**, que persiste o novo status (quando diferente do anterior) e dispara o evento de domínio **`App\Events\AgendamentoStatusAlterado`** carregando o agendamento e o status anterior.

Os consumidores são registrados explicitamente em `App\Providers\EventServiceProvider::$listen` (`shouldDiscoverEvents()` desabilitado) e executados de forma síncrona:
1. `App\Listeners\RegistrarMudancaDeStatus` — registra em log estruturado (`Log::info`) o `agendamento_id`, `tenant_id`, status anterior, novo status e `usuario_id`.
2. `App\Listeners\AvisarListaEspera` — ao detectar transição para `cancelado`, consulta `lista_espera` para a data e profissional liberados, marca `avisado_em` e registra o aviso em log.

## Consequências

### Positivas

- Desacopla o fluxo de alteração de status (compartilhado entre painel web e API v1) de efeitos colaterais transversais: em novembro de 2023 (`3f24942`), a integração com a lista de espera foi adicionada apenas registrando um novo listener sem alterar controllers nem `Agendamento::alterarStatus()`.
- Garante consistência comportamental: tanto cancelamentos pelo painel quanto cancelamentos/reagendamentos via API v1 disparam automaticamente auditoria e verificação da lista de espera.

### Negativas

- Como os listeners não implementam `ShouldQueue`, são executados de forma síncrona na requisição HTTP: crescimento do número de listeners ou introdução de chamadas de rede dentro deles (por exemplo, se `AvisarListaEspera` passar a enviar WhatsApp/SMS diretamente no futuro) aumentará a latência e o risco de falha da alteração de status.
- O desacoplamento implícito via `EventServiceProvider` exige disciplina para que nenhuma parte do código altere `$agendamento->status` diretamente via `update()`/`save()` pulando `alterarStatus()`.
- **Needs Input:** `AvisarListaEspera` atualmente apenas atualiza `avisado_em` e escreve em `Log::info` (sem enviar mensagem real ao paciente); as fontes não esclarecem se isso é temporário ou se o aviso ao paciente é feito manualmente pela recepção a partir da tela `/lista-espera`.

## Evidências

- **Commits:**
  - `8aad4ed` (2022-10-04) — criação de `app/Events/AgendamentoStatusAlterado.php`, adição de `Agendamento::alterarStatus()` e uso nos controllers web e API.
  - `9c5c3ab` (2022-10-06) — criação de `app/Listeners/RegistrarMudancaDeStatus.php` e registro em `app/Providers/EventServiceProvider.php`.
  - `3f24942` (2023-11-14) — criação de `app/Listeners/AvisarListaEspera.php` e registro no mesmo evento em `app/Providers/EventServiceProvider.php`.
- **Arquivos no repositório:**
  - `app/Events/AgendamentoStatusAlterado.php`
  - `app/Listeners/RegistrarMudancaDeStatus.php`
  - `app/Listeners/AvisarListaEspera.php`
  - `app/Providers/EventServiceProvider.php`
  - `app/Models/Agendamento.php`
- **Rastros:**
  - Nenhum rastro em `contexto/` ou `docs/` aborda esta decisão (**Needs Input**).
