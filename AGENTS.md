# Instruções do Repositório — `NicoTxt/apps`

Este repositório é a central pessoal de **web apps utilitários de bolso** do usuário (`NicoTxt`), publicados via **GitHub Pages** na branch `main` em:

- **Hub (central):** `https://nicotxt.github.io/apps/`
- **Cada app:** `https://nicotxt.github.io/apps/<slug>/`

## Arquitetura (GitHub Pages)

- **Branch única (`main`):** o GitHub Pages publica apenas uma branch. **Nunca** crie apps em branches separadas para publicação — cada novo app deve viver em sua própria pasta `<slug>/` na raiz de `main`.
- **Zero etapa de build:** HTML, CSS e JavaScript puros, sem frameworks pesados, bundlers ou dependências externas obrigatórias. Tudo precisa funcionar diretamente ao fazer push em `main` e **100% offline** depois da primeira visita.
- **Isolamento por app:** cada pasta `<slug>/` é um PWA completo e independente, para que o usuário possa salvar tanto o Hub quanto qualquer app específico na Tela de Início do iPhone com ícone, nome e cache próprios.

```text
/
├── AGENTS.md                 # Estas regras (lidas automaticamente por agentes)
├── .agents/skills/new-app/   # Skill passo a passo para criar um novo app
├── index.html                # Hub dinâmico que lista os apps de apps.json
├── apps.json                 # Registro central de todos os apps
├── manifest.webmanifest      # PWA do Hub
├── sw.js                     # Service Worker restrito aos arquivos do Hub
├── icons/                    # Ícones do Hub (180, 192, 512)
└── <slug>/                   # Cada utilidade fica na sua própria pasta
    ├── index.html            # App completo (CSS + JS embutidos no próprio HTML)
    ├── manifest.webmanifest  # PWA isolado com start_url: "./" e scope: "./"
    ├── sw.js                 # Service Worker network-first p/ HTML, escopo "./"
    └── icons/
        ├── apple-touch-icon.png  # 180x180 PNG opaco (obrigatório p/ iOS)
        ├── icon-192.png          # 192x192 PNG
        └── icon-512.png          # 512x512 PNG
```

## Referências Oficiais (Apple HIG & WebKit)

Siga estas diretrizes oficiais em vez de improvisar ou reinventar componentes:

- Apple HIG — Liquid Glass: `https://developer.apple.com/br/documentation/technologyoverviews/liquid-glass`
- Apple HIG — Materials: `https://developer.apple.com/design/human-interface-guidelines/materials`
- WebKit — Safari 18 / 26 / 27 (Switch nativo, `@starting-style`, `commandfor`, View Transitions, Threaded Animations): `https://webkit.org/blog/`

## Padrões de Produto, Liquid Glass (HIG) e Safari Nativo

1. **Idioma:** toda a interface, títulos, botões e documentação devem estar em **português do Brasil (pt-BR)**.
2. **Proativo e criativo, sem inutilidades e sem gambiarras:** entregue o essencial com excelência e recursos realmente úteis no celular. **Nunca** crie gambiarras em JS/CSS quando existir recurso nativo do HTML/CSS/WebKit.
3. **Hierarquia Visual — Liquid Glass conforme a HIG da Apple:**
   - **Regra de ouro da HIG:** **NÃO** use Liquid Glass (`backdrop-filter`) na **camada de conteúdo** (cards de formulário, listas de opções, textos). A camada de conteúdo deve usar superfícies agrupadas limpas e legíveis (`#15171E` sobre fundo `#07080B`, estilo *iOS Grouped Inset*), economizando GPU/bateria e preservando hierarquia visual.
   - **Onde usar Liquid Glass:** apenas na **camada flutuante de controle e navegação** (HUD flutuante em tela cheia, deck/barra `sticky` no topo, toasts, popovers, pílulas flutuantes). Aplique `backdrop-filter: blur(28px) saturate(190%)`, `-webkit-backdrop-filter`, borda fina luminosa (`rgba(255,255,255,0.18)`), realce especular superior (`inset 0 1px 0 rgba(255,255,255,0.28)`) e raios concêntricos (`radiusExterno = radiusInterno + padding`).
   - **Tipografia nativa:** `-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", sans-serif` com `font-variant-numeric: tabular-nums` em números/contadores — zero fontes externas lentas.
