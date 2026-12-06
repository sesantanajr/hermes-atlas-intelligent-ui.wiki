> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Superficies-Hermes-e-Atlas)**

# Surfaces: Hermes Agent & Atlas UI

**Atlas Intelligent UI** inspects each turn's runtime context (`agent/surfaces.py`) and automatically picks the optimal delivery format for the active surface.

---

## Delivery Matrix by Surface

| Surface | Mode (`show`) | User experience |
| --- | --- | --- |
| **Hermes Desktop / Webapp** (Desktop switch on) | `file` (`MEDIA:…html`) or `directive` | Live `InlineCanvas` inside the reply bubble + **Atlas** sidebar page (reaching any profile over the plugin RPC bridge). |
| **Hermes Desktop** (Desktop switch off) | `file` (`MEDIA:…html`) | File card with an interactive preview of the canvas page. |
| **Atlas Desktop** (`atlas-desktop-…`) | `directive` (`::atlas{id="…" rev="…"}`) | Double-sandboxed frame (`canvas-quadro.html` → `srcdoc`) with Atlas Desktop's native top bar and automatic duplicate-title suppression. |
| **Atlas Web Portal & Specialist API Bots** (`atlas:personal:…`, `atlas:bot:…`) | `directive` (`::atlas{id="…" rev="…"}`) | Sandboxed `iframe` that dynamically grows and shrinks its height, syncs light/dark themes, and offers **Send changes to Atlas**. |
| **Web Dashboard (`hermes dashboard`) & `hermes atlas serve`** | `directive` (`::atlas{id="…" rev="…"}`) | **Atlas** tab (or loopback app on `127.0.0.1:7331`) with durable Runs API (`/v1/runs`) chat and side-by-side workspace editor. |
| **Terminal (CLI / TUI)** | `text` | Concise summary; `/atlas show <id>` prints full Markdown. |
| **Telegram, WhatsApp, Discord, Slack** | `text` (+ `MEDIA:` on request) | Clean text reply; ask *"send me the HTML canvas"* to receive the self-contained interactive `viewer.html`. |

---

## 1. Hermes Desktop & Hermes Webapp

Inside conversations, `InlineCanvas` auto-saves drafts after `700 ms`, exports in 6 formats, and surfaces **Send changes to the chat** and **Save version** as soon as you make an edit:

![Hermes Desktop conversation in English with live InlineCanvas](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-conversation-en.png)

In the sidebar, the **Atlas** page brings together **Discover**, **My library**, the **77-block catalogue**, and the full workspace editor:

![Hermes Desktop Atlas page in dark theme](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-atlas-page.png)

---

## 2. Atlas Desktop & Atlas Web Portal

In `1.2.1`, the plugin detects interactive sessions from **Atlas Desktop** and the **Atlas Web Portal** (including API turns via `/v1/chat/completions` and `/v1/runs` carrying `HERMES_SESSION_KEY`), while keeping `show: "text"` on automated background probes.

### Atlas Desktop (nested sandbox frame with single clean title)
![Atlas Desktop window framing a FinOps simulator and Waterfall chart](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/atlas-desktop-chat.png)

### Atlas Web Portal (dark & light themes)
| Dark theme | Light theme |
| --- | --- |
| ![Atlas Web Portal in dark theme](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-dark.png) | ![Atlas Web Portal in light theme](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-light.png) |

---

## 3. Hermes Web Dashboard (`Atlas` Tab)

Inherits every palette and typography token from Hermes's web dashboard:

| Light Dashboard theme (English) | Dark Emerald Dashboard theme (PT-BR) |
| --- | --- |
| ![Web Dashboard in English light theme](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard-en.png) | ![Web Dashboard in dark emerald theme](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard.png) |
