# Horalis — Arqueologia de Decisões e Arquitetura Atual

Este repositório reúne a reconstrução histórica das decisões arquiteturais da **Horalis** (2019–2025) e o retrato verificado da arquitetura vigente no `HEAD`, produzidos a partir do código-fonte, do histórico completo do Git e dos rastros preservados em `docs/` e `contexto/`.

O objetivo desta documentação é fornecer **contexto confiável e auditável** tanto para engenheiros humanos quanto para agentes de IA que precisem evoluir o sistema sem confundir decisões antigas (já substituídas ou revertidas) com o estado atual.

---

## Ferramentas de IA utilizadas e papéis

| Ferramenta / Papel | Função no trabalho |
|---|---|
| **Google Antigravity (agente autônomo com modelo Gemini)** | Leitura sistemática dos arquivos em `contexto/`, `docs/` e do código-fonte em `HEAD`; mineração do histórico completo (`git log`, `git show`); cruzamento de commits, datas e rastros; redação estruturada das ADRs (MADR), do HLD e dos diagramas C4 em PlantUML; execução de scripts de validação de evidências e compilação PlantUML (`-checkonly`). |
| **Condução humana (autor da entrega)** | Definição de regras de não-inferência (perguntar antes de assumir preferências em aberto), definição das convenções de entrega (títulos em português mantendo termos de status/relações/`Needs Input` em inglês, estratégia de commit local na `main`, validação offline com `plantuml.jar`), revisão crítica das evidências e aprovação final antes do envio. |

---

## Como o trabalho foi organizado

A investigação e a produção dos artefatos seguiram uma ordem estrita orientada a evidências, evitando misturar suposições com fatos comprováveis:

1. **Leitura integral dos rastros históricos:** começando por `contexto/LEIA-ME.md` (para calibrar a confiabilidade das fontes), seguido de `docs/ARQUITETURA.md` (retrato de 2019), `docs/postmortems/2022-04-12-deploy-travado.md`, atas (`contexto/atas/`), e-mail da DPO (`contexto/emails/`) e histórico completo de `#arquitetura` e `#geral` (`contexto/slack/`).
2. **Mineração cronológica do Git:** inspeção dos mais de 160 commits desde abril de 2019 (`git log --reverse --stat`) e análise de diffs específicos (`git show`) para mapear quando cada decisão nasceu, foi alterada, substituída ou revertida.
3. **Inspeção completa do código em `HEAD`:** leitura de rotas (`routes/web.php`, `routes/api.php`), controllers, models, middlewares, jobs, comandos, eventos/listeners, migrations, arquivos de configuração (`config/*`), `.env.example`, `composer.json` e `docker-compose.yml` para garantir que HLD e C4 refletissem apenas o estado vigente.
4. **Triagem pela regra dos 3 Es (Estrutural, Evidente, Estável):** separação explícita entre decisões arquiteturais (15 ADRs em `docs/adrs/`) e candidatos descartados (formatador Pint, hotfix de fuso horário, calibração de timeout/backoff de jobs, upgrades rotineiros de versão, convenções de branch/deploy, refatoração interna `Disponibilidade`, experimento revertido com Laravel Scout + Meilisearch, features incrementais e ajustes de DX).
5. **Produção das ADRs e do índice (`docs/adrs/`):** redação em ordem cronológica estrita (`ADR-001` a `ADR-015`), marcação explícita de lacunas como `Needs Input`, registro formal da divergência sobre o motivo da unificação multi-tenancy (`ADR-013`) e construção do grafo Mermaid espelhando 1-para-1 os metadados.
6. **Produção do HLD (`docs/HLD.md`) e dos diagramas C4 (`docs/c4/`):** documentação técnica do estado atual linkando todas as ADRs vigentes e modelagem dos níveis C1, C2 e C3 em PlantUML (`!include <C4/...>`).
7. **Validação automatizada:** conferência via script de todos os hashes (`git cat-file -e`), todos os caminhos citados (`git log main --oneline -- <caminho>`), contagem/ordem/relações das ADRs, compilação real dos diagramas com `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` e conferência do `git diff` fora dos diretórios permitidos.

---

## Prompts utilizados / adaptados

### 1. Extração forense de decisões, lacunas (`Needs Input`) e divergências

