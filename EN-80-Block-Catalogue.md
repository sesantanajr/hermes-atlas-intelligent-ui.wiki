> 🇺🇸 **English** · 🇧🇷 **[Ler esta página em Português](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Catalogo-dos-80-Blocos)**

# Complete 80-Block Catalogue (`v2.0.0`)

**Atlas Intelligent UI `2.0.0`** ships with **80 block types** grouped into **9 categories** (see also [`skills/canvas/references/shapes.md`](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/skills/canvas/references/shapes.md)). Every block requires `type`, `id`, and `title`, and validates against strict Pydantic v2 models (`hermes_atlas/schema/`) before storage.

[Try all 80 blocks in the offline gallery](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/releases/download/v2.0.0/Atlas-2.0.0-Galeria.html)

---

## 1. Text & formatting (`text`) — 9 blocks

| `type` | Label | Key fields | When to use |
| --- | --- | --- | --- |
| `text` | Text | `text` | Plain context paragraph between visual blocks. |
| `heading` | Section heading | `level` (`2`–`5`), `subtitle` | Divide a long canvas into clear sections. |
| `callout` | Callout | `tone` (`info`, `success`, `warning`, `neutral`), `body` | Executive takeaways, warnings, or prerequisites. |
| `quote` | Quote | `quote`, `attribution`, `url` | Attributed quotation with optional source link. |
| `markdown` | Markdown text | `body` | Safe GFM rich text (lists, links, inline code — raw HTML stripped). |
| `equation` | Equation | `expression`, `description` | Structured mathematical formula with spoken screen-reader description. |
| `badges` | Badges | `items: [{label, tone}]` | Compact row of status chips, tags, or environments. |
| `facts` | Fact sheet | `entries: [{label, value}]` | Key–value pairs summarising specifications. |
| `article` | Article | `byline`, `lead`, `sections: [{id, title, body}]` | Long-form report divided into titled sections. |

---

## 2. Layout & organisation (`layout`) — 7 blocks

| `type` | Label | Interactive? | Key fields | When to use |
| --- | --- | --- | --- | --- |
| `table` | Searchable table | **Yes** (`cells`, `added_rows`) | `columns`, `rows` | Editable tables (**up to 30 rows rendered whole without inner clipping** in `2.0.0`) with live sums/averages, chronological date sorting, and accent-insensitive search. |
| `tabs` | Tabs | View state | `items: [{id, title, body, points?}]` | Switch between views without lengthening the canvas. |
| `accordion` | Accordion | View state | `items: [{id, title, body}]` | FAQs, optional technical details, or logs. |
| `cards` | Card grid | Chat action (`prompt`) | `items: [{id, title, body, prompt?}]` | Option cards where clicking prepares a follow-up prompt in the composer. |
| `columns` | Columns | — | `columns: [{id, title, body}]` | Side-by-side text comparison. |
| `carousel` | Carousel | View state | `slides: [{id, title, body}]` | Step-through visual slides. |
| `steps_list` | Step list | **Yes** (`checked`) | `steps: [{id, title, body}]` | Ordered rollout or onboarding steps with completion checkboxes. |

---

## 3. Forms (`forms`) — 8 blocks

All 8 form blocks return typed user input to the agent:

| `type` | Label | Key fields | Saved state |
| --- | --- | --- | --- |
| `form` | Form | `submit_label`, `fields` | `state.fields` |
| `short_answer` | Short answer | `placeholder` | `state.value` |
| `long_answer` | Long answer | `placeholder` | `state.value` |
| `number_input` | Number input | `min`, `max`, `unit` | `state.number` |
| `date_picker` | Date picker | `earliest`, `latest` (`YYYY-MM-DD`) | `state.value` |
| `date_range` | Date range | `earliest`, `latest` (`YYYY-MM-DD`) | `state.start`, `state.end` |
| `single_choice` | Single choice | `options: [{id, label, detail?}]` | `state.selected` |
| `multi_choice` | Multiple choice | `options: [{id, label, detail?}]` | `state.selected` |

---

## 4. Interactive controls (`controls`) — 10 blocks

| `type` | Label | Interactive? | Key fields | Typical use |
| --- | --- | --- | --- | --- |
| `checklist` | Checklist | **Yes** (`checked`) | `items` | Quick actionable task list. |
| `checklist_group` | Grouped checklist | **Yes** (`checked`) | `groups: [{id, label, tasks}]` | Checklists grouped by phase or team. |
| `flashcards` | Flashcards | **Yes** (`checked`) | `items: [{id, question, answer}]` | Flip Q&A cards and mark mastered ones. |
| `toggle` | Toggle | **Yes** (`on`) | `initial` | Binary on/off assumption switch. |
| `slider` | Slider | **Yes** (`number`) | `min`, `max`, `step`, `initial`, `unit` | Continuous parameter selection. |
| `rating` | Star rating | **Yes** (`number`) | `stars` | Collect quick user ratings. |
| `segmented` | Segmented control | **Yes** (`selected`) | `options: [{id, label, detail?}]` | Compact mutually exclusive mode selector. |
| `poll` | Poll | **Yes** (`selected`) | `options: [{id, label, detail?}]` | Quick vote displaying share bars. |
| `quiz` | Quiz | **Yes** (`selected`) | `question`, `options`, `answer_id`, `explanation` | Multiple-choice question with instant grading and explanation. |
| `timer` | Timer | Runtime WAV chime | `seconds` | Countdown timer with an in-memory PCM WAV chime. |

