> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Visao-Geral-e-Como-Funciona)**

# Overview & How It Works (`v2.0.0`)

**Atlas Intelligent UI 2.0.0** brings 80 block types to Hermes Agent and the Atlas interfaces. The agent can read a canvas and use your edits in later turns. [See integration coverage for Hermes 1.0.0 through 1.0.8](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/docs/COMPATIBILITY.md).

---

## Using the studio

Open **Atlas → Discover → Open template** to compare eight weeks of deliveries against a target. **Combine blocks** keeps your selections in order across searches. A canvas holds up to 32 blocks.

- Use the block menu to edit data, duplicate a block or remove it. The JSON tab checks your document before applying changes.
- Choose **Present** and use the arrow keys to move between blocks. Chart controls remain interactive.
- If another window changes your draft, Atlas refuses a stale save. Export your local work to JSON before reopening the latest version.

[Download the 80-block gallery](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/releases/download/v2.0.0/Atlas-2.0.0-Galeria.html) and open the HTML file in a browser. The Portuguese gallery exports the sample and each of its nine categories as JSON for your library. Local gallery edits last until you reload the page.

![Atlas workspace and interactive template in Portuguese](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/studio-2.png)

## Editorial curations and search

![ChatGPT-grade 2026 movie curation with 4-stage auto-resolved 2:3 posters, streaming badges, editorial highlights, bfi.org.uk +3 source badge, and an unclipped 15-film leaderboard](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/curation-2026-showcase-en.png)

---

## The Full Round-Trip Loop

```mermaid
sequenceDiagram
  participant U as 👤 User
  participant I as ⚡ pre_llm_call Hook (intent.py + changes.py)
  participant H as 🤖 Hermes Agent v1.0 / Atlas Bot
  participant S as 💾 SQLite WAL Store + thumbnails.py (4-stage)
  participant C as 📊 Unclipped Live Canvas

  U->>I: "Best 2026 movies released so far" or "Build a Q4 M365 dashboard"
  I->>H: Proactive guidance: run live search + compose complete multi-block canvas
  H->>S: atlas_render(validated JSON canvas)
  S->>S: Resolves 2:3 posters in 4 stages & inlines compact WebP (0 LLM base64 tokens)
  S-->>C: Native unclipped delivery (MEDIA: or ::atlas{id rev})
  U->>C: Edits table cells, adds row, slides Gantt, pins note
  C->>S: Auto-saves live draft (live_state / localStorage)
  U->>I: "Recompute the budget including the row I added"
  I->>H: Injects compact edit diff + atlas_get reads state cleanly
  H->>S: atlas_update(patch_block / operations, expected_revision) — preserves drafts
  S-->>C: Updates revision live in the conversation
```

![Real Hermes Desktop conversation in English showing live inline canvas, series crosshair, and Send changes to the chat](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-conversation-en.png)

---

## What reaches the agent

The `pre_llm_call` hook can suggest a chart or another visualization and flag requests for current data. Execution depends on the model, the available tools and the active profile.

Atlas validates the document before saving. The agent can read draft changes with `atlas_get` and `view="changes"`. Export HTML to share an interactive canvas with someone who does not have Hermes.


![Hermes Web Dashboard in English light theme with live canvas](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard-en.png)
