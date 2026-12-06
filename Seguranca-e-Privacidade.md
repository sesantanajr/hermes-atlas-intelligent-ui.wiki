# Segurança e Privacidade

O **Atlas Intelligent UI** foi desenhado sob o princípio de **superfície mínima de confiança**: nem a saída do modelo LLM nem o quadro enquadrado têm permissão para executar código arbitrário, disparar ações silenciosas ou exfiltrar dados.

---

## 1. Relato Privado de Vulnerabilidades

Encontrou uma falha de segurança? **Não abra uma issue pública.** Utilize o canal confidencial do GitHub:
- **[Security → Report a vulnerability](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/security/advisories/new)**

---

## 2. Defesa em Profundidade

### Zero código gerado pelo modelo
- Um canvas é **100% JSON declarativo**, validado contra 77 modelos fechados em Pydantic (`extra="forbid"`): campos desconhecidos, eventos inline (`onclick`, `onerror`) ou tags `<script>` são rejeitados na origem.
- Fórmulas do bloco `calculator` usam apenas operações matemáticas enumeradas (`sum`, `product`, `split`, `compound_interest`), jamais `eval` ou `new Function`.
- URLs em `sources` e blocos de mídia exigem esquema seguro (`https://`) e, desde a `1.2.1`, **rejeitam credenciais embutidas** (`https://user:pass@…`).

### Renderizador Markdown próprio (`SafeMarkdown`)
- Todo texto rico em blocos e no chat passa por `src/blocks/SafeMarkdown.tsx`, um parser GFM escrito especificamente para o Atlas sem dependências externas.
- HTML bruto é descartado; links `javascript:`/`data:` são neutralizados; spans de código inline preservam tipos genéricos (`Array<string>`) como texto literal seguro; imagens externas em Markdown viram rótulos textuais inertes para evitar *tracking pixels* invisíveis.

### Revisão humana obrigatória em ações
- Botões de `cards`, formulários (`form`) e **Enviar alterações ao chat** apenas preenchem a caixa de mensagem do usuário (`composer.insertText` ou evento `action`). **Nenhuma mensagem ou ferramenta é disparada automaticamente.**

### Content-Security-Policy (CSP) e `iframe sandbox`
- A página `viewer.html` gerada por `atlas_export` fixa o script embutido por hash criptográfico (`script-src 'sha256-…'`), bloqueia conexões de rede (`default-src 'none'`), proíbe `<base>` e submissão de formulários, e escapa sequências `</` no JSON serializado.
- Quando enquadrada em apps de chat (`sandbox="allow-scripts allow-downloads"` sem `allow-same-origin`), a página roda em origem opaca nula, sem acesso a cookies, tokens ou DOM do aplicativo pai.

### Proteção contra Injeção em Planilhas (CSV)
- Ao exportar tabelas e blocos para CSV, células iniciadas por `=`, `+`, `-` ou `@` recebem prefixo seguro para impedir execução acidental de fórmulas ao abrir no Excel ou LibreOffice Calc.

### Proteção do Servidor Independente e da Ponte RPC
- `hermes atlas serve` escuta exclusivamente em `127.0.0.1`, envolve toda a pilha ASGI com `TrustedHostMiddleware` na camada mais externa (`1.2.1`), exige `Content-Type: application/json` em mutações e valida `Origin`.
- A ponte RPC (`plugin.atlas-intelligent-ui.http`) aceita apenas a lista fechada de rotas internas do Atlas e herda a autorização de sessão (`session:control`) do gateway do Hermes.

### Conformidade com o Scanner Oficial do Hermes
- Cada build executa `scripts/check-bundles.mjs` e passa por `hermes plugins validate` e `scan_plugin` (`verdict: safe`): zero arquivos binários (o alerta sonoro do `timer` é sintetizado em PCM WAV em memória na `1.2.1`), todos os arquivos abaixo de `1 MiB` e `desktop/plugin.js` sem `eval`, `import()` dinâmico ou manipulação externa do `document.body`.

---

## 3. Privacidade dos Dados

- **100% local ao seu Hermes**: todos os canvases, revisões, rascunhos e conversas ficam em `<HERMES_HOME>/plugin-data/atlas-intelligent-ui/atlas.db` com permissões restritas ao usuário do sistema operacional (`0700`/`0600`).
- **Zero telemetria**: o Atlas Intelligent UI não realiza chamadas a servidores externos nem coleta métricas de uso.
