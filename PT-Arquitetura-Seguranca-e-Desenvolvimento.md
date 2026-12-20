> 🇧🇷 **Português** · 🇺🇸 **[Read this page in English](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki/EN-Architecture-Security-and-Development)**

# Arquitetura, Segurança, Migração e Desenvolvimento (`v2.0.0`)

---

## 1. Arquitetura do Pacote Unificado (`v2.0.0`)

Um único repositório entrega a metade Python do agente (`hermes_atlas/`), a skill (`skills/canvas/SKILL.md` + `references/shapes.md`) e quatro alvos compilados a partir de um único código TypeScript/React (`src/`):

```mermaid
flowchart LR
  subgraph Hermes["Processo do Hermes Agent v1.0"]
    H["Gancho pre_llm_call<br/>(intent.py + changes.py)"] --> M["Modelo LLM"]
    M --> T["Ferramentas atlas_*"]
    T -- "thumbnails.py (4 estágios WebP inline)" --> S[("atlas.db (SQLite WAL · 256/768 KB)")]
    H --> S
    RPC["Ponte RPC (loop persistente)<br/>plugin.atlas-intelligent-ui.http"] --> R
  end

  subgraph Hosts["4 Alvos React"]
    D["Hermes Desktop / Webapp<br/>desktop/plugin.js (478 KiB)"]
    B["Aba Dashboard Web<br/>dashboard/dist/index.js (403 KiB)"]
    A["App Independente<br/>hermes atlas serve (127.0.0.1:7331)"]
    V["Quadro / Exportação<br/>viewer.html (605 KiB)"]
  end

  R["FastAPI Router<br/>/api/plugins/atlas-intelligent-ui"] --> S
  D --> RPC
  B --> R
  A --> R
  T --> V
```

- **Inicialização em ~19 ms**: `register(ctx)` carrega apenas biblioteca padrão; Pydantic, FastAPI e httpx são importados sob demanda na primeira chamada.
- **Roteador Proativo Visual & Atualidade (`agent/intent.py`)**: stdlib pura; classifica pedidos de curadoria, comparação, planejamento, dashboard, simulador e consultas atuais (`2025`–`2029`) no `pre_llm_call`, mesmo antes de `atlas.db` existir.
- **Motor Universal de Pôsteres em 4 Estágios (`agent/thumbnails.py`)**: Wikimedia PT/EN (`pilicense=any`) → Apple iTunes Search (BR/US) → OpenLibrary Covers → ponte SearXNG local, com cura automática de URLs quebradas e conversão WebP/PNG `data:image/` (`<= 96 KB` por item, orçamento dedicado de `768 KB` no `Store` e `0` tokens base64 no contexto do LLM via `compact.py`).
- **Ponte RPC persistente (`agent/rpc.py`)**: thread daemon com event-loop `asyncio` permanente e `ASGITransport` em cache, permitindo que o Hermes Desktop/Webapp opere em qualquer perfil.

---

## 2. Protocolo do Quadro (`postMessage` v1)

Clientes de chat (Portal Atlas Web `16.2.0`, Atlas Desktop ou apps próprios) enquadram `viewer.html` num `<iframe loading="eager" sandbox="allow-scripts allow-downloads">` (sem `allow-same-origin`) trocando mensagens `{version: 1, source, type, ...}`:

| Direção | Tipo (`type`) | Payload e Comportamento |
| --- | --- | --- |
| `atlas-canvas` → `atlas-host` | `ready` | `{id, revision, title, atlas}` — quadro montado e escutando. |
| `atlas-canvas` → `atlas-host` | `height` | `{height}` — altura integral medida no cartão interno (cresce até `16.000 px` sem barra interna). |
| `atlas-canvas` → `atlas-host` | `state` | `{canvas, changes, changed}` — estado validado (até `1 MiB`), resumo em linguagem natural e indicador de edição. |
| `atlas-canvas` → `atlas-host` | `action` / `fullscreen` | `{text}` para inserir na caixa de mensagem (sem envio automático) ou pedido de tela cheia. |
| `atlas-host` → `atlas-canvas` | `hello` | `{theme?, locale?, state?, hideTitle?}` — oculta ações redundantes, suprime `<h1>` em molduras aninhadas (Atlas Desktop) e restaura o estado salvo. |
| `atlas-host` → `atlas-canvas` | `theme` / `export` / `reset` | Troca tema claro/escuro, dispara download (`png`, `pdf`, `csv`, `html`, `json`) ou restaura o original. |

---

## 3. Segurança e Privacidade

- **Zero código do modelo**: 80 schemas fechados (`extra="forbid"`), operações matemáticas enumeradas em `calculator` (sem `eval`) e rejeição de credenciais em URLs.
- **Validação binária de pôsteres**: `thumbnails.py` valida magic bytes reais (JPEG/PNG/WebP), rejeita SVG/HTML e redimensiona localmente para `data:image/`, eliminando bloqueios de CSP e *tracking* externo.
- **`SafeMarkdown`**: parser GFM próprio que descarta HTML bruto e preserva genéricos em spans de código (`` `Array<string>` ``).
- **CSP SHA-256 e token loopback**: `viewer.html` fixa o script por hash SHA-256 (`default-src 'none'`); `hermes atlas serve` gera um token aleatório de 256 bits a cada inicialização.
- **Proteção CSV**: prefixa células iniciadas por `=`, `+`, `-` ou `@`.
- **Relato privado de vulnerabilidades**: utilize [Security → Report a vulnerability](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/security/advisories/new).

---

## 4. Atualização Multi-Perfil e Migração

```sh
# Atualizar instalação atual (repita com -p <perfil> em cada perfil real do Hermes — nunca use symlinks em plugins/)
hermes plugins update atlas-intelligent-ui
hermes -p atlas-ai plugins update atlas-intelligent-ui
hermes atlas doctor --live

# Migrar da versão antiga 1.0 / 0.6 (hermes-atlas -> atlas-intelligent-ui)
hermes plugins remove hermes-atlas
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
hermes atlas migrate
```

---

## 5. Desenvolvimento e Testes

Requisitos para editar `src/` ou `hermes_atlas/`: **Python 3.11–3.14** e **Node.js 22+**.

```sh
npm ci
python -m pip install pydantic fastapi httpx uvicorn Pillow pytest PyYAML

npm run build             # tsc + catálogo + Vite + esbuild + check-bundles (478 KiB < 512 KiB no desktop/plugin.js)
npm test         # 306 testes Vitest (componentes, highlight/badge, i18n, protocolo, SDK)
python -m pytest -q       # 576 testes Pytest (contrato Hermes, 80 schemas, intent, thumbnails 4 estágios, SQLite, doctor)
```

Rode `npm run gallery` para criar `work/atlas-gallery.html`. Consulte a [matriz do Hermes](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/docs/COMPATIBILITY.md) e o [guia de testes](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/blob/main/docs/DEVELOPMENT.md).
