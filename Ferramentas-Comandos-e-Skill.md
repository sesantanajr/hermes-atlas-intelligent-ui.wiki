# Ferramentas, Comandos e Skill

O **Atlas Intelligent UI** registra **7 ferramentas** no toolset `atlas`, **1 gancho** (`pre_llm_call`), **1 skill** (`atlas-intelligent-ui:canvas`), **1 comando de conversa** (`/atlas`) e **1 subcomando de CLI** (`hermes atlas`). As definições das 7 ferramentas somam apenas ~1.800 tokens de contexto.

---

## 1. As 7 Ferramentas do Agente

Toda ferramenta retorna um objeto JSON com `"success": true | false`. Quando uma validação falha, `"error"` aponta exatamente o bloco, o campo inválido e os campos aceitos por aquele tipo de bloco (`1.2.1`), permitindo que o modelo corrija na tentativa seguinte sem adivinhação.

### `atlas_components`
Consulta o catálogo dos 77 blocos.
- **Sem argumentos**: lista os 77 tipos divididos nas 9 categorias, com resumo de uma frase por tipo.
- **`type="gantt"` ou `types=["gantt", "matrix", "series"]`** (até 6 de uma vez): devolve o JSON Schema exato e um exemplo validado pronto para uso.
- **`q="fluxograma"`**: busca bilíngue PT/EN com mapa de sinônimos (`1.2.1`: `"cronograma"` → `gantt`, `"orcamento"` → `budget_planner`, `"enquete"` → `poll`, etc.) e busca multi-termo.
- **`category="data"`**: filtra por ID de categoria (`text`, `layout`, `forms`, `controls`, `data`, `media`, `info`, `apps`, `planning`). Se uma categoria inválida for passada, devolve `valid_categories`.

### `atlas_render`
Valida um canvas novo, grava a revisão `1` na biblioteca do perfil, cria o vínculo com a sessão (`session_id` + `session_key`) e devolve como apresentá-lo na superfície atual (`show`: `file`, `directive`, `text` ou `either`).
- Aceita tanto `{"canvas": {"title": "…", "blocks": […]}}` quanto a forma direta desempacotada `{"title": "…", "blocks": […]}` (`1.2.1`).
- Até **32 blocos** por canvas e teto de **256 KB** por revisão JSON.

### `atlas_update`
Atualiza incrementalmente um canvas existente sem precisar reenviar os blocos que não mudaram, gerando uma nova revisão imutável.
- **Parâmetros**: `id`, `expected_revision` (controle otimista de concorrência) e `operations` (lista atômica de até 40 operações).
- **Preservação de estado ao vivo (`1.2.1`)**: aplica as operações sobre `store.live_state()` (mesclando rascunhos não salvos `canvas_draft` ou edições abertas no workspace) para nunca perder notas, células editadas ou marcações do usuário.

| Operação (`op`) | Parâmetros | Comportamento |
| --- | --- | --- |
| `add_block` | `block`, opcional `before` | Insere novo bloco no fim ou antes do bloco `before`. |
| `replace_block` | `block` (mesmo `id`) | Substitui o bloco. Se mantiver o mesmo `type`, higieniza o estado interativo contra os novos itens e preserva `width`/`collapsed`/`note` não-padrão; se trocar o `type`, mantém apenas `chrome` não-padrão. |
| `remove_block` | `id` | Remove o bloco pelo `id`. |
| `move_block` | `id`, opcional `before` | Reposiciona o bloco (`before == id` é tratado como no-op seguro). |
| `set` | `field` (`title` \| `description`), `text` | Atualiza título ou descrição do canvas. |
| `set_sources` | `sources: [{title, url}]` | Substitui a lista de fontes verificadas do canvas. |
| `set_state` | `id`, `state` (`{}` limpa) | Define ou limpa o estado interativo de um bloco preservando layout/nota quando aplicável. |

