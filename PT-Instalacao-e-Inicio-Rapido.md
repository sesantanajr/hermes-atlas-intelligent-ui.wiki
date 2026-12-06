> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Installation-and-Quick-Start)**

# Instalação e Início Rápido

O **Atlas Intelligent UI** instala-se em segundos diretamente pelo gerenciador de plugins do Hermes Agent — sem exigir `npm` nem pacotes Python extras na máquina de destino.

---

## 1. Requisitos

| Componente | Versão | Detalhe |
| --- | --- | --- |
| **Hermes Agent** | `>= 0.21.0` | Recomendado **`>= 0.23.6`** para extensão no Desktop/Webapp em todos os perfis via RPC e `/atlas` imediato (`busy_policy="dispatch"`). |
| **Python (do Hermes)** | `3.11` – `3.14` | Usa apenas `sqlite3` padrão + `pydantic`, `fastapi`, `httpx` e `uvicorn` que já vêm no Hermes. |
| **Node.js** | Não necessário | Exigido apenas para desenvolvimento local (`Node 22+`). |

---

## 2. Instalar em Um ou Vários Perfis

```sh
# Perfil padrão (~/.hermes)
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable

# Perfis adicionais do Hermes (cada perfil tem seus próprios plugins e banco SQLite)
hermes -p atlas-ai plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
hermes -p atlas-code plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
```

---

## 3. Ativar em Cada Interface

### Hermes Desktop e Hermes Webapp
1. Abra **Capacidades → Plugins** (*Capabilities → Plugins*).
2. Na linha **Atlas Intelligent UI**, ligue **ambas as chaves**:
   - **Agente (*Agent*)**: ferramentas `atlas_*`, comando `/atlas`, gancho `pre_llm_call` e skill.
   - **Desktop**: canvas vivo dentro da conversa e página **Atlas** na barra lateral.
3. Se o Desktop estava aberto durante a instalação no terminal, clique em **Reescanear**.

![Página Atlas no Hermes Desktop conectada ao vivo](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-atlas-page.png)

### Portal Atlas Web e Atlas Desktop
Nenhuma configuração adicional na interface: assim que o plugin está habilitado no perfil do bot (`atlas-ai`, `default`, etc.), qualquer resposta com `::atlas{id="…" rev="…"}` abre o quadro interativo automaticamente.

### Dashboard Web (`hermes dashboard`)
Recarregue a página no navegador para ver a aba **Atlas** (se rodar em `systemd`, execute `systemctl restart hermes-dashboard.service` uma vez).

### Listas explícitas de `platform_toolsets`
Se o seu `config.yaml` define listas explícitas por plataforma, inclua o toolset `atlas`:

```sh
hermes tools enable atlas --platform cli
```

---

## 4. Verificar Saúde Completa (`doctor --live`)

```sh
hermes plugins doctor atlas-intelligent-ui
hermes atlas doctor --live
```

Todas as **13 verificações** devem exibir `[ok]`:

```text
Diagnóstico do Atlas Intelligent UI 1.2.1
  [ok] versions: 1.2.1 in hermes_atlas, plugin.yaml, dashboard/manifest.json, package.json
  [ok] plugin files: 6 entry files present
  [ok] built assets: standalone app and HTML export available
  [ok] declared tools: 7 tools declared and registered
  [ok] python libraries: pydantic, fastapi, httpx and uvicorn importable
  [ok] block catalogue: 77 block types, every example validates
  [ok] library: 0 canvases in .../plugin-data/atlas-intelligent-ui/atlas.db
  [ok] earlier install: nothing left from hermes-atlas
  [ok] install record: HEAD matches .install-metadata.json
  [ok] desktop extension: reconciled in .../desktop-plugins/atlas-intelligent-ui
  [ok] hermes reach: plugin RPC and turn client available: every profile, every chat app
  [ok] toolset: atlas is offered on every platform with an explicit list
  [ok] hermes gateway: connected, model Atlas
Tudo certo.
```

---

## 5. Primeiros Prompts para Experimentar

- *"Monte um painel executivo da migração Microsoft 365 com indicadores, ritmo semanal vs. meta, ondas no Gantt, custos por diretoria e matriz de riscos."*
- *"Crie um simulador mensal de reservas Cloud FinOps com teto de R$ 45 mil, gráfico de cascata e quadro Kanban da sprint."*
- *"Compare três notebooks corporativos num canvas com tabela pesquisável, notas e recomendação."*
- *"Monte um calendário de estudos para a certificação AZ-104 com flashcards e um quiz comentado."*
