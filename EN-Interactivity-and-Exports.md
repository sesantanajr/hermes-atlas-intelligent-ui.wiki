> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Interatividade-e-Exportacao)**

# Interactivity, Round-Trip & Exports (`v2.0.0`)

An **Atlas Intelligent UI `2.0.0`** canvas acts as a shared, **unclipped** workbench between you and the agent. Every visual adjustment is typed, validated, and preserved.

---

## 1. Universal Block Controls & Unclipped Layout (`BlockChrome`)

- **Zero premature inner clipping (`v2.0.0`)**: tables display up to **30 rows completely whole** without inner scrollbars; editorial collections showcase auto-resolved `2:3` inline posters, `badge` pills, `highlight` callout strips, and compact header citation pills (`bfi.org.uk +3`).
- **Drag or keyboard reorder**: move any block with its drag handle or the arrow keys.
- **Half or full width (`state.width`)**: place KPIs, charts, or checklists side by side (`half`) or across the full row (`full`).
- **Personal notes (`state.note`)**: pin decisions, approvals, or constraints to any card (`Ctrl+Enter` saves).
- **Fold / Unfold & Accent-insensitive filter**: on canvases with 4+ blocks, search across titles, notes, and cells in real time.
- **Undo / Redo**: `Ctrl/Cmd+Z` and `Ctrl/Cmd+Y` inside the workspace pane.

| Live crosshair & readout bar on `series` | Task progress (`85%`) & pinned note on `gantt` |
| --- | --- |
| ![Series chart with vertical hover crosshair and readout bar](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-series.png) | ![Gantt chart with progress slider and personal note](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-gantt-note.png) |
| **Accent-insensitive quick search + added table row** | **Opaque elevated block menu & smart column totals** |
| ![Live block filter isolating the edited table](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-filter.png) | ![Editable table with open block menu and column sums](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-table.png) |
| **FinOps mini-apps (`budget_planner` + `waterfall` + `kanban`)** | **Draggable 2×2 Priority Matrix (`matrix`)** |
| ![Budget planner, waterfall chart, and Kanban board](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-finops-apps.png) | ![Risk matrix with draggable cards](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-matrix.png) |

![Monthly operational calendar with event detail card open](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-calendar.png)

---

## 2. Block interaction state

Use `atlas_get` with `view="changes"` to read edits to the current draft without sending the whole document.

| Category | Block types (`type`) | State returned to the agent |
| --- | --- | --- |
| **Layout** | `table`, `steps_list` | Edited cells (`cells`), appended rows (`added_rows`), and completed steps (`checked`). |
| **Analytics** | `pivot`, `dumbbell`, `scorecard`, `dashboard` | Axes and aggregation, signed change order, weights and period. |
| **Forms** | `form`, `short_answer`, `long_answer`, `number_input`, `date_picker`, `date_range`, `single_choice`, `multi_choice` | Text answers, numbers, dates/ranges, and selected options (`fields`, `value`, `number`, `selected`). |
| **Controls** | `checklist`, `checklist_group`, `flashcards`, `toggle`, `slider`, `rating`, `segmented`, `poll`, `quiz` | Ticked items, mastered cards, switches, sliders, star ratings, votes, and graded quiz answers. |
| **Connected info** | `product`, `collection` | Selected product variant and items chosen for side-by-side comparison. |
| **Apps** | `document`, `calculator`, `kanban`, `decision_tree`, `budget_planner` | Edited document body, calculator inputs, task columns, decision path, and item quantities. |
| **Planning** | `gantt`, `matrix` | Per-task completion percentage (`progress`) and quadrant placement (`quadrants`). |

---

## 3. Sending Changes Back to the Agent

Across all four interactive surfaces (`InlineCanvas`, `CanvasPane`, Atlas Web Portal, and Atlas Desktop), clicking **Send changes to the chat / Atlas** writes a structured summary into your composer for review before sending:

![Structured summary of user edits placed in the chat message box](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-changes.png)

Even if you don't click the button, backend-connected surfaces (`InlineCanvas` and workspace) automatically notify the agent on your next turn through the `pre_llm_call` hook, and `atlas_update` (with `patch_block`) updates the canvas without overwriting your drafts!

---

## 4. 6 Offline Export Formats

| Format | `2.0.0` technical highlights |
| --- | --- |
| **Interactive HTML (`~605 KiB`)** | Single self-contained `viewer.html` carrying your current edits and inline WebP `data:image/` posters, SHA-256 CSP, and zero network calls. |
| **PNG** | High-DPI vector capture that expands scrollable regions and resolves every `--atlas-*` CSS token. |
| **PDF (A4)** | Local A4 pagination scanning clean whitespace bands so text lines and cards aren't sliced mid-row. |
| **CSV (Excel)** | UTF-8 BOM for clean accents in Excel, includes `added_rows`, and neutralises `=`, `+`, `-`, `@` formula prefixes. |
| **Markdown** | Converts all 80 block types (GFM tables, `[badge]`, `highlight`, block notes, quiz answers, poll votes, dynamic code fences). |
| **JSON** | Full validated declarative `Canvas` payload (`schema_version: "1.0"`). |
