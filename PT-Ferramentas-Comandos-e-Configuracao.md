> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Tools-Commands-and-Configuration)**

# Ferramentas, Comandos e Configuração

Esta página reúne a referência operacional completa do **Atlas Intelligent UI**: as 7 ferramentas do agente, comandos `/atlas` e `hermes atlas`, opções de configuração, armazenamento SQLite multi-perfil e as 13 checagens do `doctor --live`.

---

## 1. As 7 Ferramentas (`toolset: atlas`)

As definições das 7 ferramentas somam apenas ~1.800 tokens. Qualquer erro de schema retorna a localização exata do bloco e os campos aceitos para autocorreção imediata do modelo.

| Ferramenta | Parâmetros principais | O que retorna / faz |
| --- | --- | --- |
| `atlas_components` | `type`, `types` (até 6), `q`, `category` | Lista todos os 77 blocos, busca em PT/EN com sinônimos (`fluxograma`, `cronograma`, `orcamento`…) ou devolve JSON Schema + exemplo válido. |
| `atlas_render` | `canvas: {title, description?, blocks, sources?}` | Valida, grava a revisão `1`, vincula `session_id` + `session_key` e informa como exibir (`file`, `directive` ou `text`). Aceita também `{title, blocks}` direto no topo. |
| `atlas_update` | `id`, `expected_revision`, `operations` (até 40) | Atualiza incrementalmente preservando rascunhos ao vivo (`live_state`). Operações: `add_block`, `replace_block`, `remove_block`, `move_block`, `set`, `set_sources`, `set_state`. |
| `atlas_get` | `id`, `revision?`, `view` (`full`\|`outline`\|`text`), `blocks?` | Lê o canvas fundido ao estado atual do usuário (`cells`, `added_rows`, `note`, `progress`, `checked`, `fields`, `quadrants` e layout). |
| `atlas_list` | `q?`, `limit?`, `offset?` | Busca por título na biblioteca do perfil ativo sem diferenciar maiúsculas ou acentos (`atlas_casefold`). |
| `atlas_export` | `id`, `revision?`, `format` (`html`\|`markdown`\|`json`) | Gera o arquivo em `exports/` (incluindo rascunhos ao vivo) e devolve a linha `MEDIA:<caminho>`. |
| `atlas_resources` | *(nenhum)* | Lê disco da raiz, RAM livre, swap, CPUs e `loadavg` (1/5/15 min) em modo somente-leitura. |

---

## 2. Comando `/atlas` e CLI `hermes atlas`

### Na conversa (`/atlas`, com `busy_policy="dispatch"` no Hermes `0.23+`)
```text
/atlas                                        resumo da biblioteca e canvases recentes
/atlas list [termo]                           buscar por título sem diferenciar acentos
/atlas show <id ou título> [revisão]          exibir em Markdown (suporta títulos com ano, ex.: "Orçamento 2026")
/atlas export <id ou título> [html|md|json]   exportar e anexar arquivo
```

### No terminal (`hermes atlas` ou `hermes -p <perfil> atlas`)
```sh
hermes atlas status                       # versão, caminho do banco e total de canvases
hermes atlas list [termo]                 # busca na biblioteca do perfil
hermes atlas show <id ou título> [rev]    # imprime o canvas em Markdown
hermes atlas export <id> [html|md|json]   # grava a exportação e exibe o caminho
hermes atlas doctor [--live] [--json]     # diagnóstico somente-leitura (13 verificações com --live)
hermes atlas migrate                      # migra biblioteca e opções da 1.0 (hermes-atlas)
hermes atlas serve [--port 7331]          # inicia o app web independente em 127.0.0.1
```

---

## 3. Configuração (`hermes plugins config atlas-intelligent-ui`)

| Opção | Padrão | Valores | Efeito |
| --- | --- | --- | --- |
| `reply_style` | `auto` | `auto`, `file`, `directive`, `text` | Controla como o canvas é entregue na conversa (`auto` adapta-se automaticamente à superfície). |
| `context_hints` | `true` | `true`, `false` | Injeta aviso único no gancho `pre_llm_call` quando o usuário altera um canvas da sessão. |
| `resources_tool` | `true` | `true`, `false` | Habilita ou oculta a ferramenta `atlas_resources`. |
| `locale` | `auto` | `auto`, `pt-BR`, `en` | Idioma de `/atlas`, `hermes atlas` e exportações (`auto` acompanha o Hermes/host). |

Para o **chat próprio embutido** na aba do Dashboard Web e no `hermes atlas serve`, ative no `.env` do perfil: `API_SERVER_ENABLED=true` e `API_SERVER_KEY=<segredo>` (endereço padrão `http://127.0.0.1:8642/v1` ou `/p/<perfil>/v1`).

---

## 4. As 13 Verificações do `hermes atlas doctor --live`

1. **`versions`** — igualdade de versão em `hermes_atlas`, `plugin.yaml`, `dashboard/manifest.json` e `package.json`.
2. **`plugin files`** — presença dos 6 arquivos de entrada obrigatórios.
3. **`built assets`** — presença do app independente e do template `viewer.html`.
4. **`declared tools`** — igualdade entre `provides_tools` e as ferramentas registradas.
5. **`python libraries`** — disponibilidade de `pydantic >= 2`, `fastapi`, `httpx` e `uvicorn`.
6. **`block catalogue`** — validação real dos 77 exemplos contra os schemas Pydantic.
7. **`library`** — integridade SQLite (`PRAGMA quick_check`) em modo somente-leitura (`?mode=ro`).
8. **`earlier install`** — ausência de resíduos conflitantes do antigo `hermes-atlas`.
9. **`install record`** — alinhamento entre `.git/HEAD` e `plugins/.install-metadata.json`.
10. **`desktop extension`** — igualdade SHA-256 entre `desktop/plugin.js` e `desktop-plugins/atlas-intelligent-ui/plugin.js`.
11. **`hermes reach`** — disponibilidade de `register_rpc` e `turn_client` no Hermes instalado.
12. **`toolset`** — oferta do toolset `atlas` nas listas `platform_toolsets`.
13. **`hermes gateway` (`--live`)** — conexão ativa com `/v1/capabilities` e suporte a Runs duráveis.
