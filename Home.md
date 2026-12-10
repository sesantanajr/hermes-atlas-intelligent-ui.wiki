![Atlas Intelligent UI](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/hermes-atlas-cover.jpg)

# Atlas Intelligent UI `v1.4.0` — Official Wiki (PT-BR & English)

**Canvases interativos, proativos, declarativos e bidirecionais para [Hermes Agent](https://github.com/NousResearch/hermes-agent) (`v1.0.0`), Atlas Desktop e Portal Atlas Web — com 100% dos recursos ativos por padrão.**  
**Proactive, interactive, declarative, round-trip canvases for [Hermes Agent](https://github.com/NousResearch/hermes-agent) (`v1.0.0`), Atlas Desktop, and the Atlas Web Portal — with 100% of features active by default.**

---

## Escolha seu idioma · Choose your language

| 🇧🇷 Documentação em Português | 🇺🇸 Documentation in English |
| --- | --- |
| **[1. Visão Geral e Como Funciona](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Visao-Geral-e-Como-Funciona)**<br/>Curadorias nível ChatGPT (`v1.4.0`), pôsteres `2:3` automáticos, roteamento visual e ciclo de ida e volta. | **[1. Overview & How It Works](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Overview-and-How-It-Works)**<br/>ChatGPT-grade curations (`v1.4.0`), 4-stage `2:3` posters, proactive visual routing, and round-trip sync. |
| **[2. Instalação e Início Rápido](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Instalacao-e-Inicio-Rapido)**<br/>Instalação em 1 comando, atualização em múltiplos perfis (`-p`), regras anti-symlink e ativação. | **[2. Installation & Quick Start](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Installation-and-Quick-Start)**<br/>1-command install, multi-profile (`-p`) updates, anti-symlink guidance, and UI switches. |
| **[3. Superfícies: Hermes e Atlas](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Superficies-Hermes-e-Atlas)**<br/>Hermes Desktop, Webapp, Portal Atlas (`16.000 px` sem cortes), Atlas Desktop, Dashboard e CLI. | **[3. Surfaces: Hermes & Atlas](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Surfaces-Hermes-and-Atlas)**<br/>Hermes Desktop, Webapp, Atlas Portal (`16,000 px` unclipped), Atlas Desktop, Dashboard, and CLI. |
| **[4. Interatividade e Exportação](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Interatividade-e-Exportacao)**<br/>Os 21 blocos interativos, tabelas de 30 linhas inteiras, `highlight`/`badge` e 6 exportações offline. | **[4. Interactivity & Exports](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Interactivity-and-Exports)**<br/>All 21 interactive blocks, unclipped 30-row tables, `highlight`/`badge`, and 6 offline exports. |
| **[5. Catálogo dos 77 Blocos](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Catalogo-dos-77-Blocos)**<br/>Referência completa das 9 categorias, campos JSON (`highlight`, `badge`, `image_url`) e exemplos. | **[5. Complete 77-Block Catalogue](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-77-Block-Catalogue)**<br/>Full reference of all 9 categories, JSON fields (`highlight`, `badge`, `image_url`), and examples. |
| **[6. Ferramentas, Comandos e Config](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Ferramentas-Comandos-e-Configuracao)**<br/>As 7 ferramentas `atlas_*` (`patch_block`), as 7 configurações padrão e as 14 checagens do `doctor`. | **[6. Tools, Commands & Config](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Tools-Commands-and-Configuration)**<br/>All 7 `atlas_*` tools (`patch_block`), all 7 default-on settings, and all 14 `doctor` checks. |
| **[7. Arquitetura, Segurança e Dev](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Arquitetura-Seguranca-e-Desenvolvimento)**<br/>`intent.py`, motor de pôsteres em 4 estágios (`768 KB`), RPC, protocolo `postMessage` v1 e CSP/sandbox. | **[7. Architecture, Security & Dev](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Architecture-Security-and-Development)**<br/>`intent.py`, 4-stage poster engine (`768 KB`), RPC, `postMessage` v1 protocol, and CSP/sandbox. |

---

## O que a `v1.4.0` entrega · What `v1.4.0` delivers

- **🇧🇷 Português**: Transforma respostas do Hermes Agent (`v1.0.0`) e do Atlas em **curadorias editoriais com pôsteres `2:3` automáticos, rankings completos sem cortes e painéis interativos vivos** compostos por **77 tipos de bloco** validados — com **100% dos recursos ligados por padrão** e retorno automático do que você editar para o agente.
- **🇺🇸 English**: Upgrades Hermes Agent (`v1.0.0`) and Atlas replies into **ChatGPT-grade editorial curations with auto-resolved `2:3` posters, unclipped rankings, and live interactive workspaces** built from **77 validated block types** — with **100% of features enabled by default** and automatic round-trip sync of user edits back to the agent.

| Curadoria Editorial `v1.4.0` (Português) | Editorial Curation `v1.4.0` (English) |
| --- | --- |
| ![Curadoria 2026 com pôsteres 2:3 e ranking de 15 filmes sem cortes](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/curation-2026-showcase.png) | ![2026 curation with 2:3 posters and unclipped 15-film ranking](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/curation-2026-showcase-en.png) |
| **Hermes Desktop (`v1.4.0`)** | **Hermes Web Dashboard (`v1.4.0`)** |
| ![Hermes Desktop conversation in Portuguese](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-conversation.png) | ![Hermes Web Dashboard in English](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/dashboard-en.png) |
| **Atlas Desktop (`Hermes 1.0.0` nested frame)** | **Portal Atlas Web (`::atlas` dark theme)** |
| ![Atlas Desktop window with FinOps simulator](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/atlas-desktop-chat.png) | ![Atlas Web Portal framed canvas](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/chat-frame-dark.png) |

---

## Instalação e Atualização · Install & Update

```sh
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
# Atualizar instalações existentes / Update existing installs:
hermes plugins update atlas-intelligent-ui
hermes atlas doctor --live
```
