> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Overview-and-How-It-Works)**

# Visão Geral e Como Funciona (`v2.0.0`)

O **Atlas Intelligent UI 2.0.0** permite criar e editar canvases com 80 tipos de bloco no Hermes Agent e nas interfaces Atlas. O agente pode consultar o estado do canvas e as alterações do usuário. [Consulte os testes de integração com o Hermes 1.0.0 a 1.0.8](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/docs/COMPATIBILITY.md).

---

## Como usar o estúdio

Abra **Atlas → Descobrir → Abrir modelo** e compare oito semanas de entregas com a meta. Em **Combinar blocos**, a seleção mantém a ordem mesmo quando você troca a busca. Cada canvas admite até 32 blocos.

- Use o menu de um bloco para editar dados, duplicar ou excluir. A aba JSON confere a estrutura antes de aplicar as mudanças.
- Em **Apresentar**, use as setas para navegar entre blocos. Os controles do gráfico continuam disponíveis.
- Se outra janela tiver alterado o rascunho, o Atlas avisa antes de sobrescrever a edição. Exporte a sua cópia em JSON antes de reabrir a versão mais recente.

[Baixe a galeria dos 80 blocos](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/releases/download/v2.0.0/Atlas-2.0.0-Galeria.html) e abra o HTML no navegador. O modelo e as nove categorias exportam JSON importável pela biblioteca. A galeria conserva as alterações enquanto a página estiver aberta.

![Estúdio do Atlas e modelo interativo](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/studio-2.png)

## Curadorias editoriais e pesquisa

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
  I->>H: Orientação proativa: pesquisar ao vivo + compor múltiplos blocos inteiros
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

## O que o agente recebe

O gancho `pre_llm_call` pode sugerir um gráfico ou outra visualização e indicar quando o pedido exige dados recentes. A execução depende do modelo, das ferramentas disponíveis e do perfil ativo.

O conteúdo é validado antes da gravação. O agente pode usar `atlas_get` com `view="changes"` para ler as alterações do rascunho. Para compartilhar um canvas interativo sem exigir o Hermes, exporte em HTML.


![Catálogo interativo dos 77 blocos aberto ao lado de um simulador FinOps](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-intelligent-ui/main/docs/screenshots/canvas-catalog.png)
