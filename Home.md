![Atlas Intelligent UI](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/hermes-atlas-cover.jpg)

# Wiki do Atlas Intelligent UI

Bem-vindo à documentação oficial do **Atlas Intelligent UI** (`v1.2.1`) — o sistema de **canvases interativos, declarativos e bidirecionais** para o [Hermes Agent](https://github.com/NousResearch/hermes-agent), **Atlas Desktop** e **Portal Atlas Web**.

> Looking for English documentation? Read the **[English Guide](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/English-Guide)** or [`README.en.md`](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/README.en.md).

---

## O que é o Atlas Intelligent UI?

Em vez de responder apenas com blocos longos de texto estático, o agente monta **painéis vivos** compostos por **77 tipos de bloco** em **9 categorias**: tabelas editáveis com totais automáticos, gráficos de séries com mira interativa, cronogramas Gantt com controle de progresso, matrizes 2×2 arrastáveis, quadros Kanban, planejadores de orçamento, formulários, checklists, mapas, calendários, calculadoras, flashcards e quizzes.

Tudo o que você faz no canvas — marcar tarefas, editar células, adicionar linhas, ajustar progresso, anexar notas pessoais, reorganizar blocos ou mudar larguras — **volta estruturado para o agente** na mensagem seguinte, sem que o modelo escreva uma única linha de HTML ou JavaScript.

![Painel interativo na conversa do Hermes Desktop](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-conversation.png)

---

## Início Rápido em 60 Segundos

```sh
# 1. Instale e ative o plugin no Hermes Agent (>= 0.21.0; recomendado 0.23.6+)
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable

# 2. Confira todas as 13 verificações (incluindo o servidor de API ao vivo)
hermes atlas doctor --live
```

- **No Hermes Desktop / Webapp**: abra **Capacidades → Plugins** e ative as duas chaves da linha **Atlas Intelligent UI** (**Agente** + **Desktop**).
- **No Portal Atlas Web e Atlas Desktop**: basta o plugin estar ativo no perfil do bot (`default`, `atlas-ai`, `atlas-code`, etc.) — a linha `::atlas{…}` abre o quadro interativo automaticamente na conversa.
- **No Dashboard Web do Hermes**: recarregue a página para ver a aba **Atlas**.

---

## Destaques da Versão `1.2.1`

- **Compatibilidade integral com Hermes `v0.23.6`, Atlas Desktop e Portal Atlas**: entrega automática da diretiva `::atlas{…}` em sessões interativas pela API (`atlas-desktop-…`, `atlas:personal:…`, `atlas:bot:…`) e detecção de superfície em segundo plano via `ctx.session_viewers()`.
- **Preservação ao vivo de rascunhos (`live_state`)**: `atlas_update` e `atlas_export` aplicam alterações sobre o rascunho não salvo do usuário e sincronizam o painel aberto sem sobrescrever notas, marcações ou células editadas.
- **Sobrevivência à compressão de sessão**: vínculos `canvas_link` gravam `session_key` estável para que o gancho `pre_llm_call` continue avisando o modelo mesmo após rotação de `session_id`.
- **Gráficos, tabelas e blocos mais inteligentes**: mira vertical e barra de leitura ao vivo em `series`, ordenação cronológica real de datas (`ISO` e `DD/MM/AAAA`) sem confundir datas/telefones com números, navegação `Tab` + `ArrowUp`/`ArrowDown` em tabelas, detecção de ciclos em `gantt`, resumos em linguagem natural para todos os **21 blocos interativos** e botão **Enviar alterações ao chat** direto no canvas embutido.
- **Performance e bundles enxutos**: busca SQLite sem acentos (`atlas_casefold`), cache em memória de `viewer.html` (~20× mais rápido), ponte RPC com loop de eventos persistente e `desktop/plugin.js` em **~466 KB** (abaixo do limite de 512 KB de shells legados).

---

## Mapa da Wiki

| Seção | O que você encontra |
| --- | --- |
| **[Instalação e Primeiros Passos](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Instalacao-e-Primeiros-Passos)** | Instalação por perfil, chaves Agente/Desktop, `platform_toolsets`, primeiros pedidos e verificação pós-instalação. |
| **[Superfícies: Hermes e Atlas UI](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Superficies-Hermes-e-Atlas-UI)** | Como o canvas aparece no Hermes Desktop, Webapp, Portal Atlas, Atlas Desktop, bots via API, Dashboard, CLI e apps de mensagem. |
| **[Interatividade, Ida e Volta e Exportação](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Interatividade-Ida-e-Volta-e-Exportacao)** | Notas por bloco, edição de tabelas, Gantt, matrizes, atalhos de teclado, sincronização com o agente e exportações PNG/PDF/CSV/HTML/MD/JSON. |
| **[Catálogo dos 77 Blocos](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Catalogo-dos-77-Blocos)** | Referência completa das 9 categorias e de todos os 77 blocos com campos JSON, interatividade e exemplos prontos. |
| **[Ferramentas, Comandos e Skill](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Ferramentas-Comandos-e-Skill)** | As 7 ferramentas `atlas_*`, operações de `atlas_update`, comando `/atlas`, CLI `hermes atlas` e a skill `atlas-intelligent-ui:canvas`. |
| **[Configuração, Perfis e Diagnóstico](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Configuracao-Perfis-e-Diagnostico)** | Opções de `hermes plugins config`, variáveis de ambiente, biblioteca SQLite multi-perfil, backup e guia das 13 checagens do `doctor`. |
| **[Arquitetura e Protocolo do Quadro](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Arquitetura-e-Protocolo-do-Quadro)** | Pacote unificado, custo de 19 ms no boot, ponte RPC, Runs API SSE e especificação completa do protocolo `postMessage` (`v1`). |
| **[Segurança e Privacidade](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Seguranca-e-Privacidade)** | Garantias declarativas, `SafeMarkdown`, CSP SHA-256, `iframe sandbox`, proteção CSV e armazenamento local. |
| **[Migração e Atualização](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Migracao-e-Atualizacao)** | Como atualizar na série `1.2.x`, sincronizar múltiplos perfis em servidores/VPS e migrar da `1.0` (`hermes-atlas`) ou `0.6`. |
| **[Desenvolvimento, Testes e Contribuição](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/Desenvolvimento-Testes-e-Contribuicao)** | Compilação dos 4 alvos React, limites de bundle, harnesses de navegador, serviço `systemd`, testes Vitest/Pytest e release. |
| **[English Guide](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/English-Guide)** | Complete English reference covering installation, surfaces, all 77 blocks, tools, frame protocol and troubleshooting. |