4. **Controles Nativos do HTML/WebKit (zero reinvenção de roda):**
   - **Toggles / Switches:** use `<input type="checkbox" switch>` real com `accent-color` (Safari 17.4+, com **Taptic Engine nativo** no iOS 18+). **Nunca** simule switch com `<button>` falso nem use gambiarra de checkbox escondido clicado por JS.
   - **Modais, menus e popovers:** prefira `<dialog>` (com `closedby="any"`), atributo `popover` e invokers HTML `commandfor` / `command` (Safari 26.2+) em vez de modais manuais em `<div>`.
   - **Inputs inteligentes:** use `writingsuggestions="false"` (Safari 18+) quando o texto preditivo atrapalhar, `field-sizing: content` (Safari 26.2+) para campos auto-expansíveis, `font-size >= 16px` (`17px`) para evitar auto-zoom no iOS e `appearance: base-select` (Safari 27+) para `<select>` estilizados.
5. **Animações Nativas a 120Hz ProMotion (Threaded Animations):**
   - Anime **apenas `transform` e `opacity`** para o WebKit rodar fora da main thread a 120Hz e poupar bateria.
   - Use `@starting-style` + `transition-behavior: allow-discrete` para animar entrada/saída de `display: none` em CSS puro.
   - Inclua `@view-transition { navigation: auto; }` para transições suaves nativas entre o Hub e cada app.
   - Respeite sempre `@media (prefers-reduced-motion: reduce)`.
6. **Integração Safari / iOS PWA (obrigatório em todo app):**
   - `<meta name="color-scheme" content="dark">` e `color-scheme: dark;` (teclado/seletores escuros nativos e evita inversão pelo *Adaptive Dark Mode* do Safari 27.3).
   - Defina o `background-color` sólido diretamente em `html, body` (é de onde o Safari 26+ deriva a cor da barra de vidro superior/inferior) e mantenha `<meta name="theme-color">` sincronizado em modo tela cheia.
   - `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">`, `100dvh` e `env(safe-area-inset-*)`.
   - `<meta name="apple-mobile-web-app-capable" content="yes">`, `black-translucent`, `apple-mobile-web-app-title` e `<link rel="apple-touch-icon" sizes="180x180" href="./icons/apple-touch-icon.png">` (PNG **opaco**).
   - `user-select: none; -webkit-user-select: none;` na UI (mantendo `user-select: text` em inputs) e `touch-action: manipulation`.
   - **Screen Wake Lock** (`navigator.wakeLock`) quando o app precisar manter a tela acesa.
   - `localStorage` com prefixo único `<slug>_*` e Service Worker (`<slug>/sw.js`) **network-first** para HTML limpando **somente** caches com prefixo `<slug>-`. Sempre incremente a versão do cache (`v2`, `v3`...) ao editar um app existente.
   - **Navegação Hub ↔ App no modo Web App (obrigatório em todo app):** o Hub grava `sessionStorage.setItem('apps_hub_nav', '1')` ao abrir um app dentro da mesma janela. Todo app deve checar `sessionStorage.getItem('apps_hub_nav') === '1'` (ou `document.referrer` vindo de `../`) e, **somente quando aberto pelo Hub**, exibir no cabeçalho:
     1. Um botão flutuante Liquid Glass **`<`** (`href="../"`, usando `history.back()` quando `referrer` for o Hub) para voltar ao Hub sem precisar fechar/reabrir o app.
     2. Um botão de **Compartilhar / Abrir no Safari**: no navegador normal usa `target="_blank" rel="noopener noreferrer"`, mas no modo Web App instalado (`window.navigator.standalone || matchMedia('(display-mode: standalone)').matches`) **nunca** dependa de `target="_blank"` para URLs do mesmo escopo (o WebKit no iOS bloqueia/ignora) — intercepte o clique para chamar `navigator.share({ title, url })` (Share Sheet nativo do iOS) com fallback para `navigator.clipboard.writeText(url)` + toast.
     Quando o app for aberto direto pelo próprio ícone na Tela de Início, esses botões ficam ocultos (`hidden`).
   - **Nunca** altere outros apps existentes ao criar um novo.

## Checklist ao Criar um Novo App

1. Escolha um `<slug>` curto em `kebab-case` (ex.: `truco`, `qr-code`, `racha-conta`).
2. Crie `<slug>/index.html`, `<slug>/manifest.webmanifest`, `<slug>/sw.js` e gere os ícones PNG opacos em `<slug>/icons/` (`180x180`, `192x192`, `512x512`).
3. Adicione o app em `apps.json` (`slug`, `name`, `description`, `category`, `icon`, `accent`).
4. Atualize a tabela de apps no `README.md`.
5. Teste localmente em viewport mobile (`390x844`) no navegador, conferindo tanto o Hub (`./`) quanto o novo app (`./<slug>/`) sem erros no console.
6. Faça commit e push em `main` e envie ao usuário:
   - Link direto do app no GitHub Pages: `https://nicotxt.github.io/apps/<slug>/`
   - Link direto do HTML no GitHub: `https://github.com/NicoTxt/apps/blob/main/<slug>/index.html`
   - Link do Hub: `https://nicotxt.github.io/apps/`
