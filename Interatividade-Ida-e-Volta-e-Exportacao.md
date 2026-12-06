# Interatividade, Ida e Volta e Exportação

Diferente de artefatos estáticos, um canvas do **Atlas Intelligent UI** é um documento vivo compartilhado entre você e o agente. Esta página detalha todos os controles interativos, como o estado retorna ao modelo e como funcionam as seis modalidades de exportação.

---

## 1. Controles Universais de Cada Bloco (`BlockChrome`)

Em qualquer canvas editável, cada cartão possui controles próprios (acessíveis por mouse e teclado):

- **Reordenação por arrastar ou teclado**: segure a alça de arrastar ou use as setas na alça para subir/descer o bloco. A nova ordem fica registrada em `blocks`.
- **Largura (`state.width`)**: alterne entre `auto`, `half` (meia largura, lado a lado) e `full` (largura total).
- **Recolher / Expandir (`state.collapsed`)**: oculte detalhes mantendo o título (e eventual nota pessoal) visível.
- **Nota pessoal (`state.note`)**: clique em **Adicionar nota** (`Ctrl+Enter` grava) para prender uma observação, decisão ou restrição diretamente naquele bloco. A nota aparece no cartão, entra em `atlas_get` (JSON e Markdown) e é incluída nas exportações.
- **Barra rápida do canvas (4+ blocos)**: exibe **Filtrar blocos…** (busca instantânea sem acentos sobre títulos, notas, células e conteúdo) e **Recolher tudo / Expandir tudo**.
- **Desfazer e Refazer no painel**: no workspace do Atlas (`CanvasPane`), `Ctrl+Z` / `Cmd+Z` desfaz e `Ctrl+Y` / `Cmd+Shift+Z` refaz alterações no documento.

![Cronograma com progresso ajustável e nota pessoal presa ao bloco](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-gantt-note.png)

---

## 2. Os 21 Blocos com Estado Interativo de Ida e Volta

Todos os **21 tipos de bloco interativos** contam com serialização validada em `Interaction`, leitura pelo agente via `atlas_get` e geração automática de resumo em linguagem natural (`describeChanges` em `pt-BR` e `en`):

| Categoria | Bloco (`type`) | O que o usuário faz | Onde fica salvo (`state`) |
| --- | --- | --- | --- |
| **Layout** | `table` | Edita células com clique duplo, navega com `Tab`/`Shift+Tab`/`ArrowUp`/`ArrowDown`, cancela com `Escape`, cria **+ Nova linha**, ordena (inclusive datas `ISO` e `DD/MM/AAAA` em ordem cronológica, vazios no fim) e filtra sem acentos | `cells`, `added_rows`, `sort_column`, `sort_direction`, `query` |
| **Layout** | `steps_list` | Abre etapas e marca passos como concluídos | `checked` |
| **Formulários** | `form` | Preenche múltiplos campos tipados e prepara envio ao chat | `fields` |
| **Formulários** | `short_answer`, `long_answer` | Digita respostas curtas ou longas | `value` |
| **Formulários** | `number_input` | Informa número respeitando `min`/`max` e unidade | `number` |
| **Formulários** | `date_picker`, `date_range` | Escolhe uma data ou período `início → fim` | `value` / `start`, `end` |
| **Formulários** | `single_choice`, `multi_choice` | Seleciona uma ou várias opções | `selected` |
| **Controles** | `checklist`, `checklist_group` | Marca/desmarca itens simples ou agrupados | `checked` |
| **Controles** | `toggle`, `slider`, `rating`, `segmented` | Liga/desliga, desliza valor contínuo, avalia por estrelas ou alterna segmento | `on`, `number`, `selected` |
| **Controles** | `poll`, `quiz`, `flashcards` | Vota em enquete, responde quiz com correção imediata ou marca cartões dominados | `selected`, `checked` |
| **Informações** | `product`, `collection` | Escolhe variante de produto ou seleciona itens para comparar lado a lado | `selected` |
| **Aplicações** | `document` | Edita texto/Markdown diretamente no local | `value` |
| **Aplicações** | `calculator` | Ajusta controles deslizantes vendo o cálculo atualizar na hora | `fields` |
| **Aplicações** | `kanban` | Move tarefas entre colunas (revertem limpo ao voltar à coluna original) | `columns` |
| **Aplicações** | `decision_tree` | Percorre escolhas guiadas até uma recomendação | `path` |
| **Aplicações** | `budget_planner` | Ajusta quantidades vendo subtotal e saldo frente ao teto (`limit_cents`) | `quantities` |
| **Planejamento** | `gantt` | Abre tarefa e ajusta progresso (`0%`–`100%`) ou marca concluída/reaberta | `progress` |
| **Planejamento** | `matrix` | Arrasta cartões (ou move por setas) entre quadrantes 2×2 | `quadrants` |

