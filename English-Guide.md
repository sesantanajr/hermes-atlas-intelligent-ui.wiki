# English Guide — Atlas Intelligent UI `1.2.1`

**Interactive, declarative, round-trip canvases for [Hermes Agent](https://github.com/NousResearch/hermes-agent), Atlas Desktop, and the Atlas Web Portal.**

> Also available in the repository root: [`README.en.md`](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/README.en.md).

![Microsoft 365 migration dashboard inside a Hermes Desktop reply](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-conversation-en.png)

![The Atlas tab in the Hermes web dashboard, in the light theme](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard-en.png)

---

## 1. Overview & What's New in `1.2.1`

Instead of static walls of Markdown, Hermes answers with live canvases built from **77 validated block types** across **9 categories**: editable tables with live column totals and chronological date sorting, series charts with interactive hover crosshairs, Gantt schedules with task progress sliders, draggable 2×2 priority matrices, Kanban boards, budget planners, forms, checklists, maps, calendars, calculators, flashcards, and quizzes.

Everything you adjust on a canvas flows back to the agent on your next turn — with **zero model-generated HTML or JavaScript**.

### Highlights in `1.2.1`
- **Full Hermes `v0.23.6`, Atlas Desktop & Atlas Portal compatibility**: automatic `::atlas{…}` delivery on interactive API sessions (`atlas-desktop-…`, `atlas:personal:…`, `atlas:bot:…`) plus background notification routing via `ctx.session_viewers()`.
- **Live user draft preservation (`live_state`)**: `atlas_update` and `atlas_export` merge unsaved inline drafts and open workspace edits instead of overwriting user notes, ticks, or edited table cells.
- **Session-compression resilience**: `canvas_link` stores a stable `session_key` alongside `session_id` so `pre_llm_call` keeps notifying the model after Hermes rotates session IDs.
- **Richer interactivity across all 77 blocks**: interactive crosshair + readout bar on `series`, chronological `ISO`/`DD/MM/YYYY` date sorting and `Tab`/`ArrowUp`/`ArrowDown` navigation in `table`, cycle detection and optional milestone `end` dates in `gantt`, natural-language `describeChanges` across all **21 interactive block types**, and a direct **Send changes to the chat** button in `InlineCanvas`.
- **Fast & compact**: accent-insensitive SQLite search (`atlas_casefold`), cached `viewer.html` exports (~20× faster), persistent daemon event-loop thread for plugin RPC, and `desktop/plugin.js` at **~466 KB** (safely under the 512 KB legacy Desktop loader cap).

---

## 2. Installation & Verification

Requires **Hermes Agent `>= 0.21.0`** (`>= 0.23.6` recommended for multi-profile Desktop/Webapp RPC and `/atlas` immediate dispatch). No Node.js or extra Python packages are required.

```sh
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
hermes atlas doctor --live
```

- **Multiple profiles**: install per profile with `hermes -p <profile> plugins install sesantanajr/hermes-atlas-intelligent-ui --enable`.
- **Hermes Desktop & Webapp**: open **Capabilities → Plugins** and enable both switches on the **Atlas Intelligent UI** row (**Agent** + **Desktop**).
- **Explicit `platform_toolsets`**: if configured in `config.yaml`, enable `atlas` (`hermes tools enable atlas --platform cli`).

---

## 3. Where Canvases Run

| Surface | Delivery (`show`) | User experience |
| --- | --- | --- |
| **Hermes Desktop / Webapp** (Desktop switch on) | `file` (`MEDIA:…html`) or `directive` | Live `InlineCanvas` inside the conversation bubble + dedicated **Atlas** sidebar page (library, block catalogue, full workspace). |
| **Atlas Web Portal & Atlas Desktop** (including API bots) | `directive` (`::atlas{id="…" rev="…"}`) | Sandboxed `iframe` (`viewer.html`) with dynamic height fitting (grows and shrinks cleanly), theme/locale sync, local state persistence, and **Send changes**. |
| **Hermes Web Dashboard / `hermes atlas serve`** | `directive` | **Atlas** tab (or standalone loopback app on `127.0.0.1:7331`) with durable Runs API chat (`/v1/runs`) and side-by-side canvas editor (`Ctrl/Cmd+Z`/`Y`, PNG/PDF/CSV/HTML/MD/JSON exports). |
| **CLI / TUI** | `text` | Concise summary; `/atlas show <id>` prints full Markdown. |
| **Telegram / WhatsApp / Discord / Slack** | `text` (+ `MEDIA:` on request) | Clean text reply; ask *"send me the HTML canvas"* to receive the self-contained `~569 KB` interactive page. |

---

## 4. The 9 Categories & 77 Block Types

| Category (`id`) | Count | Block types (`type`) |
| --- | --- | --- |
| **Text & formatting** (`text`) | 9 | `text`, `heading`, `callout`, `quote`, `markdown`, `equation`, `badges`, `facts`, `article` |
| **Layout & organisation** (`layout`) | 7 | `tabs`, `accordion`, `cards`, `columns`, `carousel`, `steps_list`*, `table`* |
| **Forms** (`forms`) | 8 | `form`*, `short_answer`*, `long_answer`*, `number_input`*, `date_picker`*, `date_range`*, `single_choice`*, `multi_choice`* |
| **Interactive controls** (`controls`) | 10 | `checklist`*, `checklist_group`*, `flashcards`*, `toggle`*, `slider`*, `rating`*, `segmented`*, `poll`*, `quiz`*, `timer` |
| **Data visualisation** (`data`) | 18 | `metric`, `chart`, `series`, `donut`, `pie`, `scatter`, `bubble`, `radar`, `heatmap`, `histogram`, `waterfall`, `funnel`, `gauge`, `progress`, `sparkline`, `ranking`, `treemap`, `dashboard` |
| **Media & visual** (`media`) | 5 | `image`, `gallery`, `video`, `audio`, `diagram` |
| **Connected info** (`info`) | 10 | `map`, `places`, `route`, `product`*, `collection`*, `entity`, `bibliography`, `glossary`, `timeline`, `comparison` |
| **Apps & documents** (`apps`) | 6 | `document`*, `code`, `calculator`*, `kanban`*, `decision_tree`*, `budget_planner`* |
| **Planning** (`planning`) | 4 | `gantt`*, `calendar`, `matrix`*, `tree` |

*\* Asterisks mark the **21 block types** with full bidirectional user state tracked in `atlas_get` and summarised by `describeChanges`.*

---

## 5. Agent Tools & Slash Commands

| Tool | Purpose |
| --- | --- |
| `atlas_components` | Browse all 77 blocks, search bilingually (`q`), filter by `category`, or inspect exact JSON schemas + examples (`types=[…]`). |
| `atlas_render` | Validate and store revision `1` of a new canvas (up to 32 blocks), returning surface-specific presentation guidance. |
| `atlas_update` | Apply up to 40 atomic operations (`add_block`, `replace_block`, `remove_block`, `move_block`, `set`, `set_sources`, `set_state`) with `expected_revision` concurrency control while preserving live user drafts. |
| `atlas_get` | Read a canvas (`full`, `outline`, or `text`) including live user edits, notes, added rows, task progress, and block layout. |
| `atlas_list` | Accent-insensitive search across the active profile's canvas library. |
| `atlas_export` | Write self-contained `html`, `markdown`, or `json` to `exports/` and return a `MEDIA:` attachment line. |
| `atlas_resources` | Read-only host disk, RAM, swap, CPU count, and load averages (controlled by `resources_tool`). |

**In-chat commands (`/atlas`)**:
- `/atlas` · `/atlas list [query]` · `/atlas show <id or title> [revision]` · `/atlas export <id or title> [html|md|json]`

**Terminal CLI (`hermes atlas`)**:
- `hermes atlas status | list | show | export | doctor [--live] | migrate | serve`

---

## 6. Frame `postMessage` Protocol (`v1`)

Chat hosts framing `viewer.html` inside `<iframe sandbox="allow-scripts allow-downloads">` exchange `{version: 1, source, type, ...}` messages:
- **Canvas → Host (`source: "atlas-canvas"`)**: `ready`, `height`, `state {canvas, changes, changed}`, `action {text}`, `fullscreen`.
- **Host → Canvas (`source: "atlas-host"`)**: `hello {theme, locale, state}`, `theme`, `export {format: "png"|"pdf"|"csv"|"html"|"json"}`, `reset`.

---

## 7. Security & Storage

- All data stays inside `<HERMES_HOME>/plugin-data/atlas-intelligent-ui/atlas.db` (per-profile SQLite WAL) and `exports/` (60 most recent files). Zero external network calls or telemetry.
- Exported HTML enforces a SHA-256 `script-src` Content-Security-Policy with `default-src 'none'`; CSV exports neutralise spreadsheet formula prefixes (`=`, `+`, `-`, `@`); `SafeMarkdown` strips raw HTML.
