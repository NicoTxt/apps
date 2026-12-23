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

## Padrões de Produto, Liquid Glass e iOS Nativo

1. **Idioma:** toda a interface, títulos, botões e documentação devem estar em **português do Brasil (pt-BR)**.
2. **Proativo e criativo, sem inutilidades:** entregue o essencial com excelência e detalhes práticos que resolvem problemas reais no celular (ex.: Wake Lock, salvamento automático, desfazer/resetar, gestos ou atalhos úteis). Nunca adicione menus decorativos, métricas falsas ou configurações que ninguém usa.
3. **Linguagem visual — iOS Liquid Glass (Dark-first):**
   - **Vidro translúcido real:** use superfícies de vidro flutuantes com `backdrop-filter: blur(26px) saturate(185%)` e `-webkit-backdrop-filter: blur(26px) saturate(185%)`, fundo translúcido escuro (`rgba(24, 27, 35, 0.56)` com leve brilho diagonal em `linear-gradient`), borda fina luminosa (`1px solid rgba(255, 255, 255, 0.15)`) e **realce especular superior** (`inset 0 1px 0 rgba(255, 255, 255, 0.24)` + `inset 0 -1px 0 rgba(255, 255, 255, 0.05)`).
   - **Luz ambiente sutil por trás do vidro:** coloque um brilho ambiente suave atrás das camadas de vidro (que pode reagir dinamicamente à cor ou estado ativo do app) para o vidro refratar profundidade real — nunca fundo cinza chapado sem contraste.
   - **Geometria concêntrica e pílulas:** respeite raios concêntricos (`radiusExterno = radiusInterno + padding`, ex.: card `24px`, padding `8px`, visor interno `16px`) e use cápsulas/pílulas (`999px`) em barras flutuantes, controles segmentados e botões principais.
   - **Micro-interações táteis elásticas:** resposta imediata ao toque (`transform: scale(0.965)` com transição spring `cubic-bezier(0.22, 1, 0.36, 1)` e leve aumento de brilho especular no `:active`).
   - **Tipografia nativa:** use `-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", sans-serif` com `font-variant-numeric: tabular-nums` em números/contadores — zero fontes externas lentas.
4. **Recursos nativos do Safari / iOS Web App (obrigatório em todo app):**
   - `<meta name="color-scheme" content="dark">` e `color-scheme: dark;` no CSS (teclado, color picker, menus nativos e overscroll escuros automaticamente no Safari).
   - `<meta name="theme-color" content="#07080B">` atualizado dinamicamente via JS quando o app entrar em tela cheia ou mudar a cor de fundo principal (para tintar a barra de status/Safari perfeitamente).
   - `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">`
   - `<meta name="apple-mobile-web-app-capable" content="yes">`
   - `<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">`
   - `<meta name="apple-mobile-web-app-title" content="<Nome Curto>">`
   - `<link rel="apple-touch-icon" sizes="180x180" href="./icons/apple-touch-icon.png">` (sempre PNG **opaco**, nunca SVG nem transparente).
   - Respeitar `env(safe-area-inset-top/bottom/left/right)` e `100dvh` (Dynamic Island, barra Home e barras dinâmicas do Safari).
   - **Feedback tátil nativo no iOS (Taptic Engine):** no Safari iOS 17.4+, um `<input type="checkbox" switch>` acionado via clique no `<label>` durante um gesto do usuário dispara vibração tátil real do iPhone. Inclua um helper leve `triggerHaptic()` (ativado apenas em iOS) para ações principais (ex.: abrir tela cheia, salvar, resetar, pausar).
   - Inputs de texto com `font-size >= 16px` (ideal `17px`) para evitar o auto-zoom do Safari no iOS.
   - `user-select: none; -webkit-user-select: none;` na UI (mantendo `user-select: text` em `<input>`/`<textarea>`) e `touch-action: manipulation`.
   - Use **Screen Wake Lock** (`navigator.wakeLock`) sempre que o app precisar manter a tela acesa (painéis, timers, marcadores de jogo, teleprompter).
   - Persistir estado no `localStorage` com prefixo único do app (`<slug>_state_v1`) para nunca colidir com outros apps do mesmo domínio `nicotxt.github.io`.
   - Service Worker (`<slug>/sw.js`) com `CACHE_NAME = '<slug>-v1'`, estratégia **network-first** para HTML (para atualizações aparecerem na hora quando online) e fallback para cache offline. Ao limpar caches antigos no `activate`, filtre **apenas** chaves com prefixo `<slug>-` para não apagar o cache de outros apps. Sempre incremente a versão (`v2`, `v3`...) ao atualizar um app existente!
   - **Nunca** altere outros apps existentes ao criar um novo.

## Checklist ao Criar um Novo App

1. Escolha um `<slug>` curto em `kebab-case` (ex.: `truco`, `timer-cozinha`, `divisor-conta`).
2. Crie `<slug>/index.html`, `<slug>/manifest.webmanifest`, `<slug>/sw.js` e gere os ícones PNG em `<slug>/icons/` (`180x180`, `192x192`, `512x512`).
3. Adicione o app em `apps.json` (campos: `slug`, `name`, `description`, `category`, `icon`, `accent`).
4. Atualize a tabela de apps no `README.md`.
5. Teste localmente em viewport mobile (`390x844`) no navegador, conferindo tanto o Hub (`./`) quanto o novo app (`./<slug>/`) sem erros no console.
6. Faça commit e push em `main` (ou PR se o ambiente exigir) e envie ao usuário:
   - Link direto do app no GitHub Pages: `https://nicotxt.github.io/apps/<slug>/`
   - Link direto do HTML no GitHub: `https://github.com/NicoTxt/apps/blob/main/<slug>/index.html`
   - Link do Hub: `https://nicotxt.github.io/apps/`
