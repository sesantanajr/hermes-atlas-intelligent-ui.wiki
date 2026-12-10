> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Installation-and-Quick-Start)**

# Instalação, Atualização e Início Rápido (`v1.4.0`)

O **Atlas Intelligent UI `1.4.0`** instala-se em segundos diretamente pelo gerenciador de plugins do Hermes Agent — sem exigir `npm` nem pacotes Python extras na máquina de destino, e já traz **100% dos recursos ativados por padrão**.

---

## 1. Requisitos

| Componente | Versão | Detalhe |
| --- | --- | --- |
| **Hermes Agent** | `>= 0.21.0` | Validado integralmente no **Hermes Agent `v1.0.0`** (*The Olympus Release*) e `v0.23.6+` (RPC multi-perfil no Desktop/Webapp e `/atlas` imediato com `busy_policy="dispatch"`). |
| **Python (do Hermes)** | `3.11` – `3.14` | Usa `sqlite3` padrão + `pydantic`, `fastapi`, `httpx` e `uvicorn` nativos do Hermes (e `Pillow` opcional para WebP inline ainda menor). |
| **Node.js** | Não necessário | Exigido apenas para compilar alterações locais em `src/` (`Node 22+`). |

---

## 2. Instalar ou Atualizar em Um ou Vários Perfis

```sh
# Instalar no perfil padrão (~/.hermes)
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable

# Instalar em perfis adicionais do Hermes (use SEMPRE clone real por perfil, nunca symlinks!)
hermes -p atlas-ai plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
hermes -p atlas-code plugins install sesantanajr/hermes-atlas-intelligent-ui --enable

# Atualizar instalações existentes para a v1.4.0
hermes plugins update atlas-intelligent-ui
hermes -p atlas-ai plugins update atlas-intelligent-ui
```

> **Importante — Por que nunca usar `ln -s` (symlink) em `plugins/` entre perfis:**  
> O atualizador oficial do Hermes (`hermes plugins update`) **recusa atualizar qualquer pasta de plugin que seja um link simbólico**, exibindo:  
> `Error: Plugin 'atlas-intelligent-ui' is a link to ..., outside the plugins directory, and Hermes does not change files there.`  
> Se algum perfil antigo usava symlink, basta remover o link (`rm ~/.hermes/profiles/<perfil>/plugins/atlas-intelligent-ui` — seus dados em `plugin-data/` continuam intactos!) e rodar `hermes -p <perfil> plugins install sesantanajr/hermes-atlas-intelligent-ui --enable`.

---

## 3. Ativar em Cada Interface

### Hermes Desktop e Hermes Webapp
1. Abra **Capacidades → Plugins** (*Capabilities → Plugins*).
2. Na linha **Atlas Intelligent UI**, ligue **ambas as chaves**:
   - **Agente (*Agent*)**: 7 ferramentas `atlas_*`, comando `/atlas`, gancho proativo `pre_llm_call`, motor de pôsteres em 4 estágios e skill.
   - **Desktop**: canvas vivo dentro da conversa e página **Atlas** na barra lateral.
3. Se o Desktop estava aberto durante a instalação ou atualização no terminal, clique em **Reescanear**.

![Página Atlas no Hermes Desktop conectada ao vivo na v1.4.0](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-atlas-page.png)

### Portal Atlas Web e Atlas Desktop
Nenhuma configuração adicional na interface: assim que o plugin está habilitado no perfil do bot (`atlas-ai`, `default`, etc.), qualquer resposta com `::atlas{id="…" rev="…"}` abre o quadro interativo integral (até `16.000 px`, `loading="eager"`) automaticamente.

### Dashboard Web (`hermes dashboard`)
Recarregue a página no navegador para ver a aba **Atlas** (se rodar em `systemd`, execute `systemctl restart hermes-dashboard.service` uma vez).

### Listas explícitas de `platform_toolsets`
Se o seu `config.yaml` define listas explícitas por plataforma, inclua o toolset `atlas`:

```sh
hermes tools enable atlas --platform cli
```

---

## 4. Verificar Saúde Completa (`doctor --live` — 14 Checagens)

```sh
hermes plugins doctor atlas-intelligent-ui
hermes atlas doctor --live
```

Todas as **14 verificações** devem exibir `[ok]`:

```text
Diagnóstico do Atlas Intelligent UI 1.4.0
  [ok] versions: 1.4.0 in hermes_atlas, plugin.yaml, dashboard/manifest.json, package.json
  [ok] plugin files: 6 entry files present
  [ok] built assets: standalone app and HTML export available
  [ok] declared tools: 7 tools declared and registered
  [ok] python libraries: pydantic, fastapi, httpx and uvicorn importable
  [ok] block catalogue: 77 block types, every example validates
  [ok] library: 12 canvases in .../plugin-data/atlas-intelligent-ui/atlas.db
  [ok] earlier install: nothing left from hermes-atlas
  [ok] install record: HEAD matches .install-metadata.json
  [ok] desktop extension: reconciled in .../desktop-plugins/atlas-intelligent-ui
  [ok] profile fleet: 11 profiles aligned on 1.4.0
  [ok] hermes reach: plugin RPC and turn client available: every profile, every chat app
  [ok] toolset: atlas is offered on every platform with an explicit list
  [ok] hermes gateway: connected, model Atlas
Tudo certo.
```

---

## 5. Primeiros Prompts para Experimentar

- *"Melhores filmes já lançados em 2026 — traga o ranking completo e os destaques que mais recomenda."*
- *"Monte um painel executivo da migração Microsoft 365 com indicadores, ritmo semanal vs. meta, ondas no Gantt, custos por diretoria e matriz de riscos."*
- *"Crie um simulador mensal de reservas Cloud FinOps com teto de R$ 45 mil, gráfico de cascata e quadro Kanban da sprint."*
- *"Compare Claude Opus, GPT-5 e Gemini 2.5 lado a lado com tabela completa, radar multicritério e recomendação por perfil de uso."*
