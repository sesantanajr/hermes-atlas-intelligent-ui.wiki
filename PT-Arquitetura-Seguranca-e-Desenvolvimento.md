> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Architecture-Security-and-Development)**

# Arquitetura, Segurança, Migração e Desenvolvimento

---

## 1. Arquitetura do Pacote Unificado

Um único repositório entrega a metade Python do agente (`hermes_atlas/`), a skill (`skills/canvas/SKILL.md`) e quatro alvos compilados a partir de um único código TypeScript/React (`src/`):

```mermaid
flowchart LR
  subgraph Hermes["Processo do Hermes Agent"]
    M["Modelo LLM"] --> T["Ferramentas atlas_*"]
    H["Gancho pre_llm_call"] --> M
    T --> S[("atlas.db (SQLite WAL)")]
    H --> S
    RPC["Ponte RPC (loop persistente)<br/>plugin.atlas-intelligent-ui.http"] --> R
  end

  subgraph Hosts["4 Alvos React"]
    D["Hermes Desktop / Webapp<br/>desktop/plugin.js (467 KB)"]
    B["Aba Dashboard Web<br/>dashboard/dist/index.js (360 KB)"]
    A["App Independente<br/>hermes atlas serve (127.0.0.1:7331)"]
    V["Quadro / Exportação<br/>viewer.html (570 KB)"]
  end

  R["FastAPI Router<br/>/api/plugins/atlas-intelligent-ui"] --> S
  D --> RPC
  B --> R
  A --> R
  T --> V
```

- **Inicialização em ~19 ms**: `register(ctx)` carrega apenas biblioteca padrão; Pydantic, FastAPI e httpx são importados sob demanda na primeira chamada.
- **Ponte RPC persistente (`agent/rpc.py`)**: usa uma thread daemon com event-loop `asyncio` permanente e `ASGITransport` em cache, permitindo que o Hermes Desktop/Webapp opere em qualquer perfil e mantendo tarefas `runs.follow()` vivas após `POST /runs`.

---

## 2. Protocolo do Quadro (`postMessage` v1)

Clientes de chat (Portal Atlas Web, Atlas Desktop ou apps próprios) enquadram `viewer.html` num `<iframe sandbox="allow-scripts allow-downloads">` (sem `allow-same-origin`) trocando mensagens `{version: 1, source, type, ...}`:

| Direção | Tipo (`type`) | Payload e Comportamento |
| --- | --- | --- |
| `atlas-canvas` → `atlas-host` | `ready` | `{id, revision, title, atlas}` — quadro montado e escutando. |
| `atlas-canvas` → `atlas-host` | `height` | `{height}` — altura exata medida no cartão interno (cresce e encolhe sem barra interna). |
| `atlas-canvas` → `atlas-host` | `state` | `{canvas, changes, changed}` — estado validado, resumo em linguagem natural e indicador de edição. |
| `atlas-canvas` → `atlas-host` | `action` / `fullscreen` | `{text}` para inserir na caixa de mensagem (sem envio automático) ou pedido de tela cheia. |
| `atlas-host` → `atlas-canvas` | `hello` | `{theme?, locale?, state?, hideTitle?}` — oculta ações internas redundantes, suprime `<h1>` em molduras aninhadas (Atlas Desktop) e restaura o estado salvo. |
| `atlas-host` → `atlas-canvas` | `theme` / `export` / `reset` | Troca tema claro/escuro, dispara download (`png`, `pdf`, `csv`, `html`, `json`) ou restaura o original. |

---

## 3. Segurança e Privacidade

- **Zero código do modelo**: 77 schemas fechados (`extra="forbid"`), operações matemáticas fixas em `calculator` (sem `eval`) e rejeição de credenciais em URLs.
- **`SafeMarkdown`**: parser GFM próprio que descarta HTML bruto, preserva genéricos em spans de código (`` `Array<string>` ``) e neutraliza *tracking pixels*.
- **CSP SHA-256 e `sandbox`**: `viewer.html` fixa o script por hash SHA-256 com `default-src 'none'`.
- **Proteção CSV**: prefixa células iniciadas por `=`, `+`, `-` ou `@`.
- **Relato privado de vulnerabilidades**: utilize [Security → Report a vulnerability](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/security/advisories/new).

---

## 4. Atualização e Migração

```sh
# Atualizar instalação atual (repita com -p <perfil> nos perfis adicionais)
hermes plugins update atlas-intelligent-ui
hermes atlas doctor --live

# Migrar da versão antiga 1.0 / 0.6 (hermes-atlas -> atlas-intelligent-ui)
hermes plugins remove hermes-atlas
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
hermes atlas migrate
```

---

## 5. Desenvolvimento e Testes

Requisitos para editar `src/` ou `hermes_atlas/`: **Python 3.11–3.14** e **Node.js 22+**.

```sh
npm ci
python -m pip install pydantic fastapi httpx uvicorn pytest

npm run build             # tsc + catálogo + Vite + esbuild + check-bundles (< 512 KB no desktop/plugin.js)
npm test -- --run         # 29 suítes / 285 testes Vitest (componentes, i18n, protocolo, SDK)
python -m pytest -q       # 35 suítes Pytest (contrato Hermes, 77 schemas, SQLite, RPC, SSE)
```
