---
name: new-app
description: Cria, valida e publica um novo web app utilitário mobile (PWA offline para iOS) dentro do repositório NicoTxt/apps, registrando-o automaticamente no Hub e no GitHub Pages.
---
# Criar Novo App Utilitário em `NicoTxt/apps`

Use esta skill sempre que o usuário pedir uma nova utilidade / ferramenta / web app neste repositório (ex.: marcador de truco, cronômetro, sorteador, conversor, etc.).

## 1. Planejamento Rápido (Zero Bloat)
- Defina um `<slug>` curto em `kebab-case` (ex.: `truco`, `sorteador`, `racha-conta`).
- Liste apenas os controles realmente úteis no uso real pelo celular — sem recursos inúteis ou menus desnecessários.
- Toda a interface deve ser em **pt-BR**, pensada primeiro para uso com uma mão no iPhone (`390x844`).

## 2. Estrutura Obrigatória em `<slug>/`
Crie os seguintes arquivos na pasta `<slug>/` na raiz da branch `main`:

1. **`<slug>/index.html`** — App autocontido (HTML + Vanilla CSS + Vanilla JS):
   - Meta tags iOS PWA completas (`viewport-fit=cover`, `apple-mobile-web-app-capable`, `black-translucent`, `apple-touch-icon`, `manifest.webmanifest`).
   - Inputs com `font-size: 17px` (evita zoom no Safari iOS).
   - `env(safe-area-inset-*)` nas margens da tela.
   - `user-select: none` nos botões/rótulos e `user-select: text` nos campos digitáveis.
   - Estado salvo em `localStorage` com chave prefixada por `<slug>_` (ex.: `<slug>_state_v1`).
   - Registro do Service Worker `./sw.js`.
   - Use `led-scroller/index.html` como referência visual de acabamento e tokens CSS.

2. **`<slug>/manifest.webmanifest`**:
   - `start_url: "./"`, `scope: "./"`, `display: "standalone"`, ícones `./icons/icon-192.png` e `./icons/icon-512.png`.

3. **`<slug>/sw.js`**:
   - `CACHE_NAME = '<slug>-v1'`.
   - No evento `activate`, apague **somente** caches antigos que comecem com `'<slug>-'` (nunca remova caches de outros apps nem do Hub!).
   - Estratégia **network-first** para HTML (atualizações imediatas online) com fallback para cache offline.

4. **`<slug>/icons/`** — Gere 3 PNGs **opacos** (via Python + Pillow):
   - `apple-touch-icon.png` (`180x180`)
   - `icon-192.png` (`192x192`)
   - `icon-512.png` (`512x512`)

## 3. Registrar no Hub e Documentação
1. Adicione uma entrada em `apps.json`:
   ```json
   {
     "slug": "<slug>",
     "name": "<Nome do App>",
     "description": "<Descrição curta de 1 linha>",
     "category": "<Categoria curta, ex: Jogos, Display, Finanças, Utilitário>",
     "icon": "./<slug>/icons/apple-touch-icon.png",
     "accent": "#HEX"
   }
   ```
2. Adicione a linha do novo app na tabela de `README.md`.
3. Se alterar um app já existente, lembre-se de incrementar a versão de `CACHE_NAME` no `<slug>/sw.js` correspondente (ex.: `v1` -> `v2`).

## 4. Verificação e Publicação
1. Suba um servidor estático local (`python3 -m http.server`) e valide no navegador em viewport mobile (`390x844`):
   - Hub (`http://localhost:PORT/`) lista e abre o novo app corretamente.
   - Novo app (`http://localhost:PORT/<slug>/`) funciona sem erros de console, sem overflow horizontal e com layout nítido.
2. Faça commit e push na branch `main`.
3. Responda ao usuário com:
   - Link direto do app ao vivo: `https://nicotxt.github.io/apps/<slug>/`
   - Link direto do HTML no GitHub: `https://github.com/NicoTxt/apps/blob/main/<slug>/index.html`
   - Link do Hub: `https://nicotxt.github.io/apps/`
