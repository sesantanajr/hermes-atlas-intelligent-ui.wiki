> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Interactivity-and-Exports)**

# Interatividade, Ida e Volta e Exportação (`v2.0.0`)

Um canvas do **Atlas Intelligent UI `2.0.0`** funciona como uma bancada de trabalho compartilhada e **integral (sem cortes)** entre você e o agente. Cada ajuste visual é tipado, validado e preservado.

---

## 1. Controles Universais e Renderização Integral (`BlockChrome`)

- **Zero cortes internos (`v2.0.0`)**: tabelas exibem até **30 linhas inteiras** sem barra de rolagem interna; coleções editoriais mostram pôsteres `2:3` embutidos, selos `badge`, faixas `highlight` e pílula compacta de fontes (`bfi.org.uk +3`).
- **Arrastar ou mover por teclado**: reordene blocos com a alça ou com as setas direcionais.
- **Meia largura ou largura total (`state.width`)**: coloque KPIs, gráficos ou listas lado a lado (`half`) ou em largura total (`full`).
- **Notas pessoais (`state.note`)**: prenda observações, aprovações ou ressalvas em qualquer cartão (`Ctrl+Enter` grava).
- **Recolher / Expandir e Filtro sem acentos**: em painéis com 4+ blocos, filtre títulos, notas e células em tempo real.
- **Desfazer / Refazer**: `Ctrl/Cmd+Z` e `Ctrl/Cmd+Y` no painel do workspace.

| Mira interativa e leitura ao vivo em `series` | Progresso (`85%`) e nota presa ao bloco em `gantt` |
| --- | --- |
| ![Gráfico de séries com mira vertical e barra de leitura](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-series.png) | ![Cronograma Gantt com slider de progresso e nota pessoal](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-gantt-note.png) |
| **Busca rápida sem acentos + nova linha na tabela** | **Menu elevado opaco e somas inteligentes** |
| ![Busca rápida filtrando a tabela editada](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-filter.png) | ![Tabela editável com menu aberto e somas por coluna](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-table.png) |
| **Simulador FinOps (`budget_planner` + `waterfall` + `kanban`)** | **Matriz de prioridades 2×2 (`matrix`)** |
| ![Simulador de orçamento, cascata e quadro Kanban](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-finops-apps.png) | ![Matriz de riscos com cartões arrastáveis](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-matrix.png) |

![Calendário operacional mensal com detalhe de evento aberto](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-calendar.png)

---

## 2. Estado dos blocos

Use `atlas_get` com `view="changes"` para ler as mudanças do rascunho atual sem reenviar o documento completo.

| Categoria | Tipos (`type`) | O que o agente recebe de volta |
| --- | --- | --- |
| **Layout** | `table`, `steps_list` | Células editadas (`cells`), linhas adicionadas (`added_rows`) e etapas concluídas (`checked`). |
| **Análise** | `pivot`, `dumbbell`, `scorecard`, `dashboard` | Eixos e cálculo, ordenação da diferença, pesos e período. |
| **Formulários** | `form`, `short_answer`, `long_answer`, `number_input`, `date_picker`, `date_range`, `single_choice`, `multi_choice` | Valores digitados, números, datas/períodos e opções escolhidas (`fields`, `value`, `number`, `selected`). |
| **Controles** | `checklist`, `checklist_group`, `flashcards`, `toggle`, `slider`, `rating`, `segmented`, `poll`, `quiz` | Itens marcados, cartões memorizados, interruptores, sliders, estrelas, votos e respostas corrigidas. |
| **Informações** | `product`, `collection` | Variante selecionada e itens marcados para comparação lado a lado. |
| **Aplicações** | `document`, `calculator`, `kanban`, `decision_tree`, `budget_planner` | Texto revisado, entradas de cálculo, colunas atuais das tarefas, trilha de decisão e quantidades orçadas. |
| **Planejamento** | `gantt`, `matrix` | Porcentagem de conclusão por tarefa (`progress`) e quadrante atual de cada cartão (`quadrants`). |

---

## 3. Enviando Alterações ao Agente

Em todas as quatro superfícies interativas (`InlineCanvas`, `CanvasPane`, Portal Atlas Web e Atlas Desktop), clicar em **Enviar alterações ao chat / Atlas** insere um resumo estruturado na sua caixa de mensagem para você revisar antes de enviar:

![Resumo das alterações inserido na caixa de mensagem](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-changes.png)

Mesmo que você não clique no botão, nas superfícies ligadas ao backend (`InlineCanvas` e workspace) o gancho `pre_llm_call` avisa o agente automaticamente no próximo turno, e `atlas_update` (com `patch_block`) evolui o canvas preservando suas alterações!

---

## 4. Exportações em 6 Formatos (100% Offline)

| Formato | Destaques técnicos (`2.0.0`) |
| --- | --- |
| **HTML interativo (`~605 KiB`)** | Arquivo único autossuficiente (`viewer.html`) com suas alterações e pôsteres WebP `data:image/` já embutidos, CSP SHA-256 e zero chamadas de rede. |
| **PNG** | Captura vetorial de alta definição expandindo áreas roláveis e resolvendo todos os tokens `--atlas-*`. |
| **PDF (A4)** | Paginação local A4 com varredura inteligente de faixas limpas para não cortar linhas ao meio. |
| **CSV (Excel)** | BOM UTF-8 (acentos perfeitos no Excel), inclui `added_rows` e neutraliza prefixos `=`, `+`, `-`, `@`. |
| **Markdown** | Renderiza todos os 80 blocos (tabelas GFM, `[badge]`, `highlight`, notas, gabarito de quiz, votos de enquete e cercas dinâmicas de código). |
| **JSON** | Payload declarativo completo validado (`schema_version: "1.0"`). |
