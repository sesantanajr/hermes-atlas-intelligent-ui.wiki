# Migração e Atualização

Esta página cobre tanto a **atualização rotineira** dentro da série `1.1+` / `1.2.x` quanto a **migração única** para quem vinha das versões antigas `1.0` ou `0.6` (quando o plugin se chamava `hermes-atlas`).

---

## 1. Atualizando para a `1.2.1` (quem já usa `atlas-intelligent-ui`)

Em instalações feitas via Git (`1.1.0` ou superior):

```sh
hermes plugins update atlas-intelligent-ui
hermes atlas doctor --live
```

### Se você usa múltiplos perfis no Hermes (`-p <perfil>`)
Atualize cada perfil onde o plugin está instalado:

```sh
for p in atlas-ai atlas-code atlas-docs atlas-personal; do
  hermes -p "$p" plugins update atlas-intelligent-ui
done
```

### Pós-atualização nas interfaces
- **Hermes Desktop / Webapp**: clique em **Capacidades → Plugins → Reescanear** (ou reinicie o aplicativo) para reconciliar `~/.hermes/desktop-plugins/atlas-intelligent-ui/plugin.js`. O comando `hermes atlas doctor` confirma essa reconciliação por hash SHA-256 na linha `desktop extension`.
- **Serviços contínuos (`systemd`)**: se você mantém `hermes-dashboard.service` ou `hermes-gateway.service` sempre abertos em segundo plano numa VPS, reinicie-os para carregar o código Python novo em memória:
  ```sh
  systemctl restart hermes-dashboard.service
  systemctl --user restart hermes-gateway.service
  ```

---

## 2. Migrando da `1.0` ou `0.6` (`hermes-atlas` → `atlas-intelligent-ui`)

**Nenhum canvas é perdido.** O formato dos canvases (`schema_version: "1.0"`) é 100% compatível desde a `0.6`.

A partir da `1.1`, o identificador oficial do plugin passou de `hermes-atlas` para **`atlas-intelligent-ui`**. Por segurança, o Hermes recusa `hermes plugins update` quando o `name` do `plugin.yaml` muda, exigindo reinstalar uma única vez.

### Opção A — Caminho rápido (configurações padrão)

```sh
hermes plugins remove hermes-atlas
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui --enable
hermes atlas migrate
hermes atlas doctor --live
```

- `hermes plugins remove hermes-atlas` **não apaga** `plugin-data/hermes-atlas/atlas.db`.
- `hermes atlas migrate` faz backup/cópia transacional nativa do SQLite (atualizando bancos `0.6` no caminho, se necessário) para `plugin-data/atlas-intelligent-ui/atlas.db`, sem remover o arquivo antigo.

### Opção B — Preservando opções personalizadas do `config.yaml`

Se você havia customizado opções em `plugins.entries.hermes-atlas.settings`, instale o novo antes de remover o antigo para que `migrate` copie também as opções:

```sh
hermes plugins install sesantanajr/hermes-atlas-intelligent-ui
hermes plugins disable hermes-atlas
hermes plugins enable atlas-intelligent-ui
hermes atlas migrate
hermes plugins remove hermes-atlas
hermes atlas doctor --live
```

> **Importante:** nunca deixe `hermes-atlas` e `atlas-intelligent-ui` habilitados simultaneamente no mesmo perfil, pois ambos registram as ferramentas `atlas_*`. Caso seu `config.yaml` use listas explícitas em `platform_toolsets`, confirme ao final com `hermes atlas doctor` que `toolset` aparece `[ok]`.

---

## 3. Tabela de Equivalência para Automações e Scripts

| Até a `1.0` (`hermes-atlas`) | Na `1.1+` / `1.2.1` (`atlas-intelligent-ui`) |
| --- | --- |
| `hermes plugins … hermes-atlas` | `hermes plugins … atlas-intelligent-ui` |
| `plugins.entries.hermes-atlas.settings` | `plugins.entries.atlas-intelligent-ui.settings` |
| `plugin-data/hermes-atlas/atlas.db` | `plugin-data/atlas-intelligent-ui/atlas.db` |
| `/api/plugins/hermes-atlas/…` | `/api/plugins/atlas-intelligent-ui/…` |
| Eventos `plugin.hermes-atlas.*` | `plugin.atlas-intelligent-ui.*` |
| Skill `hermes-atlas:canvas` | `atlas-intelligent-ui:canvas` |
| Ferramentas `atlas_*`, `/atlas`, `::atlas{…}` | **Inalterados** |
