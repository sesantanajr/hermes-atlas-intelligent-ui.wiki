> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-80-Block-Catalogue)**

# Catálogo Completo dos 80 Blocos (`v2.0.0`)

O **Atlas Intelligent UI `2.0.0`** conta com **80 tipos de bloco** divididos em **9 categorias** (veja também [`skills/canvas/references/shapes.md`](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/skills/canvas/references/shapes.md)). Todo bloco exige `type`, `id` e `title`, e é validado em Python (`hermes_atlas/schema/`) antes de ser gravado.

[Experimente os 80 blocos na galeria offline](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/releases/download/v2.0.0/Atlas-2.0.0-Galeria.html)

---

## 1. Texto e formatação (`text`) — 9 blocos

| `type` | Rótulo | Campos principais | Quando usar |
| --- | --- | --- | --- |
| `text` | Texto | `text` | Parágrafo simples de transição ou contexto. |
| `heading` | Título de seção | `level` (`2`–`5`), `subtitle` | Organizar um painel longo em seções temáticas. |
| `callout` | Aviso em destaque | `tone` (`info`, `success`, `warning`, `neutral`), `body` | Recomendações executivas, alertas ou pré-requisitos. |
| `quote` | Citação | `quote`, `attribution`, `url` | Trecho literal atribuído a fonte ou norma. |
| `markdown` | Texto Markdown | `body` | Texto rico GFM (listas, links seguros, código inline — sem HTML bruto). |
| `equation` | Fórmula matemática | `expression`, `description` | Equações estruturadas com descrição falada acessível. |
| `badges` | Etiquetas | `items: [{label, tone}]` | Linha de selos de status, tags ou ambientes. |
| `facts` | Ficha de informações | `entries: [{label, value}]` | Pares chave–valor resumindo especificações. |
| `article` | Artigo | `byline`, `lead`, `sections: [{id, title, body}]` | Relatório longo dividido em seções intituladas. |

---

## 2. Layout e organização (`layout`) — 7 blocos

| `type` | Rótulo | Interativo? | Campos principais | Quando usar |
| --- | --- | --- | --- | --- |
| `table` | Tabela pesquisável | **Sim** (`cells`, `added_rows`) | `columns`, `rows` | Tabelas editáveis (**até 30 linhas inteiras sem corte interno** na `2.0.0`) com soma/média automática, ordenação de datas/números e busca sem acentos. |
| `tabs` | Abas | Visualização | `items: [{id, title, body, points?}]` | Alternar entre visões sem alongar o painel. |
| `accordion` | Acordeão | Visualização | `items: [{id, title, body}]` | FAQs, detalhes técnicos opcionais ou logs. |
| `cards` | Grade de cartões | Ação no chat (`prompt`) | `items: [{id, title, body, prompt?}]` | Opções onde clicar prepara um pedido de aprofundamento no chat. |
| `columns` | Colunas | — | `columns: [{id, title, body}]` | Comparação textual lado a lado. |
| `carousel` | Carrossel | Visualização | `slides: [{id, title, body}]` | Passo a passo visual em slides. |
| `steps_list` | Passo a passo | **Sim** (`checked`) | `steps: [{id, title, body}]` | Roteiro sequencial com marcação de conclusão. |

---

## 3. Formulários (`forms`) — 8 blocos

Todos os 8 blocos devolvem respostas estruturadas ao agente:

| `type` | Rótulo | Campos principais | Estado salvo |
| --- | --- | --- | --- |
| `form` | Formulário composto | `submit_label`, `fields` | `state.fields` |
| `short_answer` | Resposta curta | `placeholder` | `state.value` |
| `long_answer` | Resposta longa | `placeholder` | `state.value` |
| `number_input` | Campo numérico | `min`, `max`, `unit` | `state.number` |
| `date_picker` | Seletor de data | `earliest`, `latest` (`YYYY-MM-DD`) | `state.value` |
| `date_range` | Intervalo de datas | `earliest`, `latest` (`YYYY-MM-DD`) | `state.start`, `state.end` |
| `single_choice` | Escolha única | `options: [{id, label, detail?}]` | `state.selected` |
| `multi_choice` | Seleção múltipla | `options: [{id, label, detail?}]` | `state.selected` |

---

## 4. Controles interativos (`controls`) — 10 blocos

| `type` | Rótulo | Interativo? | Campos principais | Uso principal |
| --- | --- | --- | --- | --- |
| `checklist` | Lista de tarefas | **Sim** (`checked`) | `items` | Tarefas rápidas para marcar na conversa. |
| `checklist_group` | Tarefas por grupo | **Sim** (`checked`) | `groups: [{id, label, tasks}]` | Checklists organizados por fase ou frente. |
| `flashcards` | Cartões de estudo | **Sim** (`checked`) | `items: [{id, question, answer}]` | Virar frente/verso e marcar cartões dominados. |
| `toggle` | Interruptor | **Sim** (`on`) | `initial` | Chave ligada/desligada para premissas. |
| `slider` | Controle deslizante | **Sim** (`number`) | `min`, `max`, `step`, `initial`, `unit` | Ajuste contínuo de valor numérico. |
| `rating` | Avaliação por estrelas | **Sim** (`number`) | `stars` | Coletar nota ou avaliação rápida. |
| `segmented` | Controle segmentado | **Sim** (`selected`) | `options: [{id, label, detail?}]` | Seletor compacto entre poucos modos. |
| `poll` | Enquete | **Sim** (`selected`) | `options: [{id, label, detail?}]` | Votação rápida com barras percentuais. |
| `quiz` | Questionário | **Sim** (`selected`) | `question`, `options`, `answer_id`, `explanation` | Questão com correção imediata e explicação. |
| `timer` | Temporizador | Som WAV local | `seconds` | Contagem regressiva com sinal sonoro sintetizado em memória. |

