# ADR-001: Monólito em PHP/Laravel com renderização server-side em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO)
- **Relações:**
  - `relates to`: [ADR-009: Migração de infraestrutura da VPS única para serviços gerenciados na AWS com contêineres](ADR-009-migracao-infraestrutura-vps-para-aws.md)

## Contexto

No início de abril de 2019, a Horalis precisava construir um MVP funcional de agendamento para três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar), abrangendo agenda por profissional, cadastro de pacientes, marcação/remarcação/cancelamento pela recepção, lembretes por e-mail e relatório mensal simples.

O prazo combinado com as parceiras era de **três meses** (produção no início de julho de 2019), considerado inegociável porque a primeira mensalidade começaria a contar em julho. O time de engenharia era composto apenas por duas pessoas (Rafael Lima e Juliana Prado), ambas com domínio prévio de PHP e Laravel, e as telas do MVP consistiam em formulários e listagens sem necessidade de interface altamente dinâmica.

Quanto ao banco de dados, o PostgreSQL também passou a compor a stack inicial, mas as fontes registram apenas que "o Rafael já deixou configurado", sem detalhar justificativa técnica ou alternativas de SGBD avaliadas (**Needs Input**: confirmar por que o PostgreSQL foi escolhido em vez de outros bancos relacionais, como MySQL/MariaDB, e quais critérios motivaram a escolha).

## Opções consideradas

1. **Monólito em PHP com Laravel e templates server-side em Blade (sem front-end separado)**
   - Aproveita a experiência existente do time em PHP/Laravel.
   - Mantém um único projeto, um único deploy e evita build de JavaScript separado.
2. **Back-end em Node.js com SPA em React**
   - Permitiria uma interface mais dinâmica e front-end desacoplado.
   - Exigiria curva de aprendizado em tecnologias nas quais o time não tinha experiência real e a manutenção paralela de dois projetos (API + front-end) dentro de um prazo de três meses.

## Decisão

Adotar um **monólito em PHP com Laravel** (inicialmente Laravel 5.8, posteriormente atualizado até Laravel 10 e PHP 8.2) com telas renderizadas no servidor via **Blade** e CSS estático simples (`public/css/painel.css`), removendo o skeleton de front-end JavaScript/Vue e o build de assets do repositório.

A alternativa de back-end em Node.js com SPA em React foi descartada por incompatibilidade com a experiência do time e com o prazo inegociável de três meses do MVP. A ata registrou que a separação de front-end poderia ser revisitada no futuro caso houvesse aplicativo móvel ou interface mais rica — embora, mesmo após a criação da API do app em 2021, o painel da recepção tenha permanecido em Blade dentro do mesmo monólito.

## Consequências

### Positivas

- Entrega do MVP dentro do prazo de três meses (no ar em 2019-07-01 para as três clínicas parceiras).
- Baixa complexidade operacional e cognitiva para um time pequeno, mantendo um único repositório e ciclo de deploy.
- Ausência de pipeline de build de front-end (`package.json`, `webpack.mix.js` e assets JS/Vue foram removidos logo no início).

### Negativas

- Interatividade do painel da recepção limitada a requisições HTTP tradicionais (formulários e recarregamento de páginas Blade).
- Evolução futura de clientes ricos (como o app mobile do paciente em 2021) exigiu expor posteriormente uma API HTTP dedicada dentro do monólito.
- **Needs Input:** não há registro nas fontes sobre eventuais limitações de produtividade ou de experiência do usuário enfrentadas pela equipe com Blade à medida que o painel cresceu até 2025.

## Evidências

- **Commits:**
  - `c5c258b` (2019-04-01) — projeto inicial em Laravel 5.8.
  - `92b00f0` (2019-04-01) — remoção do skeleton de front-end (`package.json`, `webpack.mix.js`, Vue/JS) adotando Blade puro.
  - `5a498bb` (2019-04-04) — criação do layout base do painel em Blade (`resources/views/layouts/painel.blade.php` e `public/css/painel.css`).
  - `40d1dc9` (2023-07-11) — atualização do monólito para Laravel 10 e PHP 8.2, mantendo a arquitetura monolítica com Blade.
- **Arquivos no repositório:**
  - `composer.json`
  - `routes/web.php`
  - `resources/views/layouts/painel.blade.php`
  - `public/css/painel.css`
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2) — decisão, prazo do MVP, justificativa e alternativa Node + React descartada.
  - `docs/ARQUITETURA.md` (seção "Visão geral") — registro do monólito Laravel com Blade sem build de JS.
  - `contexto/slack/arquitetura.md` (2019-07-01) — confirmação do lançamento do MVP no prazo.
