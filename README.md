# Utilidades — Web Apps de Bolso

Coleção pessoal de web apps leves, gratuitos, sem anúncios e otimizados para funcionar como apps nativos (PWA offline) no iPhone / iOS Safari.

- **Central (Hub):** https://nicotxt.github.io/apps/

## Apps disponíveis

| App | Descrição | Link direto (App) | Código HTML |
| :--- | :--- | :--- | :--- |
| **LED Scroller** | Painel LED de bolso com emojis em cores reais, velocidade, tamanho e tela cheia 90° | [Abrir App](https://nicotxt.github.io/apps/led-scroller/) | [`led-scroller/index.html`](./led-scroller/index.html) |

## Como usar no iPhone (Safari)

Você pode instalar **a central toda** ou **cada app individualmente** (com ícone e nome próprios):

1. Abra o link desejado no **Safari**.
2. Toque em **Compartilhar** (quadrado com seta para cima) → **Adicionar à Tela de Início**.
3. Pronto — abre em tela cheia e continua funcionando mesmo offline.

## Como adicionar novos apps em outro chat

Este repositório já está configurado com [`AGENTS.md`](./AGENTS.md) e a skill [`.agents/skills/new-app/SKILL.md`](./.agents/skills/new-app/SKILL.md).

Ao abrir um novo chat conectado a `NicoTxt/apps`, basta pedir algo como:
> *"Cria um marcador de truco nesse repo de apps"*

O agente já vai seguir automaticamente a estrutura de pastas na `main`, gerar os ícones iOS, cadastrar no [`apps.json`](./apps.json), testar no formato mobile e publicar no GitHub Pages.
