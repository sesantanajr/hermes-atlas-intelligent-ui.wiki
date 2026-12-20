> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Instalacao-e-Inicio-Rapido)**

# Installation, Updating & Quick Start (`v2.0.0`)

The Hermes plugin manager installs Atlas 2.0.0 with prebuilt interfaces. The first installation may take a few minutes while Hermes prepares the environment. Use the same profile when installing, enabling and opening the plugin.

---

## 1. Requirements

| Component | Version | Notes |
| --- | --- | --- |
| **Hermes Agent** | `>= 0.21.0` | [Integration tests from 1.0.0 through 1.0.8](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/docs/COMPATIBILITY.md) |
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

# Update existing installations to v2.0.0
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

## 4. Check the installation

```sh
hermes plugins doctor atlas-intelligent-ui --ci
hermes atlas doctor
```

Look for version 2.0.0, seven tools, one hook and 80 valid examples. These checks read the active profile. If you have configured a gateway, `hermes atlas doctor --live` also checks its connection. Open **Atlas → Discover → Open template** and save a revision to check the library.

## 5. First Prompts to Try

- *"Best 2026 movies released so far — show the full ranking and your top recommendations."*
- *"Build an executive Q4 Microsoft 365 rollout dashboard with KPIs, weekly pace vs. target, Gantt waves, department licensing costs, and cutover risks."*
- *"Create a monthly Cloud FinOps reservation simulator capped at $45k, a waterfall breakdown, and a sprint Kanban board."*
- *"Compare Claude Opus, GPT-5, and Gemini 2.5 side by side with a complete table, multi-axis radar, and workload recommendations."*
