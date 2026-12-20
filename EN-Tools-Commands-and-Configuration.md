> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Ferramentas-Comandos-e-Configuracao)**

# Tools, Commands & Configuration (`v2.0.0`)

Atlas registers seven tools. The five switches default to enabled. Language and reply style default to automatic selection.

---

Use `atlas_components(format="plan", q="weekly pivot table")` to request up to three relevant shapes. Use `atlas_get(id="CANVAS_ID", view="changes")` to read just the draft changes. `atlas_update` requires a base revision and checks for concurrent user edits.

## 1. The 7 Agent Tools (`toolset: atlas`)

Atlas normalizes known aliases. If validation fails, check the reported field path and request the accepted shape with `atlas_components`.

| Tool | Key parameters | Behaviour |
| --- | --- | --- |
| `atlas_components` | `type`, `types` (up to 6), `format`, `q`, `category` | Lists all 80 blocks, searches bilingually with synonyms, or returns compact `shape` signatures (~93% smaller than raw JSON Schema) + working examples. |
| `atlas_render` | `canvas: {title, description?, blocks, sources?}` | Auto-resolves/heals `2:3` posters on `collection` & `entity` (4-stage inline WebP/PNG), validates, stores revision `1` (`256 KB` prose / up to `768 KB` with inline posters), links `session_id` + `session_key`, and returns surface guidance (`file`, `directive`, or `text`). |
| `atlas_update` | `id`, `expected_revision`, `operations` (up to 40) | Incrementally updates a canvas while preserving live user drafts (`live_state`). Operations: **`patch_block`** (merges fields / appends rows without resending the whole block), `add_block`, `replace_block`, `remove_block`, `move_block`, `set`, `set_sources`, `set_state`. |
| `atlas_get` | `id`, `revision?`, `view` (`full`\|`outline`\|`text`\|`changes`), `blocks?` | Reads the canvas merged with the user's current state (`cells`, `added_rows`, `note`, `progress`, `checked`, `fields`, `quadrants`, and layout), stripping base64 posters to `[inline-poster]` (`0` wasted tokens). |
| `atlas_list` | `q?`, `limit?`, `offset?` | Accent-insensitive title search (`atlas_casefold`) across the active profile's library. |
| `atlas_export` | `id`, `revision?`, `format` (`html`\|`markdown`\|`json`) | Writes the export (including live drafts and inline posters) to `exports/` and returns a `MEDIA:<path>` line. |
| `atlas_resources` | *(none)* | Read-only check of root disk, available RAM, swap, CPU count, and 1/5/15m load averages. |

---

## 2. In-Chat `/atlas` & Terminal `hermes atlas`

### In any conversation (`/atlas`, registered with `busy_policy="dispatch"` on Hermes `0.23+` / `1.0`)
```text
/atlas                                        library summary and recent canvases
/atlas list [query]                           accent-insensitive title search
/atlas show <id or title> [revision]          print full Markdown (handles titles ending in a year, e.g. "Movies 2026")
/atlas export <id or title> [html|md|json]    export and attach file
```

### In a terminal (`hermes atlas` or `hermes -p <profile> atlas`)
```sh
hermes atlas status                       # version, database path, and canvas count
hermes atlas list [query]                 # search the profile's library
hermes atlas show <id or title> [rev]     # print the canvas as Markdown
hermes atlas export <id> [html|md|json]   # write export and print file path
hermes atlas doctor [--live] [--json]     # read-only diagnostics (14 checks with --live)
hermes atlas migrate                      # migrate library & settings from 1.0 (hermes-atlas)
hermes atlas serve [--port 7331]          # start standalone loopback app on 127.0.0.1
```

---

## 3. Configuration (`hermes plugins config atlas-intelligent-ui`)

| Option | Default | Values | Effect |
| --- | :---: | --- | --- |
| `proactive_visual_routing` | `true` | `true`, `false` | Proactive visual & live-search intent hints in `pre_llm_call` on canvas-capable surfaces. |
| `auto_thumbnails` | `true` | `true`, `false` | 4-stage automatic poster/cover resolution (Wikimedia, Apple iTunes, OpenLibrary, SearXNG) and dead-URL healing for `collection` and `entity`. |
| `inline_thumbnails` | `true` | `true`, `false` | Converts resolved thumbnails into compact WebP/PNG `data:image/` (`<= 96 KB`) proof against `sandbox` CSP and offline exports. |
| `context_hints` | `true` | `true`, `false` | Injects a one-time `pre_llm_call` note when the user modifies a canvas created in that session. |
| `resources_tool` | `true` | `true`, `false` | Enables or hides the read-only `atlas_resources` tool. |
| `reply_style` | `auto` | `auto`, `file`, `directive`, `text` | Controls how canvases enter replies (`auto` adapts automatically to each surface). |
| `locale` | `auto` | `auto`, `pt-BR`, `en` | Language for `/atlas`, `hermes atlas`, and exports (`auto` follows Hermes/host). |

---

## 4. All 14 Checks of `hermes atlas doctor --live`

1. **`versions`** — matching `2.0.0` across `hermes_atlas`, `plugin.yaml`, `dashboard/manifest.json`, and `package.json`.
2. **`plugin files`** — presence of all 6 required entry files.
3. **`built assets`** — presence of standalone web assets and `viewer.html`.
4. **`declared tools`** — exact match between `provides_tools` and registered Python schemas.
5. **`python libraries`** — importability of `pydantic >= 2`, `fastapi`, `httpx`, and `uvicorn`.
6. **`block catalogue`** — live validation of all 80 catalogue examples against Pydantic schemas.
7. **`library`** — read-only SQLite integrity check (`PRAGMA quick_check` via `?mode=ro`).
8. **`earlier install`** — checks for leftover `hermes-atlas` folders or config entries.
9. **`install record`** — matches `.git/HEAD` against `plugins/.install-metadata.json` and detects symlinks that block `hermes plugins update`.
10. **`desktop extension`** — SHA-256 match between `desktop/plugin.js` and `desktop-plugins/atlas-intelligent-ui/plugin.js`.
11. **`profile fleet`** — checks version, `.git/HEAD`, `.install-metadata.json`, and symlink absence across all Hermes profiles (`default` + `profiles/*`).
12. **`hermes reach`** — availability of `register_rpc` and `turn_client` in the installed Hermes release.
13. **`toolset`** — confirms `atlas` is included in explicit `platform_toolsets` lists.
14. **`hermes gateway` (`--live`)** — live `/v1/capabilities` check confirming durable Runs support.
