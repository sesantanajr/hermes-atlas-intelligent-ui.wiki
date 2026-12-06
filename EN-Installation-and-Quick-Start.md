> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Instalacao-e-Inicio-Rapido)**

# Installation & Quick Start

**Atlas Intelligent UI** installs in seconds through the Hermes Agent plugin manager — no `npm` or extra Python dependencies are required on the target machine.

---

## 1. Requirements

| Component | Version | Notes |
| --- | --- | --- |
| **Hermes Agent** | `>= 0.21.0` | **`>= 0.23.6`** recommended for multi-profile Desktop/Webapp RPC and immediate `/atlas` dispatch (`busy_policy="dispatch"`). |
| **Python (Hermes's)** | `3.11` – `3.14` | Uses standard-library `sqlite3` plus `pydantic`, `fastapi`, `httpx`, and `uvicorn` already bundled with Hermes. |
| **Node.js** | Not required | Needed only for local development builds (`Node 22+`). |

---

## 2. Install on One or Multiple Profiles

```sh
# Default profile (~/.hermes)
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable

# Named Hermes profiles (each profile has its own plugins and isolated SQLite library)
hermes -p atlas-ai plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
hermes -p atlas-code plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
```

---

## 3. Enable on Each Surface

### Hermes Desktop & Hermes Webapp
1. Open **Capabilities → Plugins**.
2. On the **Atlas Intelligent UI** row, turn **both switches on**:
   - **Agent**: enables the 7 `atlas_*` tools, `/atlas` command, `pre_llm_call` hook, and skill.
   - **Desktop**: enables live inline canvases in conversations and the **Atlas** sidebar page.
3. Click **Rescan** if Desktop was already open when you installed from the terminal.

![Hermes Desktop Atlas page connected live in dark theme](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-atlas-page.png)

### Atlas Web Portal & Atlas Desktop
Zero extra client configuration: once the plugin is enabled on the bot's profile (`atlas-ai`, `default`, etc.), every `::atlas{id="…" rev="…"}` directive automatically mounts a live sandboxed canvas frame.

### Web Dashboard (`hermes dashboard`)
Reload your browser to see the **Atlas** tab (if running via `systemd`, restart `hermes-dashboard.service` once).

### Explicit `platform_toolsets`
If your `config.yaml` specifies explicit per-platform toolset lists, enable `atlas`:

```sh
hermes tools enable atlas --platform cli
```

---

## 4. Verify Health (`doctor --live`)

```sh
hermes plugins doctor atlas-intelligent-ui
hermes atlas doctor --live
```

All **13 checks** should report `[ok]`:

```text
Atlas Intelligent UI 1.2.1 diagnostics
  [ok] versions: 1.2.1 in hermes_atlas, plugin.yaml, dashboard/manifest.json, package.json
  [ok] plugin files: 6 entry files present
  [ok] built assets: standalone app and HTML export available
  [ok] declared tools: 7 tools declared and registered
  [ok] python libraries: pydantic, fastapi, httpx and uvicorn importable
  [ok] block catalogue: 77 block types, every example validates
  [ok] library: 0 canvases in .../plugin-data/atlas-intelligent-ui/atlas.db
  [ok] earlier install: nothing left from hermes-atlas
  [ok] install record: HEAD matches .install-metadata.json
  [ok] desktop extension: reconciled in .../desktop-plugins/atlas-intelligent-ui
  [ok] hermes reach: plugin RPC and turn client available: every profile, every chat app
  [ok] toolset: atlas is offered on every platform with an explicit list
  [ok] hermes gateway: connected, model Atlas
```

---

## 5. First Prompts to Try

- *"Build an executive Q4 Microsoft 365 rollout dashboard with KPIs, weekly pace vs. target, Gantt waves, department licensing costs, and cutover risks."*
- *"Create a monthly Cloud FinOps reservation simulator capped at $45k, a waterfall breakdown, and a sprint Kanban board."*
- *"Compare three business laptops side by side with a searchable table, scores, and a recommendation."*
- *"Make a study calendar for the AZ-104 exam with flashcards and an explained quiz."*