---

## 5. Data visualisation (`data`) — 21 blocks

| `type` | Label | Key fields | When to use |
| --- | --- | --- | --- |
| `metric` | Metric | `value`, `detail` | Headline KPI card (half-width by default). |
| `chart` | Bar chart | `unit`, `points: [{label, value}]` | Horizontal bars (supports negative values). |
| `series` | Series chart | `kind` (`line`, `bar`, `area`), `labels`, `datasets`, `unit`, `x_axis` | Up to 6 series with **interactive hover crosshair and readout bar**. |
| `donut` / `pie` | Donut / Pie chart | `unit`, `items: [{label, value}]` | Parts of a whole. |
| `scatter` / `bubble` | Scatter / Bubble | `x_label`, `y_label`, `points` | 2D or 3D (`size`) numeric correlation. |
| `radar` | Radar chart | `axes: [{label, value, max}]` | Multi-axis profile (3 to 12 axes). |
| `heatmap` | Heatmap | `rows`, `columns`, `values`, `unit` | Row × column intensity matrix. |
| `histogram` | Histogram | `samples`, `bins`, `unit` | Statistical distribution of samples. |
| `waterfall` | Waterfall chart | `start`, `items: [{label, value}]`, `unit` | Running balance across positive and negative steps. |
| `funnel` | Funnel | `items: [{label, value}]`, `unit` | Conversion stages. |
| `gauge` / `progress` | Gauge / Progress | `min`, `max`, `value` / `completed`, `total` | Operating range or goal completion. |
| `sparkline` | Sparkline | `points`, `unit` | Compact trend line. |
| `ranking` | Ranking | `items: [{label, value}]`, `unit` | Ordered leaderboard. |
| `treemap` | Treemap | `items: [{label, value}]`, `unit` | Proportional budget or capacity areas. |
| `dashboard` | Dashboard | `periods`, `unit`, `breakdown_label` | Multi-period executive KPI + breakdown view. |
| `pivot` | Pivot table | `entries` with `row`, `column`, `value` and an optional block-level `unit` | Group values, transpose axes and select sum, mean or count. Missing cells stay distinct from zero. |
| `dumbbell` | Before and after | `before_label`, `after_label`, `items` with `label`, `before` and `after` | Sort signed changes between two measurements by gain or loss. |
| `scorecard` | Decision matrix | `criteria` with `label` and optional `weight`, `options` with `label` and `scores` | Adjust weights from 0 to 10. Setting every weight to zero leaves the average undefined. |

---

## 6. Media & visual (`media`) — 5 blocks

- **`image`** (`photo: {src, alt, caption?}`), **`gallery`** (`photos`), **`video`** (`src`, `transcript`, `captions_url?`), **`audio`** (`src`, `transcript`), and **`diagram`** (`illustration?`, `image_url?`, `alt`, `items` with clickable hotspots).

---

## 7. Connected info (`info`) — 10 blocks

- **`map`** (`lat`/`lon` pins), **`places`** (accent-insensitive searchable directory), **`route`** (ordered geographic stops), **`product`**\* (selectable variants and prices), **`collection`**\* (up to 24 editorial sortable, comparable items featuring **`highlight`**, **`badge`**, `score`, `metadata`, `source`, `*italic*`/`**bold**`, rank deduplication, and **4-stage auto-resolved inline WebP/PNG `2:3` posters** in `2.0.0`), **`entity`** (profile card with auto-resolved `image_url`), **`bibliography`** (credential-free HTTPS citations), **`glossary`** (searchable terms), **`timeline`** (chronological milestones), and **`comparison`** (2 to 4 options side by side).

---

## 8. Apps & documents (`apps`) — 6 blocks

- **`document`**\* (in-place editable text), **`code`** (source code with copy button), **`calculator`**\* (`sum`, `product`, `split`, `compound_interest`), **`kanban`**\* (tasks moved across columns), **`decision_tree`**\* (guided diagnostic path), and **`budget_planner`**\* (line items and quantities checked against `limit_cents`).

---

## 9. Planning (`planning`) — 4 blocks

- **`gantt`**\* (tasks, groups, milestones with optional `end`, cycle detection, and interactive `progress`), **`calendar`** (month/agenda event view), **`matrix`**\* (2×2 priority matrix with draggable cards), and **`tree`** (collapsible single-root hierarchy).
