> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Instalacao-e-Inicio-Rapido)**

# Installation, Updating & Quick Start (`v1.4.0`)

**Atlas Intelligent UI `1.4.0`** installs in seconds through the Hermes Agent plugin manager — no `npm` or extra Python dependencies are required on the target machine, and **100% of features ship enabled out of the box**.

---

## 1. Requirements

| Component | Version | Notes |
| --- | --- | --- |
| **Hermes Agent** | `>= 0.21.0` | Fully validated on **Hermes Agent `v1.0.0`** (*The Olympus Release*) and `v0.23.6+` (multi-profile Desktop/Webapp RPC and immediate `/atlas` dispatch via `busy_policy="dispatch"`). |
| **Python (Hermes's)** | `3.11` – `3.14` | Uses standard-library `sqlite3` plus `pydantic`, `fastapi`, `httpx`, and `uvicorn` bundled with Hermes (plus optional `Pillow` for smaller inline WebP thumbnails). |
| **Node.js** | Not required | Needed only for local development builds of `src/` (`Node 22+`). |

---

## 2. Install or Update Across One or Multiple Profiles

```sh
# Install on the default profile (~/.hermes)
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable

# Install on named Hermes profiles (ALWAYS use a real Git install per profile — never symlinks!)
hermes -p atlas-ai plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
hermes -p atlas-code plugins install sesantanajr/hermes-atlas-intelligent-ui --enable

# Update existing installations to v1.4.0
hermes plugins update atlas-intelligent-ui
hermes -p atlas-ai plugins update atlas-intelligent-ui
```

> **Important — Why you must never symlink `plugins/` across profiles:**  
> Hermes's official updater (`hermes plugins update`) **refuses to update any symlinked plugin folder**, failing with:  
> `Error: Plugin 'atlas-intelligent-ui' is a link to ..., outside the plugins directory, and Hermes does not change files there.`  
> If an older profile used a symlink, simply remove the symlink (`rm ~/.hermes/profiles/<profile>/plugins/atlas-intelligent-ui` — your `plugin-data/` library stays untouched!) and run `hermes -p <profile> plugins install sesantanajr/hermes-atlas-intelligent-ui --enable`.

---

## 3. Enable on Each Surface

### Hermes Desktop & Hermes Webapp
1. Open **Capabilities → Plugins**.
2. On the **Atlas Intelligent UI** row, turn **both switches on**:
   - **Agent**: enables the 7 `atlas_*` tools, `/atlas` command, proactive `pre_llm_call` hook, 4-stage poster engine, and skill.
3. **Desktop**: enables live inline canvases in conversations and the **Atlas** sidebar page.
4. Click **Rescan** if Desktop was already open when you installed or updated from the terminal.

![Hermes Desktop Atlas page connected live in dark theme on v1.4.0](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-atlas-page.png)

### Atlas Web Portal & Atlas Desktop
Zero extra client configuration: once the plugin is enabled on the bot's profile (`atlas-ai`, `default`, etc.), every `::atlas{id="…" rev="…"}` directive automatically mounts an eager, unclipped sandboxed canvas frame (scaling up to `16,000 px`).

### Web Dashboard (`hermes dashboard`)
Reload your browser to see the **Atlas** tab (if running via `systemd`, restart `hermes-dashboard.service` once).

### Explicit `platform_toolsets`
If your `config.yaml` specifies explicit per-platform toolset lists, enable `atlas`:

```sh
hermes tools enable atlas --platform cli
```

---

## 4. Verify Health (`doctor --live` — 14 Checks)

```sh
hermes plugins doctor atlas-intelligent-ui
hermes atlas doctor --live
```

All **14 checks** should report `[ok]`:

```text
Atlas Intelligent UI 1.4.0 diagnostics
  [ok] versions: 1.4.0 in hermes_atlas, plugin.yaml, dashboard/manifest.json, package.json
  [ok] plugin files: 6 entry files present
  [ok] built assets: standalone app and HTML export available
  [ok] declared tools: 7 tools declared and registered
  [ok] python libraries: pydantic, fastapi, httpx and uvicorn importable
  [ok] block catalogue: 77 block types, every example validates
  [ok] library: 12 canvases in .../plugin-data/atlas-intelligent-ui/atlas.db
  [ok] earlier install: nothing left from hermes-atlas
  [ok] install record: HEAD matches .install-metadata.json
  [ok] desktop extension: reconciled in .../desktop-plugins/atlas-intelligent-ui
  [ok] profile fleet: 11 profiles aligned on 1.4.0
  [ok] hermes reach: plugin RPC and turn client available: every profile, every chat app
  [ok] toolset: atlas is offered on every platform with an explicit list
  [ok] hermes gateway: connected, model Atlas
```

---

## 5. First Prompts to Try

- *"Best 2026 movies released so far — show the full ranking and your top recommendations."*
- *"Build an executive Q4 Microsoft 365 rollout dashboard with KPIs, weekly pace vs. target, Gantt waves, department licensing costs, and cutover risks."*
- *"Create a monthly Cloud FinOps reservation simulator capped at $45k, a waterfall breakdown, and a sprint Kanban board."*
- *"Compare Claude Opus, GPT-5, and Gemini 2.5 side by side with a complete table, multi-axis radar, and workload recommendations."*
