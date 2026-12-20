> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Installation-and-Quick-Start)**

# Instalação, Atualização e Início Rápido (`v2.0.0`)

O gerenciador do Hermes instala o Atlas 2.0.0 com as interfaces prontas. A primeira instalação pode levar alguns minutos enquanto o Hermes prepara o ambiente. Use o mesmo perfil ao instalar, habilitar e abrir o plugin.

---

## 1. Requisitos

| Componente | Versão | Detalhe |
| --- | --- | --- |
| **Hermes Agent** | `>= 0.21.0` | [Testes de integração de 1.0.0 a 1.0.8](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/docs/COMPATIBILITY.md) |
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

# Atualizar instalações existentes para a v2.0.0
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

## 4. Verificar a instalação

```sh
hermes plugins doctor atlas-intelligent-ui --ci
hermes atlas doctor
```

Confirme a versão 2.0.0, as sete ferramentas, o gancho e os 80 exemplos. O diagnóstico lê o perfil ativo. Se o gateway já estiver configurado, `hermes atlas doctor --live` também verifica a conexão. Abra **Atlas → Descobrir → Abrir modelo** e salve uma versão para conferir a biblioteca.

## 5. Primeiros Prompts para Experimentar

- *"Melhores filmes já lançados em 2026 — traga o ranking completo e os destaques que mais recomenda."*
- *"Monte um painel executivo da migração Microsoft 365 com indicadores, ritmo semanal vs. meta, ondas no Gantt, custos por diretoria e matriz de riscos."*
- *"Crie um simulador mensal de reservas Cloud FinOps com teto de R$ 45 mil, gráfico de cascata e quadro Kanban da sprint."*
- *"Compare Claude Opus, GPT-5 e Gemini 2.5 lado a lado com tabela completa, radar multicritério e recomendação por perfil de uso."*
