> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Visao-Geral-e-Como-Funciona)**

# Overview & How It Works

**Atlas Intelligent UI** (`v1.2.1`) is a declarative, round-trip generative UI layer for **[Hermes Agent](https://github.com/NousResearch/hermes-agent)**, **Atlas Desktop**, and the **Atlas Web Portal**. Instead of confining the agent to long static Markdown replies, it enables the model to compose **live interactive canvases** out of **77 validated block types** and automatically read back everything the user modifies.

---

## The Full Round-Trip Loop

```mermaid
sequenceDiagram
  participant U as 👤 User
  participant H as 🤖 Hermes Agent / Atlas Bot
  participant S as 💾 SQLite WAL Store (atlas.db)
  participant C as 📊 Live Canvas on Screen

  U->>H: "Build a Q4 M365 rollout dashboard with waves, costs & risks"
  H->>S: atlas_render(validated JSON canvas)
  S-->>C: Native delivery (MEDIA: or ::atlas{id rev})
  U->>C: Edits table cells, adds row, slides Gantt, pins note
  C->>S: Auto-saves live draft (live_state / localStorage)
  U->>H: "Recompute the budget including the row I added"
  S->>H: pre_llm_call hook flags changes + atlas_get reads state
  H->>S: atlas_update(operations, expected_revision) — preserves drafts
  S-->>C: Updates revision live in the conversation
```

![Real Hermes Desktop conversation in English showing live inline canvas, series crosshair, and Send changes to the chat](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-conversation-en.png)

---

## Five Core Pillars

1. **100% Validated Declarative JSON (Zero Model Code)**  
   The LLM never writes HTML, CSS, or JavaScript. Every block validates against strict Pydantic v2 models (`extra="forbid"`), returning actionable valid-field hints whenever a model makes a typo.
2. **Bidirectional Live State (`live_state`)**  
   All **21 interactive block types** (tables, forms, checklists, Gantt charts, 2×2 matrices, Kanban boards, budget planners, calculators, editable documents, polls, quizzes, and controls) capture user edits in real time. In `1.2.1`, `atlas_update` and `atlas_export` automatically merge open user drafts instead of overwriting them.
3. **Native Across Every Surface**  
   Renders inline inside **Hermes Desktop and Webapp**, as a sandboxed `::atlas{…}` frame inside the **Atlas Web Portal and Atlas Desktop** (including specialist API bots), in the **Atlas** tab of the Web Dashboard, as a standalone loopback app (`hermes atlas serve`), and as text summaries or HTML attachments on Telegram, WhatsApp, and Discord.
4. **6 Offline Export Formats**  
   Export anytime as high-DPI **PNG**, paginated A4 **PDF** (with smart whitespace page breaks), Excel-ready **CSV** (UTF-8 BOM + formula neutralisation), single-file **interactive HTML** (`~570 KB`), **Markdown**, or **JSON**.
5. **Zero Dependencies & ~19 ms Startup**  
   Zero extra Node or Python packages to install; every bundle ships pre-compiled and verified in Git.

![Hermes Web Dashboard in English light theme with live canvas](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard-en.png)

---

## Key Upgrades in `1.2.1`

- **Seamless Hermes `v0.23.6`, Atlas Desktop & Atlas Portal integration**: automatic `::atlas{…}` delivery on interactive API sessions, background viewer detection via `session_viewers()`, and duplicate-title suppression inside Atlas Desktop's nested sandbox frame.
- **Session-compression resilience**: `canvas_link` persists a stable `session_key` so `pre_llm_call` keeps notifying the model even after Hermes rotates `session_id`.
- **Smarter interactive blocks**: vertical hover crosshair + readout bar on `series`, chronological date sorting without false sums in `table`, clickable task labels in `gantt`, opaque elevated menus (`--atlas-menu-bg`) without clipping on short cards, and a unified **Send changes to the chat** action across all 4 surfaces.
