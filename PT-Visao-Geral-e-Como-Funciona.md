> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Overview-and-How-It-Works)**

# Visão Geral e Como Funciona (`v1.4.0`)

O **Atlas Intelligent UI** (`v1.4.0`) é a camada de interface generativa proativa, declarativa e bidirecional para o **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** (`v0.21+` até **`v1.0.0`**), **Atlas Desktop** e **Portal Atlas Web**. Em vez de limitar o agente a texto corrido, links de imagem quebrados ou tabelas cortadas, ele compõe **canvases interativos integrais** a partir de **77 tipos de bloco** validados — com **100% dos recursos ativados por padrão** — e recebe de volta todas as modificações feitas pelo usuário.

---

## Vitrine `v1.4.0`: Curadorias Editoriais Nível ChatGPT & Busca ao Vivo

![Curadoria de filmes de 2026 com pôsteres 2:3 resolvidos em 4 estágios, selos de streaming, destaques, pílula bfi.org.uk +3 e ranking completo de 15 filmes sem cortes](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/curation-2026-showcase.png)

---

## O Ciclo Completo de Ida e Volta

```mermaid
sequenceDiagram
  participant U as 👤 Usuário
  participant I as ⚡ Gancho pre_llm_call (intent.py + changes.py)
  participant H as 🤖 Hermes Agent v1.0 / Bot Atlas
  participant S as 💾 Store SQLite WAL + thumbnails.py (4 estágios)
  participant C as 📊 Canvas Integral na Tela

  U->>I: "Melhores filmes já lançados em 2026" ou "Monte o painel M365 Q4"
  I->>H: Orientação proativa (< 0,15 ms): pesquisar ao vivo + compor múltiplos blocos inteiros
  H->>S: atlas_render(canvas JSON validado)
  S->>S: Resolve pôsteres 2:3 em 4 estágios e embute WebP inline (0 tokens no LLM)
  S-->>C: Entrega nativa sem cortes (MEDIA: ou ::atlas{id rev})
  U->>C: Edita células, adiciona linha, ajusta Gantt, anota bloco
  C->>S: Salva rascunho ao vivo (live_state / localStorage)
  U->>I: "Recalcule o orçamento com a linha que adicionei"
  I->>H: Entrega diff compacto das edições + atlas_get lê apenas o necessário
  H->>S: atlas_update(patch_block / operations, expected_revision) — preserva rascunhos
  S-->>C: Atualiza revisão ao vivo na conversa
```

![Conversa real no Hermes Desktop com canvas interativo, mira em séries e envio de alterações ao chat](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/desktop-conversation.png)

---

## Os 6 Pilares da Versão `1.4.0`

1. **100% dos Recursos Ligados por Padrão + Roteador Proativo (`intent.py`)**  
   Em `< 0,15 ms` (stdlib pura), o `pre_llm_call` detecta curadorias, rankings, comparações, roteiros, dashboards, simuladores e perguntas de atualidade (`2025`–`2029`, *"já lançados"*), instruindo o modelo a pesquisar na web ao vivo antes de montar o canvas — inclusive no primeiro turno de um perfil recém-criado.
2. **Motor Universal de Pôsteres e Capas em 4 Estágios (`thumbnails.py`)**  
   Resolve capas reais e cura URLs mortas via Wikimedia PT/EN (`pilicense=any`), Apple iTunes Search (BR/US), OpenLibrary Covers e SearXNG local, convertendo imagens verificadas em WebP/PNG `data:image/` (`<= 96 KB` por item, teto dedicado de `768 KB` no `Store` e `0` tokens base64 no contexto do LLM).
3. **77 Blocos Integrais Sem Cortes em Todas as Superfícies**  
   Tabelas exibem até **30 linhas inteiras** sem barra de rolagem interna; cartões `collection` trazem `highlight` (*Destaque: …*), `badge` (*Prime Video*, *Cinemas · IMAX*), ênfase `*itálico*`/`**negrito**` e remoção de numeração duplicada; fontes aparecem na pílula compacta `bfi.org.uk +3`; quadros no Portal Atlas crescem até `16.000 px` (`2 MiB`).
4. **JSON Declarativo 100% Validado e Zero Retries**  
   O LLM nunca escreve HTML, CSS ou JS. O normalizador tolerante corrige aliases comuns antes da validação Pydantic v2 (`extra="forbid"`).
5. **Estado Vivo Bidirecional (`live_state`) nos 21 Blocos Interativos**  
   `atlas_update` (com `patch_block`) e `atlas_export` preservam automaticamente rascunhos abertos do usuário, e vínculos `session_key` sobrevivem à compressão de sessão.
6. **Exportação Offline em 6 Formatos e ~19 ms na Inicialização**  
   Baixe em **PNG**, **PDF A4**, **CSV (Excel)**, **HTML interativo único (`593 KB`)**, **Markdown** ou **JSON**, sem instalar nenhuma dependência Node ou Python extra.

![Catálogo interativo dos 77 blocos aberto ao lado de um simulador FinOps](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-catalog.png)
