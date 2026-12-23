---
name: new-app
description: Cria, valida e publica um novo web app utilitário mobile (PWA offline seguindo Apple HIG Liquid Glass e recursos nativos do Safari/WebKit) dentro do repositório NicoTxt/apps, registrando-o automaticamente no Hub e no GitHub Pages.
---
# Criar Novo App Utilitário em `NicoTxt/apps`

Use esta skill sempre que o usuário pedir uma nova utilidade / ferramenta / web app neste repositório (ex.: marcador de truco, gerador de QR Code, cronômetro, racha conta, etc.).

## 1. Planejamento Rápido (Zero Bloat, Zero Gambiarra)
- Defina um `<slug>` curto em `kebab-case` (ex.: `truco`, `qr-code`, `racha-conta`).
- Liste apenas os controles realmente úteis no uso real pelo celular — nada de menus decorativos ou recursos que ninguém usa.
- Interface 100% em **pt-BR**, pensada primeiro para uso com uma mão no iPhone (`390x844`).

## 2. Estrutura Obrigatória em `<slug>/`
Crie os seguintes arquivos na pasta `<slug>/` na raiz da branch `main`:

1. **`<slug>/index.html`** — App autocontido (HTML + Vanilla CSS + Vanilla JS):
   - **Liquid Glass conforme a Apple HIG:**
     - **Camada de conteúdo** (cartões de opções, listas, formulários): superfícies escuras agrupadas limpas (`#15171E` sobre `#07080B`, sem `backdrop-filter` excessivo).
     - **Camada flutuante** (HUD, barras `sticky`, toasts, popovers, pílulas flutuantes): vidro translúcido real (`backdrop-filter: blur(28px) saturate(190%)`, `-webkit-backdrop-filter`, borda luminosa, realce especular superior e raios concêntricos).
   - **Controles e animações nativas do WebKit/Safari:**
     - Switches reais com `<input type="checkbox" switch>` + `accent-color` (haptics Taptic Engine nativos no iOS 18+, sem gambiarras!).
     - Modais/menus com `<dialog>` (`closedby="any"`), `popover` e `commandfor`/`command`.
     - `writingsuggestions="false"` em inputs onde o texto preditivo atrapalhar; `font-size: 17px` (evita zoom no Safari iOS).
     - Animações apenas em `transform` e `opacity` (120Hz ProMotion), `@starting-style` + `transition-behavior: allow-discrete`, `@view-transition { navigation: auto; }` e `@media (prefers-reduced-motion: reduce)`.
   - **Integração iOS Safari / PWA:**
     - `<meta name="color-scheme" content="dark">` + `color-scheme: dark` no CSS + `background-color` sólido em `html, body`.
     - `<meta name="theme-color">` sincronizado, `viewport-fit=cover`, `100dvh`, `env(safe-area-inset-*)`, `apple-mobile-web-app-capable`, `black-translucent`, `apple-touch-icon` PNG opaco `180x180`.
     - `user-select: none` na UI (mantendo `user-select: text` nos inputs) e `touch-action: manipulation`.
     - `navigator.wakeLock` quando precisar manter a tela acesa.
     - **Botões condicionais do Hub no cabeçalho:** quando `sessionStorage.getItem('apps_hub_nav') === '1'` (ou `document.referrer` vindo de `../`), exibir botão **`<`** (`href="../"`) para voltar ao Hub e botão de **Compartilhar / Abrir no Safari** (no navegador usa `target="_blank" rel="noopener noreferrer"`; no modo Web App `standalone`, chama `navigator.share({ title, url })` com fallback para copiar link + toast, pois o iOS bloqueia `target="_blank"` no mesmo escopo). Ocultar ambos quando aberto como app independente.
     - Estado no `localStorage` com prefixo `<slug>_*` e registro de `./sw.js`.
   - Use `led-scroller/index.html` como referência visual e técnica.

2. **`<slug>/manifest.webmanifest`**:
   - `start_url: "./"`, `scope: "./"`, `display: "standalone"`, ícones `./icons/icon-192.png` e `./icons/icon-512.png`.

3. **`<slug>/sw.js`**:
   - `CACHE_NAME = '<slug>-v1'`.
   - No `activate`, apague **somente** caches com prefixo `'<slug>-'`.
   - Estratégia **network-first** para HTML com fallback offline.

4. **`<slug>/icons/`** — Gere 3 PNGs **opacos** (Python + Pillow):
   - `apple-touch-icon.png` (`180x180`), `icon-192.png` (`192x192`), `icon-512.png` (`512x512`).

## 3. Registrar no Hub e Documentação
1. Adicione a entrada em `apps.json` (`slug`, `name`, `description`, `category`, `icon`, `accent`).
2. Atualize a tabela de apps no `README.md`.
3. Ao editar um app existente, sempre incremente `CACHE_NAME` no `<slug>/sw.js`.

## 4. Verificação e Publicação
1. Suba um servidor estático local (`python3 -m http.server`) e valide no navegador em viewport mobile (`390x844`):
   - Hub (`./`) lista e navega até o novo app sem erros.
   - Novo app (`./<slug>/`) funciona sem erros de console, sem overflow horizontal e com acabamento limpo.
2. Faça commit e push em `main`.
3. Envie ao usuário os links:
   - App ao vivo: `https://nicotxt.github.io/apps/<slug>/`
   - HTML no GitHub: `https://github.com/NicoTxt/apps/blob/main/<slug>/index.html`
   - Hub: `https://nicotxt.github.io/apps/`
