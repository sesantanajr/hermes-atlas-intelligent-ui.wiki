# Configuração, Perfis e Diagnóstico

O **Atlas Intelligent UI** funciona imediatamente após a instalação sem exigir ajustes manuais, mas oferece opções finas por perfil e um diagnóstico completo de 13 pontos (`hermes atlas doctor --live`).

---

## 1. Opções do Plugin (`config.yaml`)

Para visualizar ou editar interativamente no Hermes:

```sh
hermes plugins config atlas-intelligent-ui
```

Ou no `config.yaml` do perfil sob `plugins.entries.atlas-intelligent-ui.settings`:

| Opção | Padrão | Valores aceitos | Efeito |
| --- | --- | --- | --- |
| `reply_style` | `"auto"` | `auto`, `file`, `directive`, `text` | Controla como `atlas_render` e `atlas_update` pedem ao modelo para entregar o canvas. `auto` escolhe automaticamente pela superfície (`MEDIA:` no Hermes Desktop/Webapp, `::atlas{…}` no Portal Atlas / Atlas Desktop / chat do Atlas, texto em CLI e mensageiros). |
| `context_hints` | `true` | `true`, `false` | Quando `true`, o gancho `pre_llm_call` avisa o agente (uma única vez por mudança) que o usuário editou um canvas criado naquela sessão. |
| `resources_tool` | `true` | `true`, `false` | Liga ou desliga a oferta da ferramenta `atlas_resources` ao modelo. |
| `locale` | `"auto"` | `auto`, `pt-BR`, `en` | Idioma de `/atlas`, `hermes atlas` e das páginas exportadas. Em `auto`, acompanha `display.language` do Hermes ou o idioma do navegador/host. |

> As opções são lidas a cada chamada via `ctx.get_config` (com fallback `load_config_readonly`), portanto entram em vigor sem reiniciar o gateway.

---

## 2. Variáveis de Ambiente e Servidor de API do Hermes

Canvases na conversa, ferramentas `atlas_*`, biblioteca SQLite e exportações **não dependem** do servidor de API HTTP do Hermes. Apenas o **chat próprio embutido** na aba do Dashboard Web e no aplicativo independente (`hermes atlas serve`) conversa com o servidor de API (`/v1/runs`).

| Variável | Onde configurar | Função |
| --- | --- | --- |
| `API_SERVER_ENABLED=true` | `<HERMES_HOME>/.env` | Liga o servidor HTTP `/v1` no processo do `hermes gateway`. |
| `API_SERVER_KEY=<segredo>` | `<HERMES_HOME>/.env` | Chave Bearer lida automaticamente pelo Atlas via `secret_scope` (ou `.env` no modo `serve`). |
| `ATLAS_HERMES_URL` | Ambiente (opcional) | Sobrescreve o endereço padrão da API (`http://127.0.0.1:8642/v1`, ou `http://127.0.0.1:8642/p/<perfil>/v1` em perfis secundários). |
| `ATLAS_HERMES_API_KEY` | Ambiente / Secret scope (opcional) | Chave específica para o Atlas, caso queira separar de `API_SERVER_KEY`. |
| `ATLAS_DATA_DIR` | Ambiente (opcional) | Pasta alternativa para o banco `atlas.db` no aplicativo independente (`hermes atlas serve`). |

---

## 3. Isolamento Multi-Perfil e Armazenamento (`atlas.db`)

Cada perfil do Hermes mantém seus dados completamente isolados em:

```text
<HERMES_HOME>/plugin-data/atlas-intelligent-ui/
├── atlas.db          # Banco SQLite (modo WAL, busy_timeout=5000, synchronous=NORMAL)
└── exports/          # Últimas 60 exportações geradas (HTML, Markdown, JSON)
```

Para perfis nomeados (`hermes -p atlas-ai`), `<HERMES_HOME>` resolve automaticamente para `~/.hermes/profiles/atlas-ai`. Mesmo que dois processos apontem para um diretório compartilhado, a chave de proprietário (`owner`) separa perfil e gateway.

### Backup e Restauração
Como o `atlas.db` usa SQLite em modo `WAL`, faça backup copiando a pasta `plugin-data/atlas-intelligent-ui/` inteira (incluindo eventuais arquivos `-wal` e `-shm`) ou usando `sqlite3 atlas.db ".backup backup-atlas.db"`. `hermes plugins remove atlas-intelligent-ui` **preserva** `plugin-data/` intacta.

---

## 4. Guia Completo do `hermes atlas doctor --live`

`hermes atlas doctor` é **100% somente-leitura** (`?mode=ro` no SQLite): nunca cria bancos, pastas nem altera configurações. Veja o que cada uma das 13 verificações garante e como agir se aparecer `[aviso]` ou `[falha]`:

| Verificação | O que confere | Como resolver avisos/falhas |
| --- | --- | --- |
| `versions` | Coerência de versão entre `hermes_atlas`, `plugin.yaml`, `dashboard/manifest.json` e `package.json`. | Rode `hermes plugins update atlas-intelligent-ui`. |
| `plugin files` | Presença dos 6 arquivos de entrada (`__init__.py`, manifesto, `plugin_api.py`, `dashboard/dist/index.js`, `desktop/plugin.js`, `SKILL.md`). | Reinstale ou execute `npm run build` num checkout de desenvolvimento. |
| `built assets` | Presença do app independente (`static/index.html`) e do template de exportação (`assets/viewer.html`). | `npm ci && npm run build` (em desenvolvimento). |
| `declared tools` | Igualdade exata entre `provides_tools` no `plugin.yaml` e os schemas registrados em Python. | Atualize o clone para uma versão íntegra. |
| `python libraries` | Importação de `pydantic >= 2`, `fastapi`, `httpx` e `uvicorn`. | Execute o Hermes usando o ambiente Python oficial do Hermes Agent. |
| `block catalogue` | Valida o exemplo de todos os **77 tipos de bloco** contra os schemas Pydantic reais. | Garante integridade total do catálogo em produção. |
| `library` | Abre `atlas.db` em modo somente-leitura, executa `PRAGMA quick_check` e conta canvases. | Se falhar integridade SQLite, restaure `atlas.db` do backup. |
| `earlier install` | Procura restos da versão `1.0` (`plugins/hermes-atlas`, entradas antigas em `config.yaml` ou `desktop-plugins/hermes-atlas`). | Siga [Migração e Atualização](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Migracao-e-Atualizacao). |
| `install record` (`1.2.1`) | Confere se `plugins/.install-metadata.json` (`revision`) coincide com o `.git/HEAD` do plugin. | Rode `hermes plugins update atlas-intelligent-ui`. |
| `desktop extension` (`1.2.1`) | Verifica se `~/.hermes/desktop-plugins/atlas-intelligent-ui/plugin.js` tem exatamente o mesmo SHA-256 de `desktop/plugin.js`. | No Hermes Desktop/Webapp, clique em **Capacidades → Plugins → Reescanear**. |
| `hermes reach` | Verifica suporte a `register_rpc` e `turn_client` no Hermes instalado. | Atualize o Hermes Agent para `0.23.6+`. |
| `toolset` | Detecta se `atlas` está em `agent.disabled_toolsets` ou ausente de listas explícitas `platform_toolsets.*`. | Rode `hermes tools enable atlas --platform <nome>`. |
| `hermes gateway` (`--live`) | Consulta `/v1/capabilities` no gateway do perfil e confirma suporte a execuções duráveis (`atlas_compatible`). | Verifique se `hermes-gateway` está ativo e se `API_SERVER_ENABLED=true` consta no `.env`. |
