# Rory Systems — monorepo

Site e serviços da Rory Systems (rorysystems.com). Repositório **público**.
Visão geral completa no `README.md`.

## Estrutura
- `apps/landing/` — site estático (HTML/CSS/JS puros, sem build). `index.html`, `style.css`, `script.js`; subpáginas `avaliar/` e `links/`. Deploy via `.github/workflows/deploy-landing.yml`.
- `apps/contact-worker/` — Cloudflare Worker do formulário de contato (SMTP Brevo).
- `apps/review-worker/` — Cloudflare Worker das avaliações (D1).
- `.githooks/pre-commit` — bloqueia commit com credencial. Ativar: `git config core.hooksPath .githooks`.

## Fluxo de git
Branch `feat/...` ou `fix/...` a partir de `master`, depois merge em `master`.

## Como testar a landing
Abrir `apps/landing/index.html` num servidor estático qualquer (ex.: `npx serve apps/landing`).

## Pegadinhas
- **Reduced motion**: o bloco `@media (prefers-reduced-motion: reduce)` no fim do `style.css` zera todas as animações. Qualquer elemento que nasce invisível e depende de animação pra aparecer (ex.: `.bm-node`, `.bm-edge` do hero) precisa de um estado final explícito ali, senão some.
- Neste PC (Windows 11) os "Efeitos de animação" estão desligados → o navegador reporta reduced motion e as animações do site não rodam. Não é bug do site.
- Subpastas de clientes (ex.: `/oficina_dos_guri/`) não ficam aqui: o `deploy-landing.yml` baixa o repo de cada uma na hora do build. Pra tirar uma do ar, remova a etapa dela do workflow. `/pizzaria-tertulia/` foi desativado em 31/10/2026 (o repo `bryanrory/tertulia-pizzaria-landing` continua existindo).
