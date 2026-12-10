> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Surfaces-Hermes-and-Atlas)**

# Superfícies: Hermes Agent e Atlas UI (`v1.4.0`)

O **Atlas Intelligent UI `1.4.0`** detecta em tempo real onde cada turno está acontecendo (`agent/surfaces.py`) e escolhe automaticamente a melhor forma de entregar o canvas — sem cortes e com 100% dos recursos ativos por padrão.

---

## Matriz de Entrega por Superfície

| Superfície | Modo (`show`) | Como aparece para o usuário |
| --- | --- | --- |
| **Hermes Desktop / Webapp** (com chave Desktop ativa) | `file` (`MEDIA:…html`) ou `directive` | Componente `InlineCanvas` vivo dentro da bolha de resposta + página **Atlas** na barra lateral (acessando qualquer perfil via ponte RPC, `494 KB <= 512 KiB`). |
| **Hermes Desktop** (sem chave Desktop) | `file` (`MEDIA:…html`) | Cartão de arquivo com pré-visualização interativa. |
| **Atlas Desktop** (`atlas-desktop-…`) | `directive` (`::atlas{id="…" rev="…"}`) | Moldura dupla isolada (`canvas-quadro.html` → `srcdoc`) com barra superior nativa do Atlas Desktop, supressão automática de título duplicado e pôsteres `data:image/` imunes à CSP `sandbox`. |
| **Portal Atlas Web & Bots Especialistas via API** (`atlas:personal:…`, `atlas:bot:…`) | `directive` (`::atlas{id="…" rev="…"}`) | Quadro `iframe sandbox` com montagem imediata (`loading="eager"`), crescimento fluido até `16.000 px` (`2 MiB` por revisão, `1 MiB` de estado), sincronia de tema claro/escuro e **Enviar alterações ao Atlas**. |
| **Dashboard Web (`hermes dashboard`) e `hermes atlas serve`** | `directive` (`::atlas{id="…" rev="…"}`) | Aba **Atlas** (`379 KB`) ou app local em `127.0.0.1:7331` com chat durável via Runs API (`/v1/runs`) e editor lateral completo. |
| **Terminal (CLI / TUI)** | `text` | Resumo em texto limpo; `/atlas show <id>` imprime todo o canvas em Markdown (incluindo `[badge]` e `highlight`). |
| **Telegram, WhatsApp, Discord, Slack** | `text` (+ `MEDIA:` sob pedido) | Resumo direto sem poluir com dicas visuais (`proactive_visual_routing` fica silencioso em mensageiros); peça *"me mande o canvas em HTML"* para receber `viewer.html` (`593 KB`) completo. |

---

## 1. Curadorias e Buscas ao Vivo no Portal Atlas & Hermes (`v1.4.0`)

Na `1.4.0`, perguntas de curadoria, ranking, comparação ou atualidade acionam busca ao vivo primeiro e entregam todos os blocos inteiros (pôsteres `2:3` resolvidos em 4 estágios, `badge`, `highlight`, tabela de até 30 linhas sem barra interna e pílula compacta `bfi.org.uk +3`):

![Curadoria de filmes de 2026 no Portal Atlas / Hermes v1.4.0](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/curation-2026-showcase.png)

---

## 2. Hermes Desktop e Hermes Webapp

Na conversa, o `InlineCanvas` grava rascunhos automaticamente após `700 ms`, permite exportar em 6 formatos e exibe **Enviar alterações ao chat** e **Salvar versão** assim que você interage:

![Conversa no Hermes Desktop com InlineCanvas vivo](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-conversation.png)

Na barra lateral, a página **Atlas** reúne **Descobrir**, **Minha biblioteca**, **Catálogo de 77 blocos** e o workspace completo conectado por RPC ao perfil dono da sessão:

![Página Atlas no Hermes Desktop em tema escuro na v1.4.0](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-atlas-page.png)

---

## 3. Atlas Desktop e Portal Atlas Web

O plugin reconhece todas as conversas interativas do **Atlas Desktop** e do **Portal Atlas** (inclusive quando chegam pela API `/v1/chat/completions` ou `/v1/runs` com `HERMES_SESSION_KEY`), mantendo `show: "text"` em sondas internas automáticas.

### No Atlas Desktop (`Hermes 1.0.0`, moldura dupla sem título duplicado)
![Janela do Atlas Desktop com simulador FinOps e Waterfall](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/atlas-desktop-chat.png)

### No Portal Atlas Web (temas escuro e claro)
| Tema escuro | Tema claro |
| --- | --- |
| ![Portal Atlas Web em tema escuro](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-dark.png) | ![Portal Atlas Web em tema claro](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-light.png) |

---

## 4. Aba Atlas no Dashboard Web do Hermes

Segue automaticamente todas as variáveis de paleta e tipografia do painel web do Hermes:

| Tema escuro do Dashboard (PT-BR, `v1.4.0`) | Tema claro do Dashboard (English, `v1.4.0`) |
| --- | --- |
| ![Dashboard Web em tema escuro](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard.png) | ![Dashboard Web em tema claro em inglês](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard-en.png) |