### `atlas_get`
Lê um canvas junto com o estado atual do usuário (`unsaved_user_changes`, `cells`, `added_rows`, `note`, `progress`, `checked`, `fields`, `quadrants`, `width`, `collapsed` e ordem atual dos blocos).
- **`view="full"`** (padrão): JSON completo (se exceder o limite seguro de contexto, retorna automaticamente um `outline` com `too_large: true` sem marcar as edições do usuário como já vistas).
- **`view="outline"`**: apenas `id`, `type` e `title` de cada bloco (também preserva o aviso de alterações não vistas).
- **`view="text"`**: renderização Markdown completa do canvas.
- **`blocks=["custos", "cronograma"]`**: carrega apenas os blocos solicitados.

### `atlas_list`
Pesquisa canvases da biblioteca do perfil ativo ordenados do mais recente ao mais antigo (`q` sem diferenciação de maiúsculas ou acentos, `limit`, `offset`).

### `atlas_export`
Gera um arquivo em `<HERMES_HOME>/plugin-data/atlas-intelligent-ui/exports/` nos formatos `html` (padrão, interativo), `markdown` ou `json` — já incorporando rascunhos ao vivo do usuário quando `revision` não é fixada — e devolve a linha `MEDIA:<caminho>` pronta para anexar na resposta.

### `atlas_resources`
Lê de forma instantânea e somente-leitura os contadores do sistema operacional da máquina onde o Hermes roda: espaço em disco da raiz, RAM disponível, swap, `loadavg` (1/5/15 min) e contagem de CPUs. Pode ser ocultada via `resources_tool: false`.

---

## 2. Comando `/atlas` na Conversa

Disponível em todas as superfícies de conversa do Hermes. No Hermes `0.23+`, é registrado com `busy_policy="dispatch"`, respondendo imediatamente mesmo se houver um turno em execução:

```text
/atlas                                    resumo da biblioteca e canvases recentes
/atlas list [termo]                       busca canvases por título (sem diferenciar acentos)
/atlas show <id ou título> [revisão]      exibe o canvas inteiro em Markdown (suporta títulos com ano, ex.: "Orçamento 2026")
/atlas export <id ou título> [html|md|json]  exporta e entrega o arquivo
```

---

## 3. CLI `hermes atlas` no Terminal

```sh
hermes atlas status                       # versão, pasta de dados e contagem de canvases do perfil
hermes atlas list [termo]                 # lista canvases recentes do perfil
hermes atlas show <id ou título> [rev]    # imprime o canvas em Markdown no terminal
hermes atlas export <id> [html|md|json]   # grava a exportação e imprime o caminho
hermes atlas doctor [--live] [--json]     # executa as 12 (ou 13 com --live) verificações de saúde
hermes atlas migrate                      # copia biblioteca/opções legadas da 1.0 (hermes-atlas)
hermes atlas serve [--port 7331]          # inicia o aplicativo web independente em 127.0.0.1
```

> Para operar sobre outro perfil, use o seletor nativo do Hermes: `hermes -p <perfil> atlas doctor --live`. Com `plugins.isolation: host`, você também pode executar `python -m hermes_atlas <subcomando>` diretamente na pasta do plugin.

---

## 4. A Skill `atlas-intelligent-ui:canvas`

Registrada automaticamente via `ctx.register_skill`, a skill (`skills/canvas/SKILL.md`) orienta o modelo em quatro decisões críticas:
1. **Quando criar um canvas** (painéis, comparações, cronogramas, tabelas ricas, formulários, estudos) vs. quando responder apenas em texto curto.
2. **Tabela rápida de formatos (`Quick block shapes`, `1.2.1`)**: traz os campos exatos dos blocos mais frequentes diretamente na skill, evitando chamadas extras a `atlas_components` em pedidos rotineiros e economizando latência/tokens.
3. **Como compor bons painéis**: combinar indicadores (`metric` em `width: "half"`) no topo com blocos analíticos (`series`, `table`, `gantt`, `matrix`) abaixo, sem repetir todo o conteúdo do canvas em prosa.
4. **Como atualizar em vez de recriar**: ler com `atlas_get` quando houver mudanças do usuário e aplicar `atlas_update` com `expected_revision`.
