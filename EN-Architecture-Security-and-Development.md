> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Arquitetura-Seguranca-e-Desenvolvimento)**

# Architecture, Security, Migration & Development

---

## 1. Unified Package Architecture

One Git repository ships the Python agent half (`hermes_atlas/`), the skill (`skills/canvas/SKILL.md`), and four UI bundles compiled from a single TypeScript/React codebase (`src/`):

```mermaid
flowchart LR
  subgraph Hermes["Hermes Agent Process"]
    M["LLM Model"] --> T["atlas_* Tools"]
    H["pre_llm_call Hook"] --> M
    T --> S[("atlas.db (SQLite WAL)")]
    H --> S
    RPC["Persistent RPC Bridge<br/>plugin.atlas-intelligent-ui.http"] --> R
  end

  subgraph Hosts["4 React Targets"]
    D["Hermes Desktop / Webapp<br/>desktop/plugin.js (467 KB)"]
    B["Web Dashboard Tab<br/>dashboard/dist/index.js (360 KB)"]
    A["Standalone Loopback App<br/>hermes atlas serve (127.0.0.1:7331)"]
    V["Framed / Exported Page<br/>viewer.html (570 KB)"]
  end

  R["FastAPI Router<br/>/api/plugins/atlas-intelligent-ui"] --> S
  D --> RPC
  B --> R
  A --> R
  T --> V
```

- **~19 ms startup import**: `register(ctx)` loads standard-library modules only; Pydantic, FastAPI, and httpx are imported lazily on first tool or route invocation.
- **Persistent RPC bridge (`agent/rpc.py`)**: runs a daemon event-loop thread over a cached `ASGITransport`, allowing Hermes Desktop/Webapp to reach any profile's library and keeping background `runs.follow()` tasks alive after `POST /runs`.

---

## 2. Frame `postMessage` Protocol (`v1`)

Chat hosts (Atlas Web Portal, Atlas Desktop, or custom web apps) frame `viewer.html` inside `<iframe sandbox="allow-scripts allow-downloads">` (without `allow-same-origin`), exchanging `{version: 1, source, type, ...}` messages:

| Direction | Type (`type`) | Payload & Behaviour |
| --- | --- | --- |
| `atlas-canvas` → `atlas-host` | `ready` | `{id, revision, title, atlas}` — frame mounted and listening. |
| `atlas-canvas` → `atlas-host` | `height` | `{height}` — exact inner sheet height (grows and shrinks cleanly with zero inner scrollbars). |
| `atlas-canvas` → `atlas-host` | `state` | `{canvas, changes, changed}` — validated state, plain-language summary, and dirty flag. |
| `atlas-canvas` → `atlas-host` | `action` / `fullscreen` | `{text}` to insert into the composer (never auto-sent) or fullscreen toggle request. |
| `atlas-host` → `atlas-canvas` | `hello` | `{theme?, locale?, state?, hideTitle?}` — hides redundant inner toolbar actions, suppresses duplicate `<h1>` in nested frames (Atlas Desktop), and restores saved state. |
| `atlas-host` → `atlas-canvas` | `theme` / `export` / `reset` | Switches light/dark theme, triggers local download (`png`, `pdf`, `csv`, `html`, `json`), or resets edits. |

---

## 3. Security & Privacy

- **Zero model code**: 77 closed schemas (`extra="forbid"`), enumerated math operations in `calculator` (zero `eval`), and rejection of embedded credentials in URLs.
- **`SafeMarkdown`**: custom GFM parser stripping raw HTML, preserving generic type syntax inside inline code spans (`` `Array<string>` ``), and blocking tracking pixels.
- **SHA-256 CSP & `sandbox`**: `viewer.html` pins its inline script by SHA-256 hash under `default-src 'none'`.
- **CSV formula safety**: prefixes cells starting with `=`, `+`, `-`, or `@`.
- **Private vulnerability disclosure**: please use [Security → Report a vulnerability](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/security/advisories/new).

---

## 4. Upgrading & Migrating

```sh
# Update an existing install (repeat with -p <profile> on secondary profiles)
hermes plugins update atlas-intelligent-ui
hermes atlas doctor --live

# Migrate from legacy 1.0 / 0.6 (hermes-atlas -> atlas-intelligent-ui)
hermes plugins remove hermes-atlas
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
hermes atlas migrate
```

---

## 5. Development & Testing

Requirements for editing `src/` or `hermes_atlas/`: **Python 3.11–3.14** and **Node.js 22+**.

```sh
npm ci
python -m pip install pydantic fastapi httpx uvicorn pytest

npm run build             # tsc + catalogue + Vite + esbuild + check-bundles (< 512 KB desktop/plugin.js)
npm test -- --run         # 29 suites / 285 Vitest tests (components, i18n, frame protocol, Desktop SDK)
python -m pytest -q       # 35 Pytest suites (Hermes host contract, 77 schemas, SQLite, RPC, SSE)
```
