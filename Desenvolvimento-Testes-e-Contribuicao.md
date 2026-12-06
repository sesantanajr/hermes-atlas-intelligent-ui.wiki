# Desenvolvimento, Testes e Contribuição

Este guia explica como compilar os quatro bundles do **Atlas Intelligent UI**, rodar as suítes completas de testes (Python + TypeScript), inspecionar cada superfície nos harnesses de navegador e operar o aplicativo independente via `systemd`.

---

## 1. Ambiente de Desenvolvimento

- **Python**: `3.11+` (o CI valida `3.11` e `3.14`, versão usada nas instalações atuais do Hermes Agent).
- **Node.js**: `22+`.
- **Hermes Agent**: opcional para desenvolver e testar localmente — a suíte traz duplos fiéis do host Python (`tests/hermes_host.py`) e do SDK do Desktop (`src/host/testing/plugin-sdk.ts`).

```sh
git clone https://github.com/sesantanajr/hermes-atlas-intelligent-ui.git
cd hermes-atlas-intelligent-ui
npm ci
python -m pip install pydantic fastapi httpx uvicorn pytest
```

---

## 2. Pipeline de Compilação (`npm run build`)

```sh
npm run build
```

Executa em sequência:
1. **`tsc`**: checagem estrita de tipos em todo `src/` e `harness/`.
2. **Geração do catálogo**: exporta `hermes_atlas/catalog.json` a partir de `src/blocks/catalogData.ts`.
3. **App independente (Vite)**: gera `hermes_atlas/static/`.
4. **Bundles Hermes (`scripts/build.mjs`)**: compila `dashboard/dist/index.js` (`~353 KB`) + `index.css` (`~87 KB`), `desktop/plugin.js` (`~466 KB`) e `hermes_atlas/assets/viewer.html` (`~569 KB`) com `charset: "utf8"`.
5. **Auditoria automática (`scripts/check-bundles.mjs`)**: valida limites de tamanho (`< 1 MiB` geral e **`< 512 KiB`** estrito para `desktop/plugin.js`), ausência de React duplicado nos bundles de plugin, imports permitidos no SDK, proibição de `eval`/`import()`/acesso indevido ao DOM e sincronia de versão nos 5 manifestos.

> **Importante:** os bundles compilados são versionados no Git para que `hermes plugins install` funcione instantaneamente sem exigir Node na máquina do usuário. Sempre rode `npm run build` antes de commitar alterações em `src/`.

---

## 3. Executando os Testes

```sh
# 35 suítes Python (contrato do plugin, schemas dos 77 blocos, SQLite, RPC, SSE, Markdown, i18n, evolução 1.2.1)
python -m pytest -q

# 29 suítes Vitest / 284 testes (componentes, tabelas, séries, protocolo postMessage, Desktop SDK, cobertura i18n)
npm test -- --run
```

Testes adicionais de empacotamento e conformidade com o Hermes instalado:

```sh
python scripts/build_wheel.py
python scripts/verify-wheel.py work/wheels
hermes plugins validate .
hermes plugins doctor . --ci
```

---

## 4. Harnesses Visuais no Navegador

Para desenvolver e inspecionar visualmente todas as superfícies sem mexer no seu `~/.hermes` real:

```sh
ATLAS_DATA_DIR=/tmp/atlas-dev python -m hermes_atlas serve   # Backend em 127.0.0.1:7331
npm run dev                                                  # Vite em 127.0.0.1:5173
```

Abra no navegador:
- `http://127.0.0.1:5173/` — Aplicativo independente a partir do código-fonte.
- `http://127.0.0.1:5173/harness/desktop.html` — Simulador completo do Hermes Desktop carregando `desktop/plugin.js` real (suporta `?theme=dark|light&lang=pt-BR|en&route=/atlas`).
- `http://127.0.0.1:5173/harness/dashboard.html` — Simulador da aba **Atlas** do Dashboard Web com variáveis de tema do Hermes.

---

## 5. Aplicativo Independente como Serviço `systemd`

Para rodar `hermes atlas serve` permanentemente em loopback (por exemplo para acesso via túnel SSH):

```ini
[Unit]
Description=Atlas Intelligent UI (Standalone Loopback App)
After=network.target

[Service]
Type=simple
UMask=0077
WorkingDirectory=/root/.hermes/plugins/atlas-intelligent-ui
Environment=HERMES_HOME=/root/.hermes
ExecStart=/usr/local/lib/hermes-agent/venv/bin/python -m hermes_atlas serve --port 7332
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

---

## 6. Checklist para Publicar uma Nova Versão

1. Atualize a versão nos cinco locais sincronizados: `hermes_atlas/__init__.py`, `plugin.yaml`, `package.json`, `dashboard/manifest.json` e `skills/canvas/SKILL.md`.
2. Documente as mudanças em `CHANGELOG.md`.
3. Rode `npm run build`, `npm test -- --run`, `python -m pytest` e `python scripts/verify-wheel.py`.
4. Faça commit na `main`, crie a tag anotada `vX.Y.Z` e publique a GitHub Release.
