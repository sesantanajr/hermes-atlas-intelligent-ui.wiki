> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Superficies-Hermes-e-Atlas)**

# Surfaces: Hermes Agent & Atlas UI (`v1.4.0`)

**Atlas Intelligent UI `1.4.0`** inspects each turn's runtime context (`agent/surfaces.py`) and automatically picks the optimal unclipped delivery format for the active surface — with 100% of features enabled out of the box.

---

## Delivery Matrix by Surface

| Surface | Mode (`show`) | User experience |
| --- | --- | --- |
| **Hermes Desktop / Webapp** (Desktop switch on) | `file` (`MEDIA:…html`) or `directive` | Live `InlineCanvas` inside the reply bubble + **Atlas** sidebar page (reaching any profile over the plugin RPC bridge, `494 KB <= 512 KiB`). |
| **Hermes Desktop** (Desktop switch off) | `file` (`MEDIA:…html`) | File card with an interactive preview of the canvas page. |
| **Atlas Desktop** (`atlas-desktop-…`) | `directive` (`::atlas{id="…" rev="…"}`) | Double-sandboxed frame (`canvas-quadro.html` → `srcdoc`) with Atlas Desktop's native top bar, duplicate-title suppression, and `sandbox`-CSP-proof inline `data:image/` posters. |
| **Atlas Web Portal & Specialist API Bots** (`atlas:personal:…`, `atlas:bot:…`) | `directive` (`::atlas{id="…" rev="…"}`) | Eagerly mounted (`loading="eager"`) sandboxed `iframe` scaling smoothly up to `16,000 px` (`2 MiB` revisions, `1 MiB` state), syncing light/dark themes, and offering **Send changes to Atlas**. |
| **Web Dashboard (`hermes dashboard`) & `hermes atlas serve`** | `directive` (`::atlas{id="…" rev="…"}`) | **Atlas** tab (`379 KB`) or loopback app on `127.0.0.1:7331` with durable Runs API (`/v1/runs`) chat and side-by-side workspace editor. |
| **Terminal (CLI / TUI)** | `text` | Concise summary; `/atlas show <id>` prints full Markdown (including `[badge]` and `highlight`). |
| **Telegram, WhatsApp, Discord, Slack** | `text` (+ `MEDIA:` on request) | Clean text reply (`proactive_visual_routing` stays silent on messaging apps); ask *"send me the HTML canvas"* to receive the self-contained interactive `viewer.html` (`593 KB`). |

---

## 1. Editorial Curations & Live Search on Atlas Portal & Hermes (`v1.4.0`)

In `1.4.0`, curation, leaderboard, comparison, and time-sensitive queries trigger live search first and deliver complete, unclipped multi-block canvases (4-stage auto-resolved `2:3` posters, `badge` pills, `highlight` callouts, unclipped tables up to 30 rows, and compact `bfi.org.uk +3` citation pills):

![2026 editorial curation showcase in Atlas Intelligent UI v1.4.0](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/curation-2026-showcase-en.png)

---

## 2. Hermes Desktop & Hermes Webapp

Inside conversations, `InlineCanvas` auto-saves drafts after `700 ms`, exports in 6 formats, and surfaces **Send changes to the chat** and **Save version** as soon as you make an edit:

![Hermes Desktop conversation in English with live InlineCanvas](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-conversation-en.png)

In the sidebar, the **Atlas** page brings together **Discover**, **My library**, the **77-block catalogue**, and the full workspace editor:

![Hermes Desktop Atlas page in dark theme on v1.4.0](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-atlas-page.png)

---

## 3. Atlas Desktop & Atlas Web Portal

The plugin detects interactive sessions from **Atlas Desktop** and the **Atlas Web Portal** (including API turns via `/v1/chat/completions` and `/v1/runs` carrying `HERMES_SESSION_KEY`), while keeping `show: "text"` on automated background probes.

### Atlas Desktop (`Hermes 1.0.0`, nested sandbox frame with single clean title)
![Atlas Desktop window framing a FinOps simulator and Waterfall chart](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/atlas-desktop-chat.png)

### Atlas Web Portal (dark & light themes)
| Dark theme | Light theme |
| --- | --- |
| ![Atlas Web Portal in dark theme](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-dark.png) | ![Atlas Web Portal in light theme](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-light.png) |

---

## 4. Hermes Web Dashboard (`Atlas` Tab)

Inherits every palette and typography token from Hermes's web dashboard:

| Light Dashboard theme (English, `v1.4.0`) | Dark Emerald Dashboard theme (PT-BR, `v1.4.0`) |
| --- | --- |
| ![Web Dashboard in English light theme](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard-en.png) | ![Web Dashboard in dark emerald theme](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard.png) |
