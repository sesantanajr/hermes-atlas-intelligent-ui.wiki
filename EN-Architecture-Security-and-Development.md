> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Arquitetura-Seguranca-e-Desenvolvimento)**

# Architecture, Security, Migration & Development (`v2.0.0`)

---

## 1. Unified Package Architecture (`v2.0.0`)

One Git repository ships the Python agent half (`hermes_atlas/`), the skill (`skills/canvas/SKILL.md` + `references/shapes.md`), and four UI bundles compiled from a single TypeScript/React codebase (`src/`):

```mermaid
flowchart LR
  subgraph Hermes["Hermes Agent v1.0 Process"]
    H["pre_llm_call Hook<br/>(intent.py + changes.py)"] --> M["LLM Model"]
    M --> T["atlas_* Tools"]
    T -- "thumbnails.py (4-stage inline WebP)" --> S[("atlas.db (SQLite WAL · 256/768 KB)")]
    H --> S
    RPC["Persistent RPC Bridge<br/>plugin.atlas-intelligent-ui.http"] --> R
  end

  subgraph Hosts["4 React Targets"]
    D["Hermes Desktop / Webapp<br/>desktop/plugin.js (478 KiB)"]
    B["Web Dashboard Tab<br/>dashboard/dist/index.js (403 KiB)"]
    A["Standalone Loopback App<br/>hermes atlas serve (127.0.0.1:7331)"]
    V["Framed / Exported Page<br/>viewer.html (605 KiB)"]
  end

  R["FastAPI Router<br/>/api/plugins/atlas-intelligent-ui"] --> S
  D --> RPC
  B --> R
  A --> R
  T --> V
```

- **~19 ms startup import**: `register(ctx)` loads standard-library modules only; Pydantic, FastAPI, and httpx are imported lazily on first tool or route invocation.
- **Proactive Visual & Freshness Router (`agent/intent.py`)**: pure stdlib; classifies curation, comparison, planning, dashboard, calculator, and current-year (`2025`–`2029`) queries inside `pre_llm_call`, even before `atlas.db` exists.
- **4-Stage Universal Poster Engine (`agent/thumbnails.py`)**: Wikimedia PT/EN (`pilicense=any`) → Apple iTunes Search (BR/US) → OpenLibrary Covers → local SearXNG bridge, healing dead links and converting verified bytes to compact WebP/PNG `data:image/` (`<= 96 KB` per item, dedicated `768 KB` storage budget in `Store`, and `0` base64 tokens sent to the LLM via `compact.py`).
- **Persistent RPC bridge (`agent/rpc.py`)**: runs a daemon event-loop thread over a cached `ASGITransport`, allowing Hermes Desktop/Webapp to reach any profile's library.

---

## 2. Frame `postMessage` Protocol (`v1`)

Chat hosts (Atlas Web Portal `16.2.0`, Atlas Desktop, or custom web apps) frame `viewer.html` inside `<iframe loading="eager" sandbox="allow-scripts allow-downloads">` (without `allow-same-origin`), exchanging `{version: 1, source, type, ...}` messages:

| Direction | Type (`type`) | Payload & Behaviour |
| --- | --- | --- |
| `atlas-canvas` → `atlas-host` | `ready` | `{id, revision, title, atlas}` — frame mounted and listening. |
| `atlas-canvas` → `atlas-host` | `height` | `{height}` — full unclipped inner sheet height (scales smoothly up to `16,000 px` with zero inner scrollbars). |
| `atlas-canvas` → `atlas-host` | `state` | `{canvas, changes, changed}` — validated state (up to `1 MiB`), plain-language summary, and dirty flag. |
| `atlas-canvas` → `atlas-host` | `action` / `fullscreen` | `{text}` to insert into the composer (never auto-sent) or fullscreen toggle request. |
| `atlas-host` → `atlas-canvas` | `hello` | `{theme?, locale?, state?, hideTitle?}` — hides redundant inner toolbar actions, suppresses duplicate `<h1>` in nested frames (Atlas Desktop), and restores saved state. |
| `atlas-host` → `atlas-canvas` | `theme` / `export` / `reset` | Switches light/dark theme, triggers local download (`png`, `pdf`, `csv`, `html`, `json`), or resets edits. |

---

## 3. Security & Privacy

- **Zero model code**: 80 closed schemas (`extra="forbid"`), enumerated math operations in `calculator` (zero `eval`), and rejection of embedded credentials in URLs.
- **Binary poster verification**: `thumbnails.py` validates true JPEG/PNG/WebP magic bytes, rejects SVG/HTML payloads, and re-encodes bounded `data:image/` thumbnails locally — eliminating CSP blocks and third-party image tracking.
- **`SafeMarkdown`**: custom GFM parser stripping raw HTML and preserving generic type syntax inside inline code spans (`` `Array<string>` ``).
- **SHA-256 CSP & per-start loopback token**: `viewer.html` pins its inline script by SHA-256 hash under `default-src 'none'`; `hermes atlas serve` rotates a fresh 256-bit random access token on every launch.
- **CSV formula safety**: prefixes cells starting with `=`, `+`, `-`, or `@`.
- **Private vulnerability disclosure**: please use [Security → Report a vulnerability](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/security/advisories/new).

---

## 4. Multi-Profile Upgrading & Migrating

```sh
# Update existing installations (repeat with -p <profile> on real per-profile Git installs — never symlink plugins/)
hermes plugins update atlas-intelligent-ui
hermes -p atlas-ai plugins update atlas-intelligent-ui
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
python -m pip install pydantic fastapi httpx uvicorn Pillow pytest PyYAML

npm run build             # tsc + catalogue + Vite + esbuild + check-bundles (478 KiB < 512 KiB desktop/plugin.js)
npm test         # 306 Vitest tests (components, highlight/badge, i18n, frame protocol, Desktop SDK)
python -m pytest -q       # 576 Pytest tests (Hermes host contract, 80 schemas, intent, 4-stage thumbnails, SQLite, doctor)
```

Run `npm run gallery` to build `work/atlas-gallery.html`. See the [Hermes matrix](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/docs/COMPATIBILITY.md) and [testing guide](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/docs/DEVELOPMENT.md).