```text
Analise todos os arquivos em contexto/, docs/ e o histórico completo do git (git log --reverse --stat) da Horalis (2019–2025).
Para cada decisão técnica encontrada:
1. Classifique segundo a regra dos 3 Es (Estrutural, Evidente, Estável) se pede ADR ou deve ir para a lista de candidatos descartados.
2. Para cada ADR válida, separe rigorosamente UMA decisão por arquivo, identifique a janela de datas (primeiro registro até último commit), os hashes de commit, os arquivos tocados e os rastros em contexto/ ou docs/.
3. Onde as fontes não responderem o "porquê" ou as "alternativas consideradas", NÃO infira nem complete por plausibilidade: marque explicitamente como `Needs Input` dizendo o que falta saber.
4. Onde houver contradição entre fontes sobre o motivo de uma decisão, registre a divergência, cite ambas as fontes e justifique qual prevalece.
5. Mapeie todas as relações (`supersedes`, `superseded by`, `amends`, `amended by`, `depends on`, `relates to`) garantindo simetria nos pares de substituição e emenda.
```

### 2. Retrato do estado atual (`HEAD`) para HLD e diagramas C4 sem contaminação do legado

```text
Inspecione diretamente o código no HEAD (routes/, app/, config/, database/migrations/, docker/, docker-compose.yml, .env.example e composer.json), tratando docs/ARQUITETURA.md (2019) apenas como referência histórica obsoleta.
1. Escreva docs/HLD.md cobrindo: objetivo técnico, arquitetura geral, componentes, fluxo de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos concretos observados no código atual.
2. Linke em cada escolha arquitetural a respectiva ADR vigente em docs/adrs/.
3. Gere docs/c4/horalis-c1.puml, horalis-c2.puml e horalis-c3.puml usando a biblioteca C4-PlantUML (!include <C4/...>), especificando a tecnologia/protocolo em todas as relações do C2 e removendo completamente componentes extintos (SMTP/Mailhog, Meilisearch, schema por clínica, disco local de anexos e VPS).
```

### 3. Auditoria automatizada de evidências e consistência

```text
Execute uma auditoria automatizada sobre docs/adrs/, docs/HLD.md e docs/c4/:
- Verifique com `git cat-file -e <hash>` que 100% dos hashes citados existem no repositório.
- Verifique com `git log main --oneline -- <caminho>` que 100% dos caminhos citados existem no HEAD ou no histórico da main.
- Confira que a numeração das ADRs vai de 001 sem buracos em ordem cronológica e que todas as relações declaradas nos metadados coincidem 1-para-1 com as setas do diagrama Mermaid em docs/adrs/README.md.
- Execute `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` e garanta código de saída 0.
```

---

## Erros concretos da IA identificados e corrigidos

Durante a condução do trabalho, foram detectados e corrigidos erros concretos confrontando os rascunhos da IA com o código e os rastros reais:

### 1. Inflação de ADRs com comportamento padrão de VPS (remoção de candidata de disco local)
- **Erro da IA:** Na primeira triagem cronológica do histórico, o levantamento listou 17 candidatas (estourando o teto de 16 ADRs) ao propor uma ADR separada para "Armazenamento de anexos em disco local (`storage/app/anexos`)" em `2019-06-07` (`33e9bfb`), tratando-a como decisão deliberada posteriormente substituída pelo S3.
- **Evidência que denunciou o erro:** A conferência em `contexto/atas/2019-04-02-kickoff-tecnico.md`, `contexto/slack/arquitetura.md` (2019) e `docs/ARQUITETURA.md` mostrou que nunca houve deliberação arquitetural ou comparação de alternativas para disco local em 2019 — gravar em `storage/app/anexos` era apenas o comportamento padrão de uma VPS única, assim como sessões em `storage/framework/sessions`. A decisão arquitetural real com trade-off ocorreu em `2021-08-10` ao migrar anexos para S3 com URLs pré-assinadas (`72295a3`, `1eec607`).
- **Correção feita:** A candidata de disco local foi removida como ADR independente e incorporada apenas como contexto histórico da `ADR-010`, reduzindo a lista inicial de 17 para 16 candidatas (posteriormente refinada para 15 ADRs após a revisão da PoC com Meilisearch).

