# Arquitetura e Protocolo do Quadro

O **Atlas Intelligent UI** foi projetado como um **pacote unificado** para o Hermes Agent: um único repositório Git entrega simultaneamente o backend do agente, a skill, a aba do dashboard web, a extensão do Hermes Desktop/Webapp, o servidor independente e o template HTML autossuficiente de exportação.

---

## 1. Diagrama Geral da Arquitetura

```mermaid
flowchart LR
  subgraph Hermes["Processo do Hermes Agent"]
    M["Modelo LLM"] -- "chama" --> T["Ferramentas atlas_*"]
    H["Gancho pre_llm_call"] -- "mudanças pendentes" --> M
    T --> S[("atlas.db (SQLite WAL)")]
    H --> S
    RPC["Ponte RPC (loop persistente)<br/>plugin.atlas-intelligent-ui.http"] --> R
  end

  subgraph Hosts["4 Superfícies React"]
    D["Hermes Desktop / Webapp<br/>desktop/plugin.js (~466 KB)"]
    B["Aba Dashboard Web<br/>dashboard/dist/index.js (~353 KB)"]
    A["App Independente<br/>hermes atlas serve (127.0.0.1:7331)"]
    V["Quadro / Exportação<br/>viewer.html (~569 KB)"]
  end

  R["Roteador FastAPI<br/>/api/plugins/atlas-intelligent-ui"] --> S
  D -- "host.request (RPC) / ctx.rest" --> RPC
  B -- "authedFetch" --> R
  A -- "fetch loopback" --> R
  T -- "MEDIA: ou ::atlas{…}" --> V
```

---

## 2. Organização Interna (`hermes_atlas/`)

| Subpacote / Arquivo | Papel |
| --- | --- |
| `plugin.yaml` e `__init__.py` | Manifesto v2 do Hermes (zero `python_dependencies`) e ponto de entrada `register(ctx)` com importação preguiçosa (~19 ms no boot, sem carregar Pydantic, FastAPI ou httpx até o primeiro uso). |
| `hermes_atlas/schema/` | Modelos Pydantic v2 dos **77 blocos** (`base.py`, `canvas.py`, `controls.py`, `editorial.py`, `experience.py`, `planning.py`, `series.py`), com guardas `no_bool`, coerção escalar sem perda, detecção de ciclos em `gantt` e validação cruzada de `Interaction`. |
| `hermes_atlas/storage/` | `Store` em `sqlite3` puro: revisões imutáveis (`owned_canvases`), rascunhos (`canvas_draft`), vínculos `canvas_link` com `session_id` + `session_key`, `atlas_casefold` sem acentos e sincronização ao vivo (`live_state`, `live_record`, `sync_after_save`). |
| `hermes_atlas/agent/` | `tools.py`, `canvas_ops.py`, `surfaces.py` (roteamento inteligente entre Desktop, Portal Atlas, API, CLI e mensageiros), `hooks.py` (`pre_llm_call`), `rpc.py` (thread daemon de event-loop assíncrono persistente), `commands.py` (`/atlas`) e `cli.py` (`hermes atlas`). |
| `hermes_atlas/server/` | API FastAPI (`api.py`), adaptador `ASGITransport` em cache para RPC (`rpc.py`), cliente SSE da Runs API (`/v1/runs` em `runs.py` e `gateway.py`), extrator de diretivas e blocos cercados (`protocol.py`) e servidor loopback (`app.py`). |
| `hermes_atlas/render/` | Conversor completo para Markdown (`markdown.py`) e gerador HTML autossuficiente com template pré-dividido em cache (`html.py`). |
| `src/` | Código TypeScript/React único compilado em 4 alvos (`dashboard/dist/`, `desktop/plugin.js`, `hermes_atlas/static/` e `hermes_atlas/assets/viewer.html`). |

---

## 3. Ponte RPC Multi-Perfil (`1.1.2` → `1.2.1`)

No Hermes `0.23+`, o servidor HTTP do dashboard só monta rotas `/api/plugins/<id>` para o perfil de inicialização (`PLG-3`). Para que o Hermes Desktop e o Webapp funcionem em **qualquer perfil** sem configuração extra:
1. `desktop/plugin.js` envia requisições prioritariamente via `host.request("plugin.atlas-intelligent-ui.http", …)`.
2. O gateway do Hermes roteia o RPC até o perfil dono da sessão ativa.
3. Em `hermes_atlas/agent/rpc.py` (`1.2.1`), um **loop de eventos `asyncio` persistente numa thread daemon** despacha o pedido sobre o `ASGITransport` em cache (`server/rpc.py`), permitindo que tarefas assíncronas em segundo plano — como `runs.follow()` após `POST /runs` — continuem vivas até a conclusão da execução!

---

## 4. Especificação do Protocolo do Quadro (`postMessage` v1)

Qualquer aplicação web de chat (como o **Portal Atlas Web** ou o **Atlas Desktop**) pode hospedar canvases interativos substituindo `::atlas{id="…" rev="…"}` por um `<iframe sandbox="allow-scripts allow-downloads">` carregando a página HTML da revisão (`viewer.html`).

Sem `allow-same-origin`, o quadro permanece totalmente isolado de cookies, `localStorage` e DOM do host. Toda comunicação ocorre via `window.postMessage` com envelope JSON contendo `version: 1`:

### Mensagens `atlas-canvas` → `atlas-host` (do `iframe` para o app)

| `type` | Campos do payload | Descrição |
| --- | --- | --- |
| `ready` | `{id, revision, title, atlas}` | Disparada assim que o React monta e registra o ouvinte de mensagens. |
| `height` | `{height}` | Altura exata medida no cartão interno (`sheet`), permitindo ao host expandir **e encolher** o `iframe` sem barras de rolagem internas. |
| `state` | `{canvas, changes, changed}` | Emitida a cada interação: `canvas` traz `{state, block_order, summary}`, `changes` traz o texto em linguagem natural (`describeChanges` para os 21 blocos interativos) e `changed` indica se há alterações de conteúdo além de filtros/visualização. |
| `action` | `{text}` | Texto originado por um botão de cartão ou envio de formulário; o host deve colocá-lo na caixa de mensagem para revisão (nunca enviar automaticamente). |
| `fullscreen` | `{}` | Solicita ao host abrir ou alternar visualização ampliada. |

### Mensagens `atlas-host` → `atlas-canvas` (do app para o `iframe`)

| `type` | Campos do payload | Descrição |
| --- | --- | --- |
| `hello` | `{theme?, locale?, state?}` | Aperto de mão inicial: ativa modo hospedado (`hosted = true`, ocultando a barra redundante interna), aplica tema (`"light"` \| `"dark"`), idioma (`"pt-BR"` \| `"en"`) e restaura o estado salvo da conversa. |
| `theme` | `{theme}` | Atualiza dinamicamente entre tema claro e escuro sem recarregar o quadro. |
| `export` | `{format}` | Dispara download local dentro do quadro nos formatos `"png"`, `"pdf"`, `"csv"`, `"html"` ou `"json"`. |
| `reset` | `{}` | Restaura o estado interativo e a ordem dos blocos exatamente como o agente gerou na revisão. |

### Garantias de Validação Mútua
- O `viewer.html` ignora qualquer evento onde `event.source !== window.parent`.
- Ao receber `hello.state`, o canvas valida cada campo contra o schema dos blocos existentes na própria página: o host nunca consegue injetar blocos novos nem alterar textos originais gerados pelo agente.
