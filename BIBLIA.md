# 📖 BÍBLIA CANÔNICA — converse-com-maria-site

> Atualizada em 2026-07-16 (audit + missão #22). Ler ANTES de mexer em qualquer coisa.

---

# 1. ⚠️⚠️⚠️ RELAÇÃO COM O PROJETO MARIA — LEIA PRIMEIRO ⚠️⚠️⚠️

```
███████████████████████████████████████████████████████████████
█                                                             █
█   ESTE REPO É O SITE MARKETING SEPARADO (opção "b").        █
█                                                             █
█   NÃO é o APP. NÃO é o PAINEL. NÃO compartilha código,      █
█   Firebase, Firestore, auth ou banco com proj_maria.        █
█                                                             █
█   É 1 (uma) página HTML estática, sem backend, sem form,    █
█   sem cookie, sem login — só a arte + botão Google Play.    █
█                                                             █
███████████████████████████████████████████████████████████████
```

**Como foi determinado (audit 2026-07-16):**
- Repo contém só `index.html` + imagens. Zero `.env`, zero `package.json`, zero import de proj_maria.
- O HTML não faz nenhum `fetch`/XHR/form-post. Únicas URLs externas: link da Play Store (`com.conversemaria.app`) e og:image do próprio domínio.
- A REGRA DE OURO do Maria (APP ≠ PAINEL, nunca magic-link) **não é acionada por este repo** — não há auth aqui pra misturar.

**MAS ATENÇÃO — o HOSTING é compartilhado:** o mesmo Hostinger que serve esta página também serve `enviar-denuncia.php` (fonte canônica em `proj_maria/frontend/www/enviar-denuncia.php`), usado pelo APP. Esse PHP pertence ao escopo do proj_maria. Se for mexer nele, consulte a BIBLIA do proj_maria primeiro.

---

# 2. Overview

- **O que é:** landing de 1 tela em `https://www.conversecommaria.com.br` — arte da Maria (JPG) + hotspot clicável "Google Play" + hotspot "App Store (em breve)" + partículas douradas em canvas.
- **Objetivo:** converter visita em install do app `com.conversemaria.app` na Play Store.
- **Dono:** JOs (kennrick69). Repo público: `https://github.com/kennrick69/converse-com-maria-site`.

# 3. Stack + Arquitetura

- HTML + CSS + JS vanilla inline, **arquivo único** (`index.html`, ~10 KB no repo).
- Sem build, sem framework, sem dependência externa (nem Google Fonts — a versão antiga usava, a atual não).
- **Produção (Hostinger):** o `index.html` publicado tem a arte **inlined em base64** (~400 KB) — por isso `arte-maria.jpg` nem existia em prod. Atrás de Cloudflare (beacon injetado pelo proxy, não está no repo).
- **Espelho (GitHub Pages):** `https://kennrick69.github.io/converse-com-maria-site/` — serve o que está no branch `main`. Tem `<link rel="canonical">` apontando pro domínio real pra não competir no Google.

# 4. Estrutura de pastas

| Item | O que é |
|---|---|
| `index.html` | A página inteira (única coisa que importa) |
| `arte-maria.jpg` | Arte oficial 941×1672 referenciada pelo HTML (e og:image) |
| `arte-maria.png` | Fonte 2 MB da arte — **gitignored**, não publicar |
| `assets/` | Ícones/personagens da landing ANTIGA (versão longa) — não usados pela página atual |
| `site-conversecommaria.zip` | Snapshot da versão antiga — gitignored |
| `BIBLIA.md` | Este arquivo |

# 5. Auth flows

**NÃO EXISTE AUTH NESTE PROJETO.** Nenhum login, nenhuma sessão, nenhum cookie. Qualquer PR que introduza auth aqui está errado por definição — auth do ecossistema Maria vive no proj_maria (Firebase pro APP, senha própria pro PAINEL). NUNCA trazer magic-link do LocaCar (regra de ouro herdada).

# 6. Dados

**NÃO EXISTE BANCO.** A página não coleta nada. Leads do ecossistema Maria são coletados pelo backend Railway do proj_maria (`POST /api/lead` → Firestore `leads`), não por este site (a landing antiga com formulário foi substituída pela arte em 2026-06-06).

# 7. Endpoints

Nenhum endpoint próprio. No MESMO host Hostinger vive `enviar-denuncia.php` (escopo proj_maria):
- `POST /enviar-denuncia.php` — recebe denúncia do APP e envia email HTML pra `contato@conversecommaria.com.br`.
- Hardening 2026-07-16 (fonte em proj_maria): inputs escapados com `htmlspecialchars` + caps de tamanho + rate limit 8/min por IP. **Deploy é manual via hPanel — ver §11.**

# 8. Fluxos E2E

1. Visitante → `conversecommaria.com.br` → vê arte → clica hotspot Google Play → Play Store do app.
2. Clique em "App Store" → toast "Em breve na App Store" (não navega).
3. Compartilhamento WhatsApp/Facebook → og:image `arte-maria.jpg` (⚠️ ver pendência §11).

# 9. Design System

- Fundo verde-escuro `#0a1712` (html, body, .page e fallback da img — nunca flash branco).
- Dourado `#ffd700` (favicon SVG, glow dos hotspots, partículas).
- Toast: fundo `rgba(15,28,22,.96)`, texto `#f5e8c8`, borda dourada, fonte Crimson Text/Georgia serif.
- Hotspots posicionados em **% da imagem** (responsivo, acompanham a arte em qualquer largura).
- `prefers-reduced-motion` respeitado (desliga pulse, shine e partículas).
- Arte máx `min(480px, 100vw)` de largura e `94vh` de altura.

# 10. Deploy + Rollback

- **Hostinger (produção real):** upload MANUAL via hPanel File Manager. Não há CI/CD. O arquivo publicado é uma variação do `index.html` com a arte inlined em base64. Rollback = re-upload do arquivo anterior.
- **GitHub Pages (espelho):** auto-publica o branch `main` em 1-2 min após push. Rollback = `git revert` + push.
- **Cloudflare:** proxy na frente do Hostinger (cache + beacon). Purge de cache via painel CF se mudança não aparecer.

# 11. Pendências / TODO (audit 2026-07-16)

- [ ] **P2 — og:image 404 em prod:** `https://www.conversecommaria.com.br/arte-maria.jpg` retorna 404 (a arte está inlined no HTML, o arquivo solto nunca subiu). Preview de link no WhatsApp/Facebook fica SEM imagem. **Fix: JOs sobe `arte-maria.jpg` na raiz do Hostinger via hPanel.**
- [ ] **P1 — re-upload do `enviar-denuncia.php` hardened:** a versão LIVE no Hostinger ainda é a vulnerável (XSS-em-email + sem rate limit — mesma classe corrigida hoje no Railway `/api/denunciar`). Fonte já corrigida em `proj_maria/frontend/www/enviar-denuncia.php`. **Fix: JOs re-envia o arquivo via hPanel.** (Não deployei porque não há credencial FTP/hPanel no ambiente.)
- [ ] **P3 — non-www sem redirect:** `https://conversecommaria.com.br` responde 200 direto em vez de 301 pra `www.` (duplicate content leve). Ajustar redirect no hPanel ou regra Cloudflare.
- [ ] (resolvido 2026-07-16) ~~Repo desatualizado vs prod~~ — `main` agora tem a versão atual + canonical + arte.
- [ ] (resolvido 2026-07-16) ~~GitHub Pages servindo landing antiga~~ — atualizado via push.

## O que o audit NÃO achou (verificado)

- Sem secrets/keys/tokens no repo (nas duas versões do HTML).
- Sem XSS possível na página (nenhum input do usuário é processado).
- Link externo com `rel="noopener"` ✅. `http→https` 301 ✅.
- Nenhum dos 4 padrões P0 do dia (endpoint confiando em input privilegiado, reset expondo link, código hardcoded, cross-tenant) — não há superfície pra eles aqui.
