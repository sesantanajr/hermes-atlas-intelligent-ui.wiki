> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Visao-Geral-e-Como-Funciona)**

# Overview & How It Works (`v1.4.0`)

**Atlas Intelligent UI** (`v1.4.0`) is the proactive, declarative, round-trip generative UI layer for **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** (`v0.21+` through **`v1.0.0`**), **Atlas Desktop**, and the **Atlas Web Portal**. Instead of confining the agent to static walls of Markdown, broken external poster links, or clipped tables, it composes **complete, unclipped interactive canvases** out of **77 validated block types** — with **100% of features active by default** — and reads back everything the user modifies.

---

## `v1.4.0` Showcase: ChatGPT-Grade Editorial Curations & Live Search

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
  I->>H: Proactive guidance (< 0.15 ms): run live search + compose complete multi-block canvas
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

## Six Core Pillars in `v1.4.0`

1. **100% Features Enabled Out of the Box + Proactive Router (`intent.py`)**  
   In `< 0.15 ms` (pure stdlib), `pre_llm_call` classifies curations/rankings, comparisons, itineraries/plans, KPI dashboards, calculators, and current-year freshness queries (`2025`–`2029`, *"released so far"*), steering the model to run live search before building the canvas — even on the very first turn of a brand-new profile.
2. **4-Stage Universal Poster & Artwork Engine (`thumbnails.py`)**  
   Resolves real artwork and heals dead links via Wikimedia PT/EN (`pilicense=any`), Apple iTunes Search (BR/US), OpenLibrary Covers, and local SearXNG, converting verified images into compact WebP/PNG `data:image/` (`<= 96 KB` per item, dedicated `768 KB` storage budget in `Store`, and `0` base64 tokens sent to the LLM).
3. **Whole, Unclipped 77 Blocks Across Every Surface**  
   Tables render up to **30 rows whole** with zero inner scrollbars; `collection` cards support `highlight` strips, `badge` pills (*Prime Video*, *Theatres · IMAX*), `*italic*`/`**bold**` emphasis, and rank deduplication; sources appear in a compact `bfi.org.uk +3` pill; framed canvases in Atlas Web scale up to `16,000 px` (`2 MiB`).
4. **100% Validated Declarative JSON & Zero Retries**  
   The LLM never writes HTML, CSS, or JS. A zero-retry normalizer heals common field aliases before strict Pydantic v2 (`extra="forbid"`) validation.
5. **Bidirectional Live State (`live_state`) Across 21 Interactive Blocks**  
   `atlas_update` (with `patch_block`) and `atlas_export` automatically preserve open user drafts, and `session_key` bindings survive session compression.
6. **6 Offline Export Formats & ~19 ms Startup**  
   Export anytime as **PNG**, **A4 PDF**, **Excel CSV**, **single-file interactive HTML (`593 KB`)**, **Markdown**, or **JSON**, with zero extra Node or Python dependencies.

![Hermes Web Dashboard in English light theme with live canvas](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard-en.png)
