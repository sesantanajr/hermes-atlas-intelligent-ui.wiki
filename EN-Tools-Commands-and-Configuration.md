> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Ferramentas-Comandos-e-Configuracao)**

# Tools, Commands & Configuration

Complete operational reference for **Atlas Intelligent UI**: the 7 agent tools, `/atlas` and `hermes atlas` commands, configuration options, multi-profile SQLite storage, and all 13 `doctor --live` checks.

---

## 1. The 7 Agent Tools (`toolset: atlas`)

Together, all 7 tool schemas consume only ~1,800 tokens. Any validation error reports the exact block path and valid fields so the model self-corrects on the next call.

| Tool | Key parameters | Behaviour |
| --- | --- | --- |
| `atlas_components` | `type`, `types` (up to 6), `q`, `category` | Lists all 77 blocks, searches bilingually with synonyms (`flowchart`, `schedule`, `budget`…), or returns exact JSON Schema + working example. |
| `atlas_render` | `canvas: {title, description?, blocks, sources?}` | Validates, stores revision `1`, links `session_id` + `session_key`, and returns surface guidance (`file`, `directive`, or `text`). Also accepts unwrapped `{title, blocks}`. |
| `atlas_update` | `id`, `expected_revision`, `operations` (up to 40) | Incrementally updates a canvas while preserving live user drafts (`live_state`). Operations: `add_block`, `replace_block`, `remove_block`, `move_block`, `set`, `set_sources`, `set_state`. |
| `atlas_get` | `id`, `revision?`, `view` (`full`\|`outline`\|`text`), `blocks?` | Reads the canvas merged with the user's current state (`cells`, `added_rows`, `note`, `progress`, `checked`, `fields`, `quadrants`, and layout). |
| `atlas_list` | `q?`, `limit?`, `offset?` | Accent-insensitive title search (`atlas_casefold`) across the active profile's library. |
| `atlas_export` | `id`, `revision?`, `format` (`html`\|`markdown`\|`json`) | Writes the export (including live drafts) to `exports/` and returns a `MEDIA:<path>` line. |
| `atlas_resources` | *(none)* | Read-only check of root disk, available RAM, swap, CPU count, and 1/5/15m load averages. |

---

## 2. In-Chat `/atlas` & Terminal `hermes atlas`

### In any conversation (`/atlas`, registered with `busy_policy="dispatch"` on Hermes `0.23+`)
```text
/atlas                                        library summary and recent canvases
/atlas list [query]                           accent-insensitive title search
/atlas show <id or title> [revision]          print full Markdown (handles titles ending in a year, e.g. "Budget 2026")
/atlas export <id or title> [html|md|json]    export and attach file
```

### In a terminal (`hermes atlas` or `hermes -p <profile> atlas`)
```sh
hermes atlas status                       # version, database path, and canvas count
hermes atlas list [query]                 # search the profile's library
hermes atlas show <id or title> [rev]     # print the canvas as Markdown
hermes atlas export <id> [html|md|json]   # write export and print file path
hermes atlas doctor [--live] [--json]     # read-only diagnostics (13 checks with --live)
hermes atlas migrate                      # migrate library & settings from 1.0 (hermes-atlas)
hermes atlas serve [--port 7331]          # start standalone loopback app on 127.0.0.1
```

---

## 3. Configuration (`hermes plugins config atlas-intelligent-ui`)

| Option | Default | Values | Effect |
| --- | --- | --- | --- |
| `reply_style` | `auto` | `auto`, `file`, `directive`, `text` | Controls how canvases enter replies (`auto` adapts automatically to each surface). |
| `context_hints` | `true` | `true`, `false` | Injects a one-time `pre_llm_call` note when the user modifies a canvas created in that session. |
| `resources_tool` | `true` | `true`, `false` | Enables or hides the `atlas_resources` tool. |
| `locale` | `auto` | `auto`, `pt-BR`, `en` | Language for `/atlas`, `hermes atlas`, and exports (`auto` follows Hermes/host). |

To enable the **built-in chat** inside the Web Dashboard tab and `hermes atlas serve`, set `API_SERVER_ENABLED=true` and `API_SERVER_KEY=<secret>` in the profile's `.env` (default URL `http://127.0.0.1:8642/v1` or `/p/<profile>/v1`).

---

## 4. All 13 Checks of `hermes atlas doctor --live`

1. **`versions`** — matching version across `hermes_atlas`, `plugin.yaml`, `dashboard/manifest.json`, and `package.json`.
2. **`plugin files`** — presence of all 6 required entry files.
3. **`built assets`** — presence of standalone web assets and `viewer.html`.
4. **`declared tools`** — exact match between `provides_tools` and registered Python schemas.
5. **`python libraries`** — importability of `pydantic >= 2`, `fastapi`, `httpx`, and `uvicorn`.
6. **`block catalogue`** — live validation of all 77 catalogue examples against Pydantic schemas.
7. **`library`** — read-only SQLite integrity check (`PRAGMA quick_check` via `?mode=ro`).
8. **`earlier install`** — checks for leftover `hermes-atlas` folders or config entries.
9. **`install record`** — matches `.git/HEAD` against `plugins/.install-metadata.json`.
10. **`desktop extension`** — SHA-256 match between `desktop/plugin.js` and `desktop-plugins/atlas-intelligent-ui/plugin.js`.
11. **`hermes reach`** — availability of `register_rpc` and `turn_client` in the installed Hermes release.
12. **`toolset`** — confirms `atlas` is included in explicit `platform_toolsets` lists.
13. **`hermes gateway` (`--live`)** — live `/v1/capabilities` check confirming durable Runs support.