---

## 5. Visualização de dados (`data`) — 21 blocos

| `type` | Rótulo | Campos principais | Quando usar |
| --- | --- | --- | --- |
| `metric` | Indicador | `value`, `detail` | KPI de destaque (meia largura por padrão). |
| `chart` | Gráfico de barras | `unit`, `points: [{label, value}]` | Barras horizontais (aceita negativos). |
| `series` | Série temporal | `kind` (`line`, `bar`, `area`), `labels`, `datasets`, `unit`, `x_axis` | Até 6 séries com **mira vertical interativa e barra de leitura ao vivo**. |
| `donut` / `pie` | Rosca / Pizza | `unit`, `items: [{label, value}]` | Proporções de um total. |
| `scatter` / `bubble` | Dispersão / Bolhas | `x_label`, `y_label`, `points` | Correlação 2D ou 3D (`size`). |
| `radar` | Gráfico radar | `axes: [{label, value, max}]` | Perfil multicritério (3 a 12 eixos). |
| `heatmap` | Mapa de calor | `rows`, `columns`, `values`, `unit` | Matriz cruzada de intensidade. |
| `histogram` | Histograma | `samples`, `bins`, `unit` | Distribuição de amostras numéricas. |
| `waterfall` | Cascata | `start`, `items: [{label, value}]`, `unit` | Decomposição positiva/negativa de saldo ou fatura. |
| `funnel` | Funil | `items: [{label, value}]`, `unit` | Etapas de conversão. |
| `gauge` / `progress` | Medidor / Progresso | `min`, `max`, `value` / `completed`, `total` | Faixa operacional ou avanço de meta. |
| `sparkline` | Minigráfico | `points`, `unit` | Tendência compacta. |
| `ranking` | Classificação | `items: [{label, value}]`, `unit` | Placar ordenado. |
| `treemap` | Mapa de áreas | `items: [{label, value}]`, `unit` | Áreas proporcionais de orçamento ou capacidade. |
| `dashboard` | Painel de indicadores | `periods`, `unit`, `breakdown_label` | Painel completo alternável por período. |
| `pivot` | Tabela dinâmica | `entries` com `row`, `column`, `value` e unidade opcional no bloco | Agrupe valores, inverta os eixos e alterne entre soma, média e contagem. Uma lacuna é diferente de zero. |
| `dumbbell` | Antes e depois | `before_label`, `after_label`, `items` com `label`, `before` e `after` | Ordene as diferenças entre as duas medições por ganho ou queda. |
| `scorecard` | Matriz de decisão | `criteria` com `label` e `weight` opcional, `options` com `label` e `scores` | Ajuste os pesos de 0 a 10. Quando todos são zero, não há média ponderada. |

---

## 6. Mídia e visual (`media`) — 5 blocos

- **`image`** (`photo: {src, alt, caption?}`), **`gallery`** (`photos`), **`video`** (`src`, `transcript`, `captions_url?`), **`audio`** (`src`, `transcript`) e **`diagram`** (`illustration?`, `image_url?`, `alt`, `items` com *hotspots* clicáveis).

---

## 7. Informações conectadas (`info`) — 10 blocos

- **`map`** (pinos `lat`/`lon`), **`places`** (diretório pesquisável sem acentos), **`route`** (roteiro geográfico), **`product`**\* (variantes e preços selecionáveis), **`collection`**\* (até 24 itens editoriais ordenáveis e comparáveis, com **`highlight`**, **`badge`**, `score`, `metadata`, `source`, `*itálico*`/`**negrito**`, remoção de numeração duplicada e **pôsteres `2:3` resolvidos automaticamente em 4 estágios e embutidos em WebP/PNG** na `2.0.0`), **`entity`** (ficha de perfil com `image_url` auto-resolvido), **`bibliography`** (fontes HTTPS sem credenciais), **`glossary`** (termos pesquisáveis), **`timeline`** (marcos cronológicos) e **`comparison`** (2 a 4 opções lado a lado).

---

## 8. Aplicações e documentos (`apps`) — 6 blocos

- **`document`**\* (texto editável no local), **`code`** (código com botão copiar), **`calculator`**\* (operações `sum`, `product`, `split`, `compound_interest`), **`kanban`**\* (tarefas movidas entre colunas), **`decision_tree`**\* (diagnóstico guiado) e **`budget_planner`**\* (simulador de itens e quantidades frente a `limit_cents`).

---

## 9. Planejamento (`planning`) — 4 blocos

- **`gantt`**\* (tarefas, grupos, marcos com `end` opcional, validação anticiclo e controle de `progress`), **`calendar`** (visão mensal/agenda de eventos), **`matrix`**\* (matriz 2×2 com cartões arrastáveis) e **`tree`** (hierarquia expansível com raiz única).