### 2. Premissa incorreta sobre contrato da API v1 e sobre configuração de `TrustProxies` a partir de mensagens de commit
- **Erro da IA:** Ao analisar inicialmente apenas os títulos dos commits `09c6423` (*"feat(api): reagendamento pelo app"*) e `69b2887` (*"chore: configuração para rodar atrás do load balancer"*), a leitura superficial induzia a assumir a existência de uma rota dedicada de atualização/reagendamento na API v1 e que `TrustProxies` permanecia configurado com `protected $proxies = '*'` no `HEAD`.
- **Evidência que denunciou o erro:** A inspeção direta de `routes/api.php` e `app/Http/Controllers/Api/V1/AgendamentoController.php` mostrou que existem apenas 5 rotas na v1 e que o reagendamento é feito passando o parâmetro opcional `reagendar_de` no `POST /api/v1/agendamentos`. Já o comando `git log -p app/Http/Middleware/TrustProxies.php` revelou que o commit `40d1dc9` (upgrade para Laravel 10 em `2023-07-11`) sobrescreveu acidentalmente `protected $proxies = '*';` de volta para `protected $proxies;` (`null`).
- **Correção feita:** O contrato exato de `POST /api/v1/agendamentos` (com `reagendar_de`) foi documentado na seção de interfaces públicas do HLD, e a regressão de `TrustProxies` foi registrada explicitamente como risco alto na seção 10 de `docs/HLD.md` (sem alterar o código, respeitando as restrições).

### 3. Relações redundantes entre os mesmos pares de ADRs (inconsistência potencial com o grafo Mermaid)
- **Erro da IA:** No rascunho inicial de metadados de linkagem, o agente declarou simultaneamente `depends on` em uma ADR e `relates to` na ADR de destino para os mesmos pares (`ADR-008 -> ADR-007` e `ADR-013 -> ADR-012`), o que criaria relações duplas/ambíguas e divergência em relação à regra de uma seta coerente por par no diagrama Mermaid.
- **Evidência que denunciou o erro:** Revisão cruzada da tabela de metadados contra a lista de arestas do diagrama em `docs/adrs/README.md` antes da escrita final.
- **Correção feita:** Padronização para uma única relação canônica por par de ADRs (com bidirecionalidade estrita nos pares `supersedes`/`superseded by`, `amends`/`amended by` e `relates to`), garantindo paridade exata de 15 relações nos metadados e 15 setas no diagrama Mermaid.

### 4. Registro indevido de experimento (PoC) revertido como ADR `Rejected` (Laravel Scout + Meilisearch)
- **Erro da IA:** Na primeira versão da entrega, o teste de duas semanas com Laravel Scout e Meilisearch foi registrado como uma ADR com status `Rejected`, tratando uma PoC descartada e totalmente revertida como se fosse uma decisão arquitetural formal.
- **Evidência que denunciou o erro:** A releitura de `contexto/slack/geral.md` (2023-05-09 a 2023-06-07: *"ok, mas é teste. duas semanas e a gente decide"*) em conjunto com os três commits de reversão integral (`a9de541`, `307e564`, `c99efbb`) confirmou que o experimento não consolidou nenhuma mudança estável nem deixou vestígios no código atual, falhando no critério **Estável** da regra dos 3 Es.
- **Correção feita:** A ADR do experimento foi removida, a ADR do WhatsApp Cloud API foi renumerada para `ADR-015` (mantendo a numeração contínua `ADR-001` a `ADR-015` sem buracos), todos os links cruzados (`ADR-006`, `docs/adrs/README.md` e `docs/HLD.md`) foram atualizados e o episódio foi transferido para a tabela de candidatos descartados em `docs/adrs/README.md`.

---

## Mapa da entrega e ordem sugerida de leitura

Para entender a Horalis do estado atual para o histórico de decisões (ou para contextualizar um novo desenvolvedor ou agente de IA), recomenda-se a seguinte ordem de leitura:

1. **[`docs/HLD.md`](docs/HLD.md)** — Retrato técnico completo da arquitetura vigente no `HEAD` (objetivo, contêineres, componentes, fluxos, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos).
2. **Diagramas C4 do estado atual em [`docs/c4/`](docs/c4/):**
   - [`docs/c4/horalis-c1.puml`](docs/c4/horalis-c1.puml) — Nível 1: Contexto do sistema (pessoas e sistemas externos vigentes).
   - [`docs/c4/horalis-c2.puml`](docs/c4/horalis-c2.puml) — Nível 2: Contêineres vigentes e protocolos/tecnologias de cada comunicação.
   - [`docs/c4/horalis-c3.puml`](docs/c4/horalis-c3.puml) — Nível 3: Componentes internos da aplicação Laravel.
3. **[`docs/adrs/README.md`](docs/adrs/README.md)** — Porta de entrada das decisões arquiteturais: linha do tempo completa (`ADR-001` a `ADR-015`), grafo Mermaid de relações e tabela de candidatos descartados pela regra dos 3 Es.
4. **ADRs individuais em `docs/adrs/ADR-001-...md` a `ADR-015-...md`** — Histórico detalhado de cada decisão arquitetural, alternativas consideradas, consequências, evidências verificáveis (hashes, arquivos e rastros), marcações de `Needs Input` e registro de divergências entre fontes.
