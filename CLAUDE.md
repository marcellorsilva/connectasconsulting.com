# Site da Connectas — instruções para o Claude

Site institucional da Connectas (connectasconsulting.com), em inglês e português.

## Como funciona
- Este repositório guarda o site **já pronto** (HTML estático gerado pelo Astro). Não há código-fonte do Astro aqui: as alterações são feitas direto nos arquivos `.html` e no `site.css`.
- Inglês fica na raiz (`index.html`, `solutions/…`, `about.html`…). Português fica em `pt.html` e na pasta `pt/` (`pt/solucoes/…`, `pt/tecnologia.html`…).
- O site é publicado a partir do branch `main` (há `CNAME` e `vercel.json` com `cleanUrls`). Um push no `main` coloca a alteração no ar em 1–2 minutos.
- Estilos e cores ficam em `site.css` (variáveis em `:root`: `--ink`, `--accent`, `--serif` Fraunces, `--sans` Manrope…).

## Como trabalhar
- Responda em português.
- O Marcello costuma estar no celular: publique as alterações direto (commit + push no `main`), sem pedir que ele faça algo no computador.
- Faça cada alteração nas duas versões (EN e PT), a menos que ele diga o contrário.
- Antes de editar, faça `git pull` — ele também publica por outros caminhos.
- Se algo for gerado de novo a partir de outra cópia do projeto, as alterações feitas aqui podem ser sobrescritas; avise quando isso parecer estar acontecendo.

## Decisões já tomadas (não desfazer sem pedido)
- **Prévia do link** (WhatsApp, redes): `og:image` = `/brand/connectas-og.png` (só o símbolo, 600×600). O título da prévia continua com "Connectas".
- **Ícone da aba do navegador**: só o símbolo — `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`.
- **Abertura em PT**: o título alterna "os Estados Unidos", "Brasil", "Guiana" (sem artigo em Brasil e Guiana).
- **Página Relocation** (EN e PT): foto do Brasil (ponte Octávio Frias de Oliveira, São Paulo) na entrada, não a da Guiana.
- **Formulários de contato**: sem a opção "Relocation & property platform (white label)" / "Plataforma de realocação e imóveis (white label)".
- **Banner "Integrated websites, systems & apps"** depois da abertura: foi testado e removido a pedido. Não recolocar nesse formato.

## CONNECTAS Intelligent Experience Standard v2.0 (mandatory)

This repository is a CONNECTAS product. The **CONNECTAS Intelligent Experience Standard v2.0** (approved by Marcello Silva, effective 2026-12-17; spec: marcellorsilva/connectas-console#4) applies to every change. Before planning, building, auditing or releasing anything, read the canonical standard (`padroes/CONNECTAS_Intelligent_Experience_Standard_v2.0.md` in the CONNECTAS project files; it is deliberately not copied here because this repository is public and served as the website) and load the `connectas-intelligent-experience` skill when it is available.

- Four mandatory architectural pillars, evaluated for every change: **Intelligent Website**, **Intelligent Web System**, **Native Mobile Experience** (purpose-built native screens per role, not a generic WebView of the web UI), **AI-Powered Operations** (typed, authorised server-side Action Engine shared by web, mobile and AI). Build only what the approved scope covers; record phases and justified exceptions. AI-ready does not mean AI enabled.
- Every meaningful number, status, amount, chart segment and alert opens the exact authorised source records, and they reconcile. Shared business logic; no duplicated rules; no model with unrestricted database access.
- Lean, role-specific, accessible interfaces in the client's own design system (never another client's brand or data), restrained Apple-inspired motion with reduced-motion support, prototype first for significant new screens, root-cause fixes in shared components.
- Every PR states the standard version and applies the Definition of Done in the canonical standard (Part III): PASS, FAIL, NOT APPLICABLE or NOT VERIFIED per gate, with real test results. No merge, deployment or store submission without Marcello's approval.

Precedence: security and permission rules, then this project's approved client business rules, then framework instructions in this file, then the standard. Secrets never go into chat, commits, docs or screenshots.


Status in this repository: inherited v2.0 on 2026-12-17. Four-pillar applicability, gaps and phases are tracked in the CONNECTAS product inventory (`padroes/CONNECTAS_v2_inventario_e_plano.md` in the CONNECTAS project files); the detailed gap analysis for this repository has not been done yet.