> Além disso, blocos visuais como **`series`** trazem **mira vertical interativa** e barra `.series-readout` ao passar o mouse ou focar pontos, **`calendar`** navega entre meses e abre eventos (virando agenda em telas estreitas), **`tree`** recolhe/expande ramos e **`places`/`glossary`** oferecem busca instantânea sem acentos.

![Gráfico de séries com mira vertical interativa e barra de leitura ao vivo](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-series.png)

![Busca rápida ao vivo filtrando os blocos do canvas e tabela editada](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-filter.png)

![Tabela editável com nova linha e menu do bloco](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-table.png)

![Matriz de prioridades com cartões arrastáveis](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-matrix.png)

![Calendário mensal com evento selecionado](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-calendar.png)

---

## 3. Como o Agente Recebe o que Você Mudou

### No Hermes Desktop, Webapp, Dashboard e App Independente
1. A cada interação no canvas, um rascunho é gravado após `700 ms` (`PUT /canvases/{id}/draft`), protegido por token de concorrência.
2. Quando você envia sua próxima mensagem naquela conversa, o gancho `pre_llm_call` consulta os canvases ligados por `session_id` **ou `session_key`** (resistente à compressão de histórico do Hermes) e injeta **uma única vez** um lembrete conciso para o modelo chamar `atlas_get`.
3. Se você quiser explicitar imediatamente na caixa de mensagem o que alterou, clique em **Enviar alterações ao chat** na barra do canvas embutido: um resumo legível é inserido na sua caixa de texto para você revisar antes de enviar.
4. Na versão **`1.2.1`**, se o agente chamar `atlas_update` ou `atlas_export` enquanto você tiver edições em rascunho (`canvas_draft`) ou abertas no workspace (`workspace.current`), **`live_state()` mescla e preserva suas edições automaticamente**, sem sobrescrever seu trabalho!

### No Portal Atlas Web e outros Apps que Enquadram o Canvas
1. O quadro (`viewer.html`) emite `postMessage` `{type: "state", canvas, changes, changed}` para o aplicativo hospedeiro.
2. O aplicativo guarda o estado no `localStorage` daquela conversa (restaurando-o via `hello` ao reabrir a página).
3. Ao clicar em **Enviar alterações ao Atlas**, o resumo gerado por `describeChanges` entra na caixa de mensagem para revisão e envio.

![Resumo de alterações pronto na caixa de mensagem do chat](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-changes.png)

---

## 4. Exportações em 6 Formatos (100% Offline)

Todas as exportações respeitam o estado atual do usuário (notas, células editadas, linhas adicionadas, progresso, filtro e idioma) e funcionam sem acesso externo à rede:

| Formato | Onde usar | Detalhes técnicos (`1.2.1`) |
| --- | --- | --- |
| **HTML interativo (`~569 KB`)** | Navegador desktop/celular, e-mail, WhatsApp/Telegram | Arquivo único autossuficiente (`viewer.html`) com CSP por hash SHA-256; continua 100% interativo offline. |
| **PNG** | Apresentações, documentos, mensagens rápidas | Renderização vetorial via `foreignObject` SVG em alta definição, expandindo contêineres roláveis para não cortar listas/tabelas e resolvendo todas as variáveis `--atlas-*` (compatível com Chrome, Edge, Firefox e Safari/WebKit). |
| **PDF (A4)** | Relatórios formais, arquivamento, impressão | Paginação A4 gerada localmente sem bibliotecas externas; na `1.2.1`, analisa faixas horizontais de espaço em branco para evitar cortar linhas de texto ou cartões ao meio. |
| **CSV (Excel)** | Excel, Google Sheets, Power BI | BOM UTF-8 (acentos perfeitos no Excel), inclui células editadas + `added_rows`, e neutraliza prefixos `=`, `+`, `-`, `@` contra injeção de fórmulas. |
| **Markdown** | Notas (Obsidian, Notion, GitHub), terminal | Converte todos os 77 tipos de bloco (tabelas GFM, gabaritos de quiz, votos de poll, notas de bloco, cercas dinâmicas de código). |
| **JSON** | Automação, versionamento, backup | Estrutura declarativa completa validada do `Canvas` (`schema_version: "1.0"`). |
