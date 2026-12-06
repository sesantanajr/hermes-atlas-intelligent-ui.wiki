# Catálogo dos 77 Blocos

O **Atlas Intelligent UI** oferece **77 tipos de bloco** organizados em **9 categorias**. Todo bloco compartilha três campos base obrigatórios (`type`, `id`, `title`) e é validado rigorosamente em Python (`pydantic` v2 em `hermes_atlas/schema/`) antes de ser salvo ou exibido.

> No agente, o modelo pode consultar exemplos completos a qualquer momento com `atlas_components(types=["series", "gantt", "table"])` ou pesquisar em português/inglês com `atlas_components(q="fluxograma")`.

---

## Índice das Categorias

1. [Texto e formatação (`text`) — 9 blocos](#1-texto-e-formatação-text--9-blocos)
2. [Layout e organização (`layout`) — 7 blocos](#2-layout-e-organização-layout--7-blocos)
3. [Formulários (`forms`) — 8 blocos](#3-formulários-forms--8-blocos)
4. [Controles interativos (`controls`) — 10 blocos](#4-controles-interativos-controls--10-blocos)
5. [Visualização de dados (`data`) — 18 blocos](#5-visualização-de-dados-data--18-blocos)
6. [Mídia e conteúdo visual (`media`) — 5 blocos](#6-mídia-e-conteúdo-visual-media--5-blocos)
7. [Informações conectadas (`info`) — 10 blocos](#7-informações-conectadas-info--10-blocos)
8. [Aplicações e documentos (`apps`) — 6 blocos](#8-aplicações-e-documentos-apps--6-blocos)
9. [Planejamento (`planning`) — 4 blocos](#9-planejamento-planning--4-blocos)

---

## 1. Texto e formatação (`text`) — 9 blocos

| `type` | Nome (PT / EN) | Campos principais | Quando usar |
| --- | --- | --- | --- |
| `text` | Texto / *Text* | `text` | Parágrafo simples de contexto entre blocos visuais. |
| `heading` | Título de seção / *Section heading* | `level` (`1`–`3`), `subtitle` | Dividir um painel longo em seções temáticas claras. |
| `callout` | Aviso em destaque / *Callout* | `tone` (`info`, `success`, `warning`, `neutral`), `body` | Alertas importantes, recomendações executivas ou pré-requisitos. |
| `quote` | Citação / *Quote* | `quote`, `attribution`, `url` (opcional) | Trecho literal atribuído a pessoa, documento ou norma. |
| `markdown` | Texto Markdown / *Markdown text* | `body` | Texto rico GFM (listas, tabelas, código inline, links seguros — sem HTML bruto). |
| `equation` | Fórmula matemática / *Equation* | `expression`, `description` | Fórmulas estruturadas (frações, potências, raízes) com descrição acessível para leitores de tela. |
| `badges` | Etiquetas / *Badges* | `items: [{label, tone}]` | Linha compacta de status, tags, versões ou selos de conformidade. |
| `facts` | Ficha de informações / *Fact sheet* | `entries: [{label, value}]` | Pares chave–valor resumindo especificações técnicas ou metadados. |
| `article` | Artigo / *Article* | `byline`, `lead`, `sections: [{heading, body}]` | Relatório editorial estruturado em seções intituladas. |

---

## 2. Layout e organização (`layout`) — 7 blocos

| `type` | Nome (PT / EN) | Interativo? | Campos principais | Quando usar |
| --- | --- | --- | --- | --- |
| `table` | Tabela pesquisável / *Searchable table* | **Sim** (`cells`, `added_rows`, ordenação e busca) | `columns: [str]`, `rows: [[str]]` | Tabelas de custos, inventários, comparativos detalhados com soma automática por coluna, ordenação de datas/números e edição inline. |
| `tabs` | Abas / *Tabs* | Visualização (`active_item`) | `items: [{id, label, body}]` | Agrupar visões alternativas sem alongar a página. |
| `accordion` | Acordeão / *Accordion* | Visualização (`open_items`) | `items: [{id, heading, body}]` | Perguntas frequentes (FAQ), detalhes técnicos opcionais ou logs. |
| `cards` | Grade de cartões / *Card grid* | Ação para o chat (`prompt`) | `items: [{id, title, subtitle, body, prompt}]` | Catálogo de opções onde clicar num cartão prepara um pedido de aprofundamento no chat. |
| `columns` | Colunas / *Columns* | — | `columns: [{heading, body}]` (`2` ou `3`) | Comparação textual lado a lado (prós/contras, antes/depois). |
| `carousel` | Carrossel / *Carousel* | Visualização (`slide`) | `slides: [{title, body, caption}]` | Apresentação passo a passo em slides navegáveis. |
| `steps_list` | Passo a passo / *Step list* | **Sim** (`checked`) | `steps: [{id, title, detail}]` | Roteiro sequencial de implantação ou onboarding com marcação de conclusão. |

---

## 3. Formulários (`forms`) — 8 blocos

Todos os blocos de formulário devolvem as respostas ao agente via `atlas_get` e em **Enviar alterações**:

| `type` | Nome (PT / EN) | Campos principais | Estado salvo |
| --- | --- | --- | --- |
| `form` | Formulário composto / *Form* | `submit_label`, `fields: [{id, kind, label, required, options, placeholder}]` | `state.fields` |
| `short_answer` | Resposta curta / *Short answer* | `placeholder`, `initial` | `state.value` |
| `long_answer` | Resposta longa / *Long answer* | `placeholder`, `initial` | `state.value` |
| `number_input` | Campo numérico / *Number input* | `min`, `max`, `step`, `unit`, `initial` | `state.number` |
| `date_picker` | Seletor de data / *Date picker* | `initial` (`YYYY-MM-DD`) | `state.value` |
| `date_range` | Intervalo de datas / *Date range* | `start`, `end` (`YYYY-MM-DD`) | `state.start`, `state.end` |
| `single_choice` | Escolha única / *Single choice* | `options: [{id, label, detail}]` | `state.selected` (1 item) |
| `multi_choice` | Seleção múltipla / *Multiple choice* | `options: [{id, label, detail}]` | `state.selected` (lista) |

---

## 4. Controles interativos (`controls`) — 10 blocos

| `type` | Nome (PT / EN) | Interativo? | Campos principais | Uso principal |
| --- | --- | --- | --- | --- |
| `checklist` | Lista de tarefas / *Checklist* | **Sim** (`checked`) | `items: [{id, label, detail, checked}]` | Tarefas diretas para marcar na conversa. |
| `checklist_group` | Tarefas por grupo / *Grouped checklist* | **Sim** (`checked`) | `groups: [{id, title, items}]` | Checklists divididos por fase, equipe ou ambiente. |
| `flashcards` | Cartões de estudo / *Flashcards* | **Sim** (`checked`) | `items: [{id, front, back}]` | Estudo ativo: virar pergunta/resposta e marcar cartões já memorizados. |
| `toggle` | Interruptor / *Toggle* | **Sim** (`on`) | `label`, `initial` | Chave binária (ativar/desativar premissa ou recurso). |
| `slider` | Controle deslizante / *Slider* | **Sim** (`number`) | `min`, `max`, `step`, `initial`, `unit` | Escolher parâmetro contínuo (taxa, prazo, volume). |
| `rating` | Avaliação por estrelas / *Star rating* | **Sim** (`number`) | `stars` (`3`–`10`), `initial` | Coletar nota ou priorização rápida do usuário. |
| `segmented` | Controle segmentado / *Segmented control* | **Sim** (`selected`) | `options: [{id, label}]` | Seletor compacto entre modos mutuamente exclusivos. |
| `poll` | Enquete / *Poll* | **Sim** (`selected`) | `options: [{id, label, votes}]` | Votação rápida exibindo distribuição percentual. |
| `quiz` | Questionário / *Quiz* | **Sim** (`selected`) | `question`, `options`, `answer_id`, `explanation` | Pergunta de múltipla escolha com correção imediata e explicação comentada. |
| `timer` | Temporizador / *Timer* | Controles locais + som WAV | `seconds` | Contagem regressiva (Pomodoro, tempo de fala, pausa) com alerta sonoro gerado em memória. |

---

## 5. Visualização de dados (`data`) — 18 blocos

| `type` | Nome (PT / EN) | Campos principais | Quando usar |
| --- | --- | --- | --- |
| `metric` | Indicador / *Metric* | `value`, `detail`, `delta`, `tone` | KPI de destaque no topo de um painel (frequentemente em meia largura). |
| `chart` | Gráfico de barras / *Bar chart* | `unit`, `points: [{label, value}]` | Barras horizontais diretas (suporta valores positivos e negativos). |
| `series` | Série temporal / *Series chart* | `kind` (`line`, `bar`, `area`), `labels`, `datasets: [{label, values}]`, `unit`, `x_axis` | Evolução no tempo ou comparação até 6 séries, com **mira vertical interativa e leitura ao vivo (`1.2.1`)**. |
| `donut` | Gráfico de rosca / *Donut chart* | `unit`, `items: [{label, value}]` | Participação percentual com total central. |
| `pie` | Gráfico de pizza / *Pie chart* | `unit`, `items: [{label, value}]` | Proporções de um todo. |
| `scatter` | Gráfico de dispersão / *Scatter plot* | `x_label`, `y_label`, `points: [{label, x, y}]` | Correlação entre duas variáveis numéricas. |
| `bubble` | Gráfico de bolhas / *Bubble chart* | `x_label`, `y_label`, `points: [{label, x, y, size}]` | Três dimensões simultâneas (`x`, `y` e magnitude `size`). |
| `radar` | Gráfico radar / *Radar chart* | `axes: [{label, value, max}]` (`3`–`12` eixos) | Perfil de maturidade, competências ou avaliação multicritério. |
| `heatmap` | Mapa de calor / *Heatmap* | `rows`, `columns`, `values: [[num]]`, `unit` | Intensidade cruzada (hora × dia, risco × impacto, região × mês). |
| `histogram` | Histograma / *Histogram* | `samples: [num]`, `bins`, `unit` | Distribuição estatística de amostras numéricas (latência, idades, tickets). |
| `waterfall` | Gráfico de cascata / *Waterfall chart* | `start`, `items: [{label, delta}]`, `unit` | Decomposição de resultado financeiro (receita → custos → lucro líquido). |
| `funnel` | Funil / *Funnel* | `items: [{label, value}]`, `unit` | Etapas de conversão de vendas, recrutamento ou onboarding. |
| `gauge` | Medidor / *Gauge* | `min`, `max`, `value`, `unit` | Leitura instantânea dentro de uma faixa operacional (CPU, SLA, NPS). |
| `progress` | Progresso de meta / *Progress* | `completed`, `total`, `unit` | Avanço acumulado rumo a uma meta numérica. |
| `sparkline` | Minigráfico de tendência / *Sparkline* | `points: [num]`, `unit` | Linha compacta de tendência recente. |
| `ranking` | Classificação / *Ranking* | `items: [{label, value, detail}]`, `unit` | Placar ordenado dos maiores/melhores itens. |
| `treemap` | Mapa de áreas / *Treemap* | `items: [{label, value}]`, `unit` | Áreas proporcionais para orçamentos, uso de disco ou carteiras. |
| `dashboard` | Painel de indicadores / *Dashboard* | `periods: [{id, label, metrics, breakdown}]`, `unit`, `breakdown_label` | Painel executivo completo com seletor de período (ex.: Mensal / Trimestral / Anual). |

---

## 6. Mídia e conteúdo visual (`media`) — 5 blocos

| `type` | Nome (PT / EN) | Campos principais | Quando usar |
| --- | --- | --- | --- |
| `image` | Imagem com legenda / *Image* | `photo: {url, alt, caption}` (HTTPS) | Ilustração ou captura com texto alternativo obrigatório e legenda. |
| `gallery` | Galeria de imagens / *Gallery* | `photos: [{url, alt, caption}]` | Navegação entre múltiplas imagens HTTPS. |
| `video` | Player de vídeo / *Video* | `src` (HTTPS), `transcript` | Vídeo acompanhado de transcrição pesquisável/acessível. |
| `audio` | Player de áudio / *Audio* | `src` (HTTPS), `transcript` | Áudio ou podcast com transcrição integrada. |
| `diagram` | Diagrama anotado / *Annotated diagram* | `illustration`, `alt`, `items: [{id, label, x, y, detail}]` | Imagem técnica com pontos clicáveis (*hotspots*) explicativos. |

---

## 7. Informações conectadas (`info`) — 10 blocos

| `type` | Nome (PT / EN) | Interativo? | Campos principais | Quando usar |
| --- | --- | --- | --- | --- |
| `map` | Mapa geográfico / *Map* | Seleção de pino | `pins: [{id, label, lat, lon, detail}]` | Pontos geográficos com coordenadas reais em projeção mundial. |
| `places` | Diretório de locais / *Places directory* | Busca sem acentos | `places: [{id, name, category, address, detail}]` | Lista filtrável de filiais, fornecedores, restaurantes ou pontos de apoio. |
| `route` | Roteiro geográfico / *Route* | — | `items: [{label, lat, lon, detail}]` | Itinerário ordenado entre paradas geográficas. |
| `product` | Produto com variantes / *Product* | **Sim** (`selected`) | `description`, `currency`, `variants: [{id, label, price_cents, detail}]` | Escolha de plano, licença ou SKU com atualização imediata de preço. |
| `collection` | Coleção comparável / *Collection* | **Sim** (`selected`) | `items: [{id, title, subtitle, score, attributes}]` (até 24) | Grade filtrável e ordenável onde o usuário marca itens para comparar. |
| `entity` | Perfil de entidade / *Entity profile* | — | `name`, `category`, `summary`, `attributes`, `url` | Ficha estruturada de empresa, cliente, servidor ou pessoa. |
| `bibliography` | Bibliografia / *Bibliography* | — | `entries: [{title, authors, year, url, note}]` | Referências citadas com links HTTPS verificados (sem credenciais embutidas). |
| `glossary` | Glossário / *Glossary* | Busca instantânea | `entries: [{term, definition}]` | Dicionário pesquisável de siglas e conceitos do domínio. |
| `timeline` | Linha do tempo / *Timeline* | — | `items: [{date, title, detail, status}]` | Marcos históricos, pós-morte de incidente ou evolução de release. |
| `comparison` | Comparativo / *Comparison* | — | `options: [{name, summary, badge, features}]` (`2`–`4`) | Matriz lado a lado para decisão entre arquiteturas, planos ou ferramentas. |

---

## 8. Aplicações e documentos (`apps`) — 6 blocos

| `type` | Nome (PT / EN) | Interativo? | Campos principais | Quando usar |
| --- | --- | --- | --- | --- |
| `document` | Documento editável / *Editable document* | **Sim** (`value`) | `body` | Minuta, e-mail, política ou ata que a pessoa edita direto no canvas antes de devolver ao agente. |
| `code` | Código-fonte / *Code* | Copiar código | `language`, `code` | Scripts, queries SQL, YAML ou configurações prontas para copiar. |
| `calculator` | Calculadora / *Calculator* | **Sim** (`fields`) | `operation` (`sum`, `product`, `split`, `compound_interest`), `unit`, `inputs` | Simulador interativo de ROI, rateio ou juros compostos (sem `eval`). |
| `kanban` | Quadro Kanban / *Kanban board* | **Sim** (`columns`) | `columns: [{id, label}]`, `tasks: [{id, title, column, tag}]` | Fluxo de trabalho com movimentação de cartões entre colunas. |
| `decision_tree` | Árvore de decisão / *Decision tree* | **Sim** (`path`) | `start`, `nodes: [{id, prompt, choices, outcome}]` | Diagnóstico guiado (*troubleshooting*) ou triagem regulatória passo a passo. |
| `budget_planner` | Planejador de orçamento / *Budget planner* | **Sim** (`quantities`) | `currency`, `limit_cents`, `items: [{id, label, unit_cents, quantity}]` | Simulação de compras/licenciamento com alerta visual de estouro de teto. |

---

## 9. Planejamento (`planning`) — 4 blocos

| `type` | Nome (PT / EN) | Interativo? | Campos principais | Quando usar |
| --- | --- | --- | --- | --- |
| `gantt` | Cronograma (Gantt) / *Gantt chart* | **Sim** (`progress`) + zoom | `today`, `tasks: [{id, label, start, end?, progress, owner, depends_on, milestone}]` | Cronograma de projeto com dependências (validadas contra ciclos), marcos (`end` opcional na `1.2.1`), zoom temporal e barra deslizante de conclusão por tarefa. |
| `calendar` | Calendário / *Calendar* | Navegação mensal + detalhe | `month` (`YYYY-MM`), `events: [{id, date, end_date, title, time, category, detail}]` | Grade mensal de entregas, aulas, plantões ou janelas de manutenção (vira agenda em telas estreitas). |
| `matrix` | Matriz de prioridades / *Priority matrix* | **Sim** (`quadrants`) | `x_axis`, `y_axis`, `quadrants` (4 `{id, label, tone}`), `items: [{id, label, quadrant, detail}]` | Matriz 2×2 (Eisenhower urgência × importância, esforço × impacto, probabilidade × severidade) com cartões arrastáveis entre quadrantes. |
| `tree` | Árvore / *Tree* | Expansão de nós (`folded`) | `nodes: [{id, label, parent, detail, badge}]` (1 raiz `parent: null`) | Organograma, EAP (*WBS*), mapa mental ou topologia hierárquica. |

---

## Exemplo Completo de Canvas Declarativo

```json
{
  "title": "Migração Microsoft 365 — Onda 1",
  "description": "Acompanhamento executivo de prazos, custos de licenciamento e riscos.",
  "blocks": [
    {
      "type": "metric",
      "id": "kpi-caixas",
      "title": "Caixas migradas",
      "value": "340 / 500",
      "detail": "68% concluído dentro da janela",
      "state": { "width": "half" }
    },
    {
      "type": "metric",
      "id": "kpi-sla",
      "title": "Disponibilidade",
      "value": "99,98%",
      "detail": "Zero incidentes P1",
      "state": { "width": "half" }
    },
    {
      "type": "gantt",
      "id": "cronograma",
      "title": "Cronograma das fases",
      "today": "2026-12-06",
      "tasks": [
        { "id": "piloto", "label": "Grupo Piloto TI", "start": "2026-11-25", "end": "2026-12-02", "progress": 100, "owner": "Infra" },
        { "id": "onda1", "label": "Onda 1 — Financeiro e RH", "start": "2026-12-03", "end": "2026-12-12", "progress": 65, "depends_on": ["piloto"], "owner": "Cloud" },
        { "id": "virada", "label": "Corte MX DNS", "start": "2026-12-13", "milestone": true, "depends_on": ["onda1"] }
      ]
    },
    {
      "type": "table",
      "id": "custos",
      "title": "Licenciamento mensal",
      "columns": ["Plano", "Licenças", "Unitário", "Mensal"],
      "rows": [
        ["Microsoft 365 Business Premium", "300", "R$ 132,00", "R$ 39.600,00"],
        ["Exchange Online Plan 1", "200", "R$ 24,00", "R$ 4.800,00"]
      ]
    }
  ]
}
```
