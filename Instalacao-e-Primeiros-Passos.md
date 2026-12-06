# Instalação e Primeiros Passos

O **Atlas Intelligent UI** é distribuído como um pacote unificado do Hermes Agent: não exige `npm install` nem pacotes Python adicionais na máquina de destino, pois os bundles de interface já vêm compilados e verificados no repositório, e o backend usa apenas a biblioteca padrão do Python junto aos pacotes que já acompanham o Hermes (`pydantic`, `fastapi`, `httpx`, `uvicorn`).

---

## 1. Pré-requisitos

| Componente | Versão | Observação |
| --- | --- | --- |
| **Hermes Agent** | `>= 0.21.0` | Recomendado **`>= 0.23.6`** para extensão no Desktop/Webapp em todos os perfis via RPC, `turn_client`, `session_viewers` e `/atlas` imediato (`busy_policy="dispatch"`). |
| **Python (do Hermes)** | `3.11` – `3.14` | Nenhuma `python_dependencies` extra é instalada pelo plugin. |
| **Node.js** | Não necessário | Exigido apenas para quem for modificar `src/` e recompilar (`Node 22+`). |

---

## 2. Instalação Padrão

No terminal da máquina (ou VPS) onde o Hermes Agent roda:

```sh
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
```

Caso você tenha instalado sem `--enable`, ative o plugin explicitamente:

```sh
hermes plugins enable atlas-intelligent-ui
```

### Ambientes com múltiplos perfis (`-p <perfil>`)

No Hermes Agent (`0.23+`), **cada perfil possui sua própria pasta `plugins/` e sua própria biblioteca SQLite isolada**. Para habilitar os canvases também em perfis especialistas (por exemplo `atlas-ai`, `atlas-code`, `atlas-docs`, `atlas-personal`):

```sh
hermes -p atlas-ai plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
```

---

## 3. Ativação em Cada Interface

### Hermes Desktop e Hermes Webapp
1. Abra **Capacidades → Plugins** (*Capabilities → Plugins*).
2. Localize **Atlas Intelligent UI**. A linha exibe **duas chaves independentes**:
   - **Agente (*Agent*)**: habilita as 7 ferramentas `atlas_*`, o comando `/atlas`, o gancho `pre_llm_call` e a skill `atlas-intelligent-ui:canvas`.
   - **Desktop**: habilita o canvas interativo dentro da conversa e a página **Atlas** na barra lateral.
3. Após instalar pelo terminal, a chave **Desktop** inicia desligada por segurança — **ligue ambas as chaves**.
4. Se o Desktop já estava aberto durante a instalação no terminal, clique em **Reescanear** (*Rescan*).

### Portal Atlas Web e Atlas Desktop
Nenhuma extensão extra precisa ser instalada no navegador: o Portal Atlas e o Atlas Desktop interpretam nativamente a linha `::atlas{id="…" rev="…"}` gerada pelo plugin e abrem o quadro isolado (`viewer.html`) sincronizado ao tema e à caixa de mensagem. Certifique-se apenas de que o plugin esteja instalado e habilitado no perfil usado pelo bot (como `atlas-ai` ou `default`).

### Dashboard Web do Hermes (`hermes dashboard`)
Recarregue o navegador para exibir a aba **Atlas** ao lado de **Chat**. Se o serviço do dashboard roda continuamente via `systemd`, reinicie-o uma vez após a primeira instalação:

```sh
systemctl restart hermes-dashboard.service
```

### Listas explícitas de `platform_toolsets`
Se o seu `config.yaml` define listas manuais em `platform_toolsets` (por exemplo `cli`, `telegram`, `whatsapp`), garanta que o toolset `atlas` faça parte das plataformas onde você deseja canvases:

```sh
hermes tools enable atlas --platform cli
```

---

## 4. Verificando a Instalação

Execute os dois diagnósticos (o do Hermes e o específico do Atlas):

```sh
hermes plugins doctor atlas-intelligent-ui
hermes atlas doctor --live
```

Uma instalação saudável exibe **13 linhas `[ok]`**:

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
  [ok] install record: HEAD 34f2962 matches .install-metadata.json
  [ok] desktop extension: reconciled in .../desktop-plugins/atlas-intelligent-ui
  [ok] hermes reach: plugin RPC and turn client available: every profile, every chat app
  [ok] toolset: atlas is offered on every platform with an explicit list
  [ok] hermes gateway: connected
Tudo certo.
```

> Se aparecer algum `[aviso]`, consulte **[Configuração, Perfis e Diagnóstico](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Configuracao-Perfis-e-Diagnostico)** para a correção exata.

---

## 5. Primeiros Pedidos para Testar

Abra uma conversa com o Hermes (no Desktop, Webapp, Portal Atlas ou Dashboard) e experimente:

- *"Monte um painel da migração para o Microsoft 365 com indicadores, cronograma Gantt, orçamento e matriz de riscos."*
- *"Compare três notebooks até R$ 6.500 num canvas com tabela pesquisável, notas e recomendação."*
- *"Organize minhas tarefas da semana numa matriz de urgência × importância e num checklist por área."*
- *"Crie um calendário de estudos para a certificação AZ-104 com flashcards e um simulado rápido."*
- *"Transforme os dados abaixo num gráfico de séries mensais com metas e funil de conversão."*

Depois de receber o canvas:
1. Marque um item, edite uma célula da tabela com clique duplo ou prenda uma **nota pessoal** num bloco.
2. Envie a próxima mensagem normalmente (por exemplo: *"Atualize o orçamento considerando o que anotei"*).
3. O agente já receberá automaticamente o aviso das suas alterações e lerá o estado atualizado!
