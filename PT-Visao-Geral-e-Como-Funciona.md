> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Overview-and-How-It-Works)**

# Visão Geral e Como Funciona

O **Atlas Intelligent UI** (`v1.2.1`) é uma camada de interface generativa declarativa para o **[Hermes Agent](https://github.com/NousResearch/hermes-agent)**, **Atlas Desktop** e **Portal Atlas Web**. Em vez de limitar o agente a texto corrido, ele permite que o modelo componha **canvases interativos vivos** a partir de **77 tipos de bloco** validados e receba de volta todas as modificações feitas pelo usuário.

---

## O Ciclo Completo de Ida e Volta

```mermaid
sequenceDiagram
  participant U as 👤 Usuário
  participant H as 🤖 Hermes Agent / Bot Atlas
  participant S as 💾 Store SQLite WAL (atlas.db)
  participant C as 📊 Canvas Vivo na Tela

  U->>H: "Monte o painel da migração M365 com ondas, custos e riscos"
  H->>S: atlas_render(canvas JSON validado)
  S-->>C: Entrega nativa (MEDIA: ou ::atlas{id rev})
  U->>C: Edita células, adiciona linha, ajusta Gantt, anota bloco
  C->>S: Salva rascunho ao vivo (live_state / localStorage)
  U->>H: "Recalcule o orçamento com a linha que adicionei"
  S->>H: Gancho pre_llm_call avisa mudanças + atlas_get lê estado
  H->>S: atlas_update(operations, expected_revision) — preserva rascunhos
  S-->>C: Atualiza revisão ao vivo na conversa
```

![Conversa real no Hermes Desktop com canvas interativo, mira em séries e envio de alterações ao chat](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-conversation.png)

---

## Os 5 Pilares do Sistema

1. **JSON Declarativo 100% Validado (Zero Código do Modelo)**  
   O LLM nunca gera HTML, CSS ou JavaScript. Ele preenche objetos JSON verificados em Pydantic v2 (`extra="forbid"`), com dicas automáticas de correção quando erra o nome de um campo.
2. **Estado Vivo Bidirecional (`live_state`)**  
   As **21 famílias de blocos interativos** (tabelas, formulários, checklists, Gantt, matrizes, Kanban, simulador de orçamento, calculadora, documento editável, enquetes, quizzes e controles) gravam suas alterações em tempo real. Na `1.2.1`, `atlas_update` e `atlas_export` mesclam automaticamente rascunhos abertos sem sobrescrever o que você fez.
3. **Nativo em Todas as Superfícies**  
   Funciona dentro da resposta no **Hermes Desktop e Webapp**, como quadro isolado `::atlas{…}` no **Portal Atlas Web e Atlas Desktop** (inclusive para bots especialistas via API), na aba **Atlas** do Dashboard Web, como app local (`hermes atlas serve`) e como resumo ou anexo HTML em mensageiros (Telegram, WhatsApp, Discord).
4. **Exportação Offline em 6 Formatos**  
   Baixe a qualquer momento em **PNG**, **PDF A4** (com paginação inteligente em faixas limpas), **CSV** (BOM UTF-8 + proteção contra fórmulas), **HTML interativo autossuficiente** (`~570 KB`), **Markdown** ou **JSON**.
5. **Zero Dependências e ~19 ms na Inicialização**  
   Nenhuma dependência Node ou Python extra para instalar; todos os bundles vêm compilados e verificados no repositório.

![Catálogo interativo dos 77 blocos aberto ao lado de um simulador FinOps](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-catalog.png)

---

## O que mudou na Versão `1.2.1`

- **Integração total com Hermes `v0.23.6`, Atlas Desktop e Portal Atlas**: entrega automática de `::atlas{…}` em sessões interativas pela API, detecção de superfície via `session_viewers()` e supressão de título duplicado na moldura dupla do Atlas Desktop.
- **Sobrevivência à compressão de sessão**: vínculos `canvas_link` gravam `session_key` estável para que `pre_llm_call` continue avisando o modelo mesmo após rotação de `session_id`.
- **Blocos ainda mais inteligentes**: mira vertical e barra de leitura ao vivo em `series`, datas cronológicas sem soma falsa em `table`, clique no nome ou na barra da tarefa em `gantt`, menus elevados opacos (`--atlas-menu-bg`) sem corte em cartões curtos e botão **Enviar alterações ao chat** unificado nas 4 superfícies.
