# Atlas Intelligent UI 2.0.0

**[Baixar a galeria offline · Download offline gallery](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/releases/download/v2.0.0/Atlas-2.0.0-Galeria.html)** · [Release 2.0.0](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/releases/tag/v2.0.0) · [Hermes Agent 1.0.0–1.0.8](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/docs/COMPATIBILITY.md)

Crie um canvas com até 32 blocos, edite os dados e apresente os resultados. Os 80 tipos já vêm habilitados no plugin. O Hermes controla o acesso por perfil e a extensão do Desktop.

Build a canvas with up to 32 blocks, edit the data and present your findings. Atlas enables all 80 types by default. Hermes controls profile access and the Desktop extension.

![Atlas Studio](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/studio-2.png)

## Escolha seu idioma · Choose your language

| 🇧🇷 Documentação em Português | 🇺🇸 Documentation in English |
| --- | --- |
| **[1. Visão Geral e Como Funciona](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Visao-Geral-e-Como-Funciona)**<br/>Modelo interativo, composição, edição e apresentação. | **[1. Overview & How It Works](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Overview-and-How-It-Works)**<br/>Interactive template, composition, editing and presentation. |
| **[2. Instalação e Início Rápido](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Instalacao-e-Inicio-Rapido)**<br/>Instalação em 1 comando, atualização em múltiplos perfis (`-p`), regras anti-symlink e ativação. | **[2. Installation & Quick Start](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Installation-and-Quick-Start)**<br/>1-command install, multi-profile (`-p`) updates, anti-symlink guidance, and UI switches. |
| **[3. Superfícies: Hermes e Atlas](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Superficies-Hermes-e-Atlas)**<br/>Hermes Desktop, Webapp, Portal Atlas (`16.000 px` sem cortes), Atlas Desktop, Dashboard e CLI. | **[3. Surfaces: Hermes & Atlas](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Surfaces-Hermes-and-Atlas)**<br/>Hermes Desktop, Webapp, Atlas Portal (`16,000 px` unclipped), Atlas Desktop, Dashboard, and CLI. |
| **[4. Interatividade e Exportação](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Interatividade-e-Exportacao)**<br/>Estados interativos, tabelas de 30 linhas inteiras, `highlight`/`badge` e 6 exportações offline. | **[4. Interactivity & Exports](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Interactivity-and-Exports)**<br/>Interaction state, unclipped 30-row tables, `highlight`/`badge`, and 6 offline exports. |
| **[5. Catálogo dos 80 Blocos](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Catalogo-dos-80-Blocos)**<br/>Referência completa das 9 categorias, campos JSON (`highlight`, `badge`, `image_url`) e exemplos. | **[5. Complete 80-Block Catalogue](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-80-Block-Catalogue)**<br/>Full reference of all 9 categories, JSON fields (`highlight`, `badge`, `image_url`), and examples. |
| **[6. Ferramentas, Comandos e Config](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Ferramentas-Comandos-e-Configuracao)**<br/>As 7 ferramentas `atlas_*` (`patch_block`), as 7 configurações padrão e as 14 checagens do `doctor`. | **[6. Tools, Commands & Config](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Tools-Commands-and-Configuration)**<br/>All 7 `atlas_*` tools (`patch_block`), all 7 default-on settings, and all 14 `doctor` checks. |
| **[7. Arquitetura, Segurança e Dev](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/PT-Arquitetura-Seguranca-e-Desenvolvimento)**<br/>`intent.py`, motor de pôsteres em 4 estágios (`768 KB`), RPC, protocolo `postMessage` v1 e CSP/sandbox. | **[7. Architecture, Security & Dev](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Architecture-Security-and-Development)**<br/>`intent.py`, 4-stage poster engine (`768 KB`), RPC, `postMessage` v1 protocol, and CSP/sandbox. |

---

## Instalação · Installation

```sh
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
hermes plugins doctor atlas-intelligent-ui --ci
hermes atlas doctor
```

Para atualizar uma instalação do GitHub, use `hermes plugins update atlas-intelligent-ui`. Abra **Atlas → Descobrir → Abrir modelo**.

To update an installation from GitHub, run `hermes plugins update atlas-intelligent-ui`. Open **Atlas → Discover → Open template**.
