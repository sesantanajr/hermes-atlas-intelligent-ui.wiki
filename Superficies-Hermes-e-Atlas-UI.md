# Superfícies: Hermes e Atlas UI

Uma das maiores forças do **Atlas Intelligent UI** é adaptar automaticamente a entrega do canvas à superfície onde a conversa acontece, sem que o usuário precise pedir formatos diferentes em cada aplicativo.

---

## Visão Geral por Superfície

| Onde você conversa | Modo (`show`) | Experiência entregue |
| --- | --- | --- |
| **Hermes Desktop / Webapp** (com chave Desktop ligada) | `file` (`MEDIA:…html`) ou `directive` | Canvas vivo renderizado direto na bolha da resposta (`InlineCanvas`), além da página dedicada **Atlas** na barra lateral (biblioteca + catálogo + workspace). |
| **Hermes Desktop** (sem chave Desktop) | `file` (`MEDIA:…html`) | Cartão nativo de arquivo com pré-visualização interativa da página HTML. |
| **Portal Atlas Web e Atlas Desktop** (incluindo bots via API `/v1/chat/completions` e `/v1/runs`) | `directive` (`::atlas{id="…" rev="…"}`) | Quadro vivo (`iframe` isolado) com ajuste dinâmico de altura, sincronia de tema claro/escuro, persistência local e botão **Enviar alterações ao Atlas**. |
| **Chat próprio do Atlas** (aba do Dashboard Web e `hermes atlas serve`) | `directive` (`::atlas{id="…" rev="…"}`) | Conversa durável via Runs API com o painel completo do canvas aberto ao lado (desfazer/refazer, versões, exportações PNG/PDF/CSV/HTML/MD/JSON). |
| **Terminal (CLI / TUI)** | `text` | Resumo claro na conversa; `/atlas show <id>` exibe todo o canvas formatado em Markdown rico. |
| **Telegram, WhatsApp, Discord, Slack** | `text` (+ `MEDIA:` sob pedido) | Resumo em texto limpo; basta pedir *"me mande o canvas em HTML"* para o agente anexar `viewer.html` via `atlas_export`, abrindo interativo no celular ou PC. |

---

## 1. Hermes Desktop e Hermes Webapp

Quando a extensão `desktop/plugin.js` (`~466 KB`) está habilitada:

- **Na conversa (`InlineCanvas`)**:
  - Registra `TOOL_MEDIA_RENDERER_AREA` para substituir o anexo `MEDIA:` de `atlas_render` e `atlas_update` pelo componente React vivo, e `TRANSCRIPT_DIRECTIVE_AREA` para desenhar linhas `::atlas{…}`.
  - Salva automaticamente rascunhos (`PUT /canvases/{id}/draft`) após `700 ms` de inatividade, oferece **Salvar versão**, **Descartar**, exportações rápidas e o botão **Enviar alterações ao chat** (que insere o resumo legível na caixa de mensagem da sessão sem enviar sozinho).
- **Na barra lateral (Página `/atlas`)**:
  - Reúne **Descobrir**, **Biblioteca** de canvases do perfil ativo, **Catálogo dos 77 blocos** com pré-visualização ao vivo e o painel completo de edição.
- **Suporte multi-perfil via RPC (`0.23+`)**:
  - A extensão se comunica prioritariamente pelo RPC `plugin.atlas-intelligent-ui.http` no gateway do Hermes, alcançando a biblioteca do **perfil dono da sessão em foco** (`focusedSessionProfile`), mesmo quando o dashboard web foi iniciado em outro perfil.
- **Compatibilidade com shells legados (`< 512 KB`)**:
  - `desktop/plugin.js` é mantido abaixo de `512 KiB`, funcionando inclusive em versões do Hermes Desktop que não expõem `readPluginSource`.

![Página Atlas no Hermes Desktop em tema escuro](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-atlas-page.png)

---

## 2. Portal Atlas Web, Atlas Desktop e Bots Especialistas

Na versão **`1.2.1`**, `hermes_atlas/agent/surfaces.py` reconhece de ponta a ponta todas as rotas interativas do ecossistema Atlas:

- Sessões GUI abertas pelo portal (`source="gui"` onde `turn_client()` não é `hermes-desktop`/`hermes-webapp`).
- Sessões do **Atlas Desktop** e **Portal Atlas** que chegam pela API HTTP do Hermes (`surface="api_server"`), identificadas por `session_id` ou `HERMES_SESSION_KEY` (`atlas-desktop-…`, `atlas-desktop:<dispositivo>:<bot>`, `atlas:personal:…`, `atlas:bot:…`), inclusive após compressão/rotação de sessão.
- Sondas automáticas internas (como turnos de percepção ou saúde) continuam recebendo `show: "text"`, evitando gerar quadros desnecessários em rotinas de fundo.

### O que acontece na tela do Portal Atlas / Atlas Desktop:
1. O agente encerra ou ilustra a resposta com `::atlas{id="canvas-…" rev="1"}` num parágrafo isolado.
2. O host substitui a diretiva por um `<iframe sandbox="allow-scripts allow-downloads">` contendo o `viewer.html` daquela revisão.
3. Pelo protocolo `postMessage` (`atlas-host` ↔ `atlas-canvas`):
   - A barra superior redundante do `viewer.html` é ocultada automaticamente quando hospedado (`hosted === true`), mantendo o visual limpo.
   - A altura do `iframe` cresce **e também encolhe** suavemente ao expandir/recolher blocos (sem efeito catraca).
   - O tema claro/escuro e o idioma (`pt-BR` / `en`) seguem o aplicativo hospedeiro em tempo real.
   - Filtros, ordenações e abas abertas persistem no armazenamento local do navegador sem acionar falso alerta de edição, enquanto edições reais habilitam **Enviar alterações ao Atlas**.

![Canvas enquadrado em tema escuro](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-dark.png)

![Canvas enquadrado em tema claro](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-light.png)

---

## 3. Aba Atlas no Dashboard Web e App Independente

- **Dashboard Web (`hermes dashboard`)**: carrega `dashboard/dist/index.js` (`~353 KB`) + `index.css` usando o React e o tema nativos do painel do Hermes.
- **App Independente (`hermes atlas serve`)**: inicia um servidor FastAPI local em `http://127.0.0.1:7331` (apenas loopback, protegido por `TrustedHostMiddleware` e CSP), lendo automaticamente `API_SERVER_KEY` do `.env` do perfil ativo.
- Ambos contam com **chat próprio integrado à Runs API (`/v1/runs`)** do Hermes: execuções duráveis com reconexão SSE, parada confirmada, diálogos de aprovação/esclarecimento e extração automática tanto de `::atlas{…}` quanto de blocos cercados ```` ```atlas ````.

![Aba Atlas no Dashboard Web do Hermes](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard.png)

---

## 4. Subagentes Delegados (`delegate_task`)

Quando um subagente delegado chama `atlas_render` ou `atlas_update`, `surfaces.in_delegated_child(ctx)` detecta que a resposta será lida pelo agente pai (e não exibida diretamente ao usuário final) e instrui o subagente a **devolver a linha `MEDIA:` ou `::atlas{…}` intacta** no seu relatório final para que o agente principal a entregue na conversa.
