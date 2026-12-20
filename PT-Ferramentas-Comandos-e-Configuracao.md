> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Tools-Commands-and-Configuration)**

# Ferramentas, Comandos e Configuração (`v2.0.0`)

O Atlas registra sete ferramentas. Os cinco controles booleanos vêm ligados e o idioma e o estilo de resposta usam o modo automático.

---

Use `atlas_components(format="plan", q="tabela dinâmica por semana")` para pedir até três formatos relevantes. Para ver somente o que mudou no rascunho, use `atlas_get(id="ID_DO_CANVAS", view="changes")`. O comando `atlas_update` exige a revisão de origem e verifica se o usuário alterou a edição em paralelo.

## 1. As 7 Ferramentas (`toolset: atlas`)

O Atlas normaliza nomes de campos conhecidos. Se a validação falhar, confira o caminho indicado e consulte `atlas_components` para obter o formato aceito.

| Ferramenta | Parâmetros principais | O que retorna / faz |
| --- | --- | --- |
| `atlas_components` | `type`, `types` (até 6), `format`, `q`, `category` | Lista os 80 blocos, busca em PT/EN com sinônimos ou devolve assinatura compacta `shape` (~93% menor que JSON Schema bruto) + exemplo válido. |
| `atlas_render` | `canvas: {title, description?, blocks, sources?}` | Resolve/cura automaticamente pôsteres `2:3` em `collection` e `entity` (4 estágios WebP/PNG inline), valida, grava a revisão `1` (`256 KB` texto / até `768 KB` com pôsteres inline), vincula `session_id` + `session_key` e orienta a entrega (`file`, `directive` ou `text`). |
| `atlas_update` | `id`, `expected_revision`, `operations` (até 40) | Atualiza incrementalmente preservando rascunhos ao vivo (`live_state`). Operações: **`patch_block`** (mescla campos / anexa linhas sem reenviar o bloco), `add_block`, `replace_block`, `remove_block`, `move_block`, `set`, `set_sources`, `set_state`. |
| `atlas_get` | `id`, `revision?`, `view` (`full`\|`outline`\|`text`\|`changes`), `blocks?` | Lê o canvas fundido ao estado atual do usuário (`cells`, `added_rows`, `note`, `progress`, `checked`, `fields`, `quadrants` e layout), trocando pôsteres base64 por `[inline-poster]` (`0` tokens desperdiçados). |
| `atlas_list` | `q?`, `limit?`, `offset?` | Busca por título na biblioteca do perfil ativo sem diferenciar maiúsculas ou acentos (`atlas_casefold`). |
| `atlas_export` | `id`, `revision?`, `format` (`html`\|`markdown`\|`json`) | Gera o arquivo em `exports/` (incluindo rascunhos ao vivo e pôsteres inline) e devolve `MEDIA:<caminho>`. |
| `atlas_resources` | *(nenhum)* | Lê disco da raiz, RAM livre, swap, CPUs e `loadavg` (1/5/15 min) em modo somente-leitura. |

---

## 2. Comando `/atlas` e CLI `hermes atlas`

### Na conversa (`/atlas`, com `busy_policy="dispatch"` no Hermes `0.23+` / `1.0`)
```text
/atlas                                        resumo da biblioteca e canvases recentes
/atlas list [termo]                           buscar por título sem diferenciar acentos
/atlas show <id ou título> [revisão]          exibir em Markdown (suporta títulos com ano, ex.: "Filmes 2026")
/atlas export <id ou título> [html|md|json]   exportar e anexar arquivo
```

### No terminal (`hermes atlas` ou `hermes -p <perfil> atlas`)
```sh
hermes atlas status                       # versão, caminho do banco e total de canvases
hermes atlas list [termo]                 # busca na biblioteca do perfil
hermes atlas show <id ou título> [rev]    # imprime o canvas em Markdown
hermes atlas export <id> [html|md|json]   # grava a exportação e exibe o caminho
hermes atlas doctor [--live] [--json]     # diagnóstico somente-leitura (14 verificações com --live)
hermes atlas migrate                      # migra biblioteca e opções da 1.0 (hermes-atlas)
hermes atlas serve [--port 7331]          # inicia o app web independente em 127.0.0.1
```

---

## 3. Configuração (`hermes plugins config atlas-intelligent-ui`)

| Opção | Padrão | Valores | Efeito |
| --- | :---: | --- | --- |
| `proactive_visual_routing` | `true` | `true`, `false` | Roteador proativo de intenção visual e busca ao vivo em `pre_llm_call` nas superfícies com canvas. |
| `auto_thumbnails` | `true` | `true`, `false` | Busca automática em 4 estágios (Wikimedia, Apple iTunes, OpenLibrary, SearXNG) e cura de URLs quebradas em `collection` e `entity`. |
| `inline_thumbnails` | `true` | `true`, `false` | Converte miniaturas resolvidas em WebP/PNG `data:image/` (`<= 96 KB`) imunes à CSP `sandbox` e exportações offline. |
| `context_hints` | `true` | `true`, `false` | Injeta aviso único no gancho `pre_llm_call` quando o usuário altera um canvas da sessão. |
| `resources_tool` | `true` | `true`, `false` | Habilita ou oculta a ferramenta somente-leitura `atlas_resources`. |
| `reply_style` | `auto` | `auto`, `file`, `directive`, `text` | Controla como o canvas é entregue na conversa (`auto` adapta-se automaticamente à superfície). |
| `locale` | `auto` | `auto`, `pt-BR`, `en` | Idioma de `/atlas`, `hermes atlas` e exportações (`auto` acompanha o Hermes/host). |

---

## 4. As 14 Verificações do `hermes atlas doctor --live`

1. **`versions`** — igualdade de versão (`2.0.0`) em `hermes_atlas`, `plugin.yaml`, `dashboard/manifest.json` e `package.json`.
2. **`plugin files`** — presença dos 6 arquivos de entrada obrigatórios.
3. **`built assets`** — presença do app independente e do template `viewer.html`.
4. **`declared tools`** — igualdade entre `provides_tools` e as ferramentas registradas.
5. **`python libraries`** — disponibilidade de `pydantic >= 2`, `fastapi`, `httpx` e `uvicorn`.
6. **`block catalogue`** — validação real dos 80 exemplos contra os schemas Pydantic.
7. **`library`** — integridade SQLite (`PRAGMA quick_check`) em modo somente-leitura (`?mode=ro`).
8. **`earlier install`** — ausência de resíduos conflitantes do antigo `hermes-atlas`.
9. **`install record`** — alinhamento entre `.git/HEAD` e `plugins/.install-metadata.json` e ausência de symlink bloqueando `hermes plugins update`.
10. **`desktop extension`** — igualdade SHA-256 entre `desktop/plugin.js` e `desktop-plugins/atlas-intelligent-ui/plugin.js`.
11. **`profile fleet`** — alinhamento de versão, commit `.git/HEAD`, `.install-metadata.json` e ausência de symlinks em todos os perfis do Hermes (`default` + `profiles/*`).
12. **`hermes reach`** — disponibilidade de `register_rpc` e `turn_client` no Hermes instalado.
13. **`toolset`** — oferta do toolset `atlas` nas listas `platform_toolsets`.
14. **`hermes gateway` (`--live`)** — conexão ativa com `/v1/capabilities` e suporte a Runs duráveis.
