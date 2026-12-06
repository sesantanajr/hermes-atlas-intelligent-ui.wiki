![Atlas Intelligent UI](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/hermes-atlas-cover.jpg)

# Atlas Intelligent UI — Official Wiki (PT-BR & English)

**Canvases interativos, declarativos e bidirecionais para [Hermes Agent](https://github.com/NousResearch/hermes-agent), Atlas Desktop e Portal Atlas Web.**  
**Interactive, declarative, round-trip canvases for [Hermes Agent](https://github.com/NousResearch/hermes-agent), Atlas Desktop, and the Atlas Web Portal.**

---

## Escolha seu idioma · Choose your language

| 🇧🇷 Documentação em Português | 🇺🇸 Documentation in English |
| --- | --- |
| **[1. Visão Geral e Como Funciona](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Visao-Geral-e-Como-Funciona)**<br/>O que o plugin faz, fluxo de ida e volta com o agente e tour visual. | **[1. Overview & How It Works](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Overview-and-How-It-Works)**<br/>What the plugin does, round-trip agent sync, and visual tour. |
| **[2. Instalação e Início Rápido](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Instalacao-e-Inicio-Rapido)**<br/>Instalação em 1 comando, múltiplos perfis (`-p`) e ativação nas interfaces. | **[2. Installation & Quick Start](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Installation-and-Quick-Start)**<br/>1-command setup, multi-profile (`-p`) installation, and UI switches. |
| **[3. Superfícies: Hermes e Atlas](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Superficies-Hermes-e-Atlas)**<br/>Hermes Desktop, Webapp, Portal Atlas, Atlas Desktop, Dashboard e CLI. | **[3. Surfaces: Hermes & Atlas](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Surfaces-Hermes-and-Atlas)**<br/>Hermes Desktop, Webapp, Atlas Portal, Atlas Desktop, Dashboard, and CLI. |
| **[4. Interatividade e Exportação](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Interatividade-e-Exportacao)**<br/>Os 21 blocos interativos, notas, tabelas, Gantt, séries e 6 exportações offline. | **[4. Interactivity & Exports](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Interactivity-and-Exports)**<br/>All 21 interactive blocks, notes, tables, Gantt, series, and 6 offline exports. |
| **[5. Catálogo dos 77 Blocos](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Catalogo-dos-77-Blocos)**<br/>Referência completa das 9 categorias, campos JSON e exemplos. | **[5. Complete 77-Block Catalogue](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-77-Block-Catalogue)**<br/>Full reference of all 9 categories, JSON fields, and examples. |
| **[6. Ferramentas, Comandos e Config](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Ferramentas-Comandos-e-Configuracao)**<br/>As 7 ferramentas `atlas_*`, `/atlas`, `hermes atlas`, skill e `doctor --live`. | **[6. Tools, Commands & Config](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Tools-Commands-and-Configuration)**<br/>All 7 `atlas_*` tools, `/atlas`, `hermes atlas`, skill, and `doctor --live`. |
| **[7. Arquitetura, Segurança e Dev](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Arquitetura-Seguranca-e-Desenvolvimento)**<br/>Ponte RPC, protocolo `postMessage` v1, CSP/sandbox, migração e build. | **[7. Architecture, Security & Dev](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Architecture-Security-and-Development)**<br/>RPC bridge, `postMessage` v1 protocol, CSP/sandbox, migration, and build. |

---

## O que ele faz · What it does

- **🇧🇷 Português**: Transforma respostas do Hermes Agent e dos bots Atlas em **painéis interativos reais** compostos por **77 tipos de bloco** validados (zero HTML/JS escrito pelo modelo). Você filtra, edita células, adiciona linhas, ajusta progresso no Gantt, move cartões em matrizes ou Kanban e anota decisões — e **tudo o que você mudou volta estruturado para o agente** na mensagem seguinte.
- **🇺🇸 English**: Turns Hermes Agent and Atlas bot replies into **real interactive workspaces** built from **77 validated block types** (zero model-written HTML/JS). You filter blocks, edit table cells, append rows, slide Gantt progress, move matrix or Kanban cards, and pin notes — and **everything you changed flows back to the agent** on your next turn.

| Hermes Desktop (Português) | Hermes Web Dashboard (English) |
| --- | --- |
| ![Hermes Desktop conversation in Portuguese](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-conversation.png) | ![Hermes Web Dashboard in English](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard-en.png) |
| **Atlas Desktop (`::atlas` nested frame)** | **Portal Atlas Web (`::atlas` dark theme)** |
| ![Atlas Desktop window with FinOps simulator](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/atlas-desktop-chat.png) | ![Atlas Web Portal framed canvas](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-dark.png) |

---

## Instalação em 1 comando · 1-Command Install

```sh
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
hermes atlas doctor --live
```
