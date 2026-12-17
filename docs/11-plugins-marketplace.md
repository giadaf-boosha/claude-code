# 11 — Plugins & Marketplace

> 📍 [README](../README.md) → [Estensibilita'](../README.md#estensibilita) → **11 Plugins & Marketplace**
> 🔧 Operational · 🟡 Intermediate

I plugin sono pacchetti che bundlano Skills, Subagents, Hooks, MCP server, LSP server, monitor di background e setting. Installabili da marketplace ufficiali, community o custom.

## Cosa e' concettualmente

> Un plugin e' un **bundle di harness components**: skill + agent + hook + MCP server + LSP + monitor + settings, distribuito come unita'. E' il packaging format dell'ecosistema. Quando installi un plugin, stai abilitando un set coordinato di capabilities (tool + memoria + guardrail) tutti insieme.

**Modello mentale**: come un'app del marketplace iOS — bundla codice, asset, permessi, integrazioni in un'unita' installabile.

**Componente harness IMPACT**: trasversale (un plugin puo' toccare tutti i pilastri).

**Per il deep-dive**: [09 — Skills](./09-skills.md), [10 — MCP](./10-mcp.md), [07 — Hooks](./07-hooks.md) per i singoli component types.

> Fonti: [`/en/plugins`](https://code.claude.com/docs/en/plugins), [`/en/discover-plugins`](https://code.claude.com/docs/en/discover-plugins), [`/en/plugin-marketplaces`](https://code.claude.com/docs/en/plugin-marketplaces).

---

## 11.1 Struttura di un plugin

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json     # manifest (name, description, version, author)
├── skills/<name>/SKILL.md
├── commands/*.md       # legacy, ora skills/
├── agents/<name>.md
├── hooks/hooks.json
├── .mcp.json           # MCP servers
├── .lsp.json           # LSP servers (code intelligence)
├── monitors/monitors.json   # background monitors (da v2.1.106)
├── bin/                # executable aggiunti a $PATH (da v2.1.94)
└── settings.json       # default settings (agent, subagentStatusLine)
```

### Manifest

```json
{
  "name": "my-plugin",
  "description": "Short description",
  "version": "1.0.0",
  "author": { "name": "Your name" },
  "homepage": "https://...",
  "repository": "https://github.com/...",
  "license": "MIT"
}
```

Se `version` e' omesso, viene usato il commit SHA (ogni commit = nuova versione). Specifica `version` per controllo update.

---

## 11.1b Claude Mods: plugin con hook a funzione (da v2.1.287)

Da v2.1.287 (1 ott 2026) un plugin puo' includere un **hooks module**: un file JS/TypeScript il cui `register(on)` aggancia funzioni (hook) a eventi del harness (`session.start`, `tool.call`, `command.run`, `ui.render`, ...), con accesso a un'API dei mod (convenzionalmente `$`) per disegnare pannelli/comandi in UI, chiamare un modello o mantenere stato tra eventi. Un plugin con un hooks module si chiama **mod**: puo' riscrivere un prompt, aggiungere un comando o sostituire un comportamento built-in — un layer programmabile che va oltre gli [hook JSON](./07-hooks.md) classici, limitati ad allow/deny/block senza stato ne' disegno di interfaccia.

Struttura minima di un mod:
```
my-mod/
├── .claude-plugin/plugin.json   # manifest, nessun campo speciale richiesto dai mod
└── hooks/
    ├── hooks.json               # { "modules": ["./register.js"] }
    └── register.js              # export function register(on) { ... }
```

```javascript
// register.js — conta le tool call e le mostra accanto allo spinner
let calls = 0
export function register(on) {
  on('tool.call', async ($, e, next) => {
    calls += 1
    $.ui.invalidate('ui.render')
    return next(e)
  })
  on('ui.render', { component: 'Spinner' }, async ($, e, next) =>
    next({ ...e, props: { ...e.props, suffix: ` · tool calls: ${calls}` } }))
}
```

Workflow tipico:
- **Sviluppo**: `claude --plugin-dir ./my-mod` carica il mod per la sessione corrente con hot-reload a ogni salvataggio; `claude plugin validate ./my-mod` controlla staticamente hook e chiamate API senza avviare una sessione; `claude plugin test` esegue i test automatici del mod.
- **Senza scrivere codice**: basta descrivere il mod a Claude in sessione interattiva (es. "fammi un mod che mostra il branch git sopra il prompt") — la skill built-in `plugin-authoring` scrive i file in `~/.claude/dev-mods/<session-id>/` e propone hot reload per il resto della sessione.
- **Distribuzione**: un mod e' un plugin come un altro — versionato nel manifest, pubblicato su un marketplace (vedi [11.2](#112-marketplace-ufficiale)) e installato/aggiornato con i comandi `/plugin` di sempre.

**Built-in: "You should know"** — primo mod ufficiale bundlato: un side-agent opt-in che osserva la sessione e segnala cose che l'utente o Claude potrebbero perdere. Richiede telemetria attiva (sessioni first-party):
```bash
/plugin enable cc-plugin-you-should-know@builtin
```

<sub>Aggiornato 2026-10-02 via daily what's new. Fonte: [GitHub Releases v2.1.287](https://github.com/anthropics/claude-code/releases/tag/v2.1.287) · [code.claude.com/docs/en/plugins/mods/create](https://code.claude.com/docs/en/plugins/mods/create) · [@bcherny](https://x.com/bcherny/status/2105756563302723721) · [@ClaudeDevs](https://x.com/ClaudeDevs/status/2105721434807083061).</sub>

---

## 11.1c Claude Platform: plugin built-in per la doc API (da v2.1.349)

Da v2.1.349 (16 dic 2026) Claude Code include **Claude Platform**, un plugin built-in che cerca la documentazione della Claude API direttamente dentro una sessione interattiva — senza aprire il browser o copiare esempi a mano. Disponibile su piani Pro, Max e Ultra, attivo di default:

```bash
/plugin disable claude-platform@builtin   # disattiva se non serve
```

E' il secondo mod/plugin built-in dopo "You should know" (v2.1.287, vedi [11.1b](#111b-claude-mods-plugin-con-hook-a-funzione-da-v21287)) a essere bundlato direttamente con l'harness invece che distribuito via marketplace.

<sub>Aggiornato 2026-12-17 via daily what's new. Fonte: [GitHub Releases v2.1.349](https://github.com/anthropics/claude-code/releases/tag/v2.1.349).</sub>

---

## 11.2 Marketplace ufficiale

- **`claude-plugins-official`** — auto-disponibile, ~101 plugin (mar 2026)
- Browse: https://claude.com/plugins
- Submit: https://claude.ai/settings/plugins/submit

### Categorie

1. **Code intelligence (LSP)**: `clangd-lsp`, `csharp-lsp`, `gopls-lsp`, `jdtls-lsp`, `kotlin-lsp`, `lua-lsp`, `php-lsp`, `pyright-lsp`, `rust-analyzer-lsp`, `swift-lsp`, `typescript-lsp` — danno automatic diagnostics + code navigation.
2. **External integrations**: `github`, `gitlab`, `atlassian`, `asana`, `linear`, `notion`, `figma`, `vercel`, `firebase`, `supabase`, `slack`, `sentry`.
3. **Development workflows**: `commit-commands`, `pr-review-toolkit`, `agent-sdk-dev`, `plugin-dev`.
4. **Output styles**: `explanatory-output-style`, `learning-output-style`.

Demo plugin source: https://github.com/anthropics/claude-code/tree/main/plugins.

---

## 11.3 Comandi plugin

```bash
# Marketplace
/plugin marketplace add anthropics/claude-code
/plugin marketplace add https://gitlab.com/org/plugins.git#v1.0.0
/plugin marketplace add ./local-marketplace
/plugin marketplace list
/plugin marketplace update <name>
/plugin marketplace remove <name>

# Plugin
/plugin install plugin-name@marketplace-name
/plugin install git@github.com:org/plugin-repo.git   # da indirizzo git diretto (da v2.1.337)
/plugin install owner/repo                            # forma breve equivalente
/plugin enable / disable / uninstall plugin-name@marketplace-name
/plugin list [--enabled|--disabled]    # elenca plugin installati, filtra per stato (da v2.1.163)
/plugin                            # UI tabbed: Discover, Installed, Marketplaces, Errors

# CLI
claude plugin install formatter@your-org --scope project
/reload-plugins                    # apply senza restart
```

Da **v2.1.337** (4 dicembre 2026), `/plugin install` accetta anche un indirizzo git diretto — `git@`, `https://` o la forma breve `owner/repo` — e installa e attiva il plugin subito, senza passare prima da `/plugin marketplace add` e un marketplace registrato. Utile per provare rapidamente un plugin pubblicato su un repo GitHub/GitLab senza doverlo aggiungere come marketplace a parte.

<sub>Aggiornato 2026-12-14 via daily what's new. Fonte: [GitHub Releases v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337).</sub>

### Gestione dipendenze tra plugin (da v2.1.143)

Quando un plugin dipende da un altro, il sistema applica la dipendenza in modo automatico:

- **Disabilitazione**: `claude plugin disable <name>` rifiuta l'operazione se un altro plugin abilitato dipende dal target. L'output include un hint con il comando copy-pasteable per disabilitare l'intera catena nell'ordine corretto.
- **Abilitazione**: `claude plugin enable <name>` forza l'abilitazione di tutte le dipendenze transitive, senza richiedere passi manuali.

```bash
# Esempio: formatter-pro dipende da base-lsp
claude plugin disable base-lsp
# → Errore: formatter-pro dipende da base-lsp.
# → Per disabilitare entrambi: claude plugin disable formatter-pro && claude plugin disable base-lsp

claude plugin enable formatter-pro
# → Abilita automaticamente base-lsp (dipendenza transitiva)
```

<sub>Aggiornato 2026-05-16 via daily what's new. Fonte: [GitHub Releases v2.1.143](https://github.com/anthropics/claude-code/releases/tag/v2.1.143).</sub>

### Pre-install preview (da v2.1.145)

Prima di installare un plugin, le tab **Discover** e **Browse** del marketplace (`/plugin`) mostrano in anteprima tutto cio' che il plugin portera' nell'ambiente:

- Slash command aggiunti
- Agenti definiti
- Skill disponibili
- Hook registrati
- Server MCP e LSP configurati

Questa visibilita' permette di valutare l'impatto di un plugin — permessi, tool, surface esposta — senza committere l'installazione.

```
/plugin              # apre UI tabbed
# → tab Discover: sfoglia marketplace con anteprima per ogni plugin
# → tab Browse: cerca plugin; click per vedere i dettagli prima di /plugin install
```

Il campo "Last updated" e' ora visibile anche nelle tab Browse/Discover.

<sub>Aggiornato 2026-05-20 via daily what's new. Fonte: [GitHub Releases v2.1.145](https://github.com/anthropics/claude-code/releases/tag/v2.1.145).</sub>

### Caricamento da archivio o URL (da v2.1.128–129)

Per testare un plugin senza aggiungerlo a un marketplace, o per distribuire plugin interni da un artifact store:

```bash
claude --plugin-dir ./my-plugin.zip                    # archivio .zip locale
claude --plugin-url https://example.com/my-plugin.zip  # scarica da URL (sessione corrente)
```

<sub>Aggiornato 2026-05-09 via daily what's new. Fonte: [code.claude.com/docs/en/whats-new/2026-w19](https://code.claude.com/docs/en/whats-new/2026-w19).</sub>

### Plugin locali: auto-loading e scaffolding (da v2.1.157)

Da v2.1.157, qualsiasi directory plugin posizionata in `.claude/skills/<nome>/` viene caricata automaticamente all'avvio della sessione, senza richiedere registrazione nel marketplace o comando `/plugin install`. E' sufficiente creare la struttura con il manifest e il plugin diventa attivo.

Per scaffoldare rapidamente un plugin con la struttura corretta:

```bash
claude plugin init my-plugin
# → crea .claude/skills/my-plugin/ con .claude-plugin/plugin.json e struttura base pronta
```

Casi d'uso tipici:
- Plugin interni al progetto non destinati alla distribuzione
- Prototipazione rapida di skill + hook + MCP bundle prima della pubblicazione
- Override locale di behavior con plugin personalizzati per il team

Il plugin auto-loadato appare nella tab **Installed** di `/plugin` e rispetta tutti gli scope (project vs user) in base alla directory di destinazione (`.claude/skills/` vs `~/.claude/skills/`).

<sub>Aggiornato 2026-05-30 via daily what's new. Fonte: [GitHub Releases v2.1.157](https://github.com/anthropics/claude-code/releases/tag/v2.1.157).</sub>

### `claude plugin eval`: testare un plugin con risultati riproducibili (da v2.1.269)

Da v2.1.269, gli autori di plugin non devono piu' verificare a mano se una skill o un agente si comporta come previsto: `claude plugin eval` esegue la eval suite del plugin contro Claude Code e restituisce un risultato con punteggio, riproducibile, in due formati.

```bash
claude plugin eval ./my-plugin              # esegue la suite, report leggibile a schermo
claude plugin eval ./my-plugin --json        # output JSON (CI, script)
claude plugin eval ./my-plugin --html report.html   # report HTML navigabile
claude plugin eval --help                    # opzioni complete
```

Casi d'uso tipici:
- Regressioni su skill/agent dopo una modifica al `SKILL.md` o al prompt
- Confronto tra versioni di un plugin prima di pubblicare un aggiornamento sul marketplace
- Gate di CI per plugin interni: eval come step prima del merge

<sub>Aggiornato 2026-09-12 via daily what's new. Fonte: [GitHub Releases v2.1.269](https://github.com/anthropics/claude-code/releases/tag/v2.1.269).</sub>

---

## 11.4 Scope di installazione

| Scope | Visibile a | Storage |
|---|---|---|
| User (default) | Tutti i progetti tuoi | `~/.claude/` |
| Project | Collaborators (versionato) | `.claude/settings.json` |
| Local | Solo te, in questo repo | `.claude/settings.local.json` (gitignore) |
| Managed | Org via admin | Managed settings |

---

## 11.4b Sync plugin da claude.ai al terminale (da v2.1.275)

Da v2.1.275, i **plugin abilitati sull'account claude.ai** (web) si sincronizzano automaticamente nelle sessioni CLI loggate con lo stesso account — stesso meccanismo del sync skill, vedi [9.2b](./09-skills.md#92b-sync-skill-da-claudeai-al-terminale-da-v21275). Riguarda solo l'abilitazione a livello account: scope User/Project/Local/Managed della tabella sopra restano invariati e hanno priorita' come sempre.

Opt-out per progetto:
```json
{
  "syncClaudeAiPlugins": false
}
```

---

## 11.5 Auto-update

Toggle per marketplace via UI:
- Official: enabled di default
- Third-party: disabled di default

```bash
DISABLE_AUTOUPDATER=1            # disabilita CC + plugin
FORCE_AUTOUPDATE_PLUGINS=1       # plugin auto-update anche con autoupdater off
```

---

## 11.6 Team / org marketplaces

```json
{
  "extraKnownMarketplaces": {
    "my-team-tools": {
      "source": { "source": "github", "repo": "your-org/claude-plugins" }
    }
  }
}
```

### Managed restrictions

```json
{
  "strictKnownMarketplaces": ["claude-plugins-official", "my-team-tools"],
  "blockedMarketplaces": ["random/marketplace"],
  "allowManagedMcpServersOnly": true,
  "pluginTrustMessage": "I plugin sono validati dal team Sec."
}
```

Da v2.1.117: `blockedMarketplaces`/`strictKnownMarketplaces` enforced anche con managed settings.

---

## 11.7 Plugin con monitor

`monitors/monitors.json` (da v2.1.106):
```json
[
  {
    "name": "error-log",
    "command": "tail -F ./logs/error.log",
    "description": "Application error log"
  }
]
```

Ogni stdout line → notifica nella sessione (vedi [14 Loop & Monitor](./14-loop-monitor.md)).

---

## 11.8 Plugin con LSP

`.lsp.json`:
```json
{
  "servers": {
    "typescript": {
      "command": "npx",
      "args": ["typescript-language-server", "--stdio"]
    }
  }
}
```

LSP ufficiali: `typescript-lsp`, `pyright-lsp`, `rust-analyzer-lsp`, `gopls-lsp`, ecc. Forniscono auto-diagnostics + code navigation a Claude.

---

## 11.9 Esempi marketplace community

| Marketplace | Cosa offre |
|---|---|
| `daymade/claude-code-skills` | Skill curate (productivity, code review) |
| `alirezarezvani/claude-skills` | 232+ skill |
| `dashed/claude-marketplace` | Locale, sysadmin tooling |
| `ooiyeefei/ccc` (`ccc-skills`) | Excalidraw architecture diagrams |
| `claudemarketplaces.com` | Aggregatore |

---

## 11.10 Tips operative

1. **Plugin > skill solo** quando vuoi distribuire piu' artifact insieme (skill + agent + hook + MCP).
2. **LSP plugin per ogni linguaggio principale**: enormous quality lift su navigazione codice.
3. **Monitor plugin** per sessioni lunghe: tail error log come notifica push.
4. **Custom team marketplace** in azienda: mantieni in `your-org/claude-plugins`, aggiungilo via `/plugin marketplace add`.
5. **`pluginTrustMessage`** in managed settings per spiegare al team la review process.

---

## 11.11 Annunci rilevanti

- **Customizability** (feb 2026): "hooks, plugins, LSPs, MCPs, skills, effort, custom agents, status lines, output styles" — [@bcherny](https://x.com/bcherny/status/2021699851499798911)
- Hidden features Boris (mar 2026) — [@bcherny](https://x.com/bcherny/status/2038454336355999749)
- Plugin executables sul `PATH` di Bash tool (Week 14, v2.1.94)
- Plugin auto-install deps (v2.1.117)
- Plugin da `.zip` e URL (Week 19, v2.1.128–129): `--plugin-dir` accetta `.zip`, `--plugin-url` scarica da URL
- `claude plugin eval` (v2.1.269, 11 set 2026): eval suite con report JSON/HTML — vedi [11.3](#113-comandi-plugin)
- Sync plugin da claude.ai al terminale (v2.1.275, 17 set 2026) — vedi [11.4b](#114b-sync-plugin-da-claudeai-al-terminale-da-v21275)

<sub>Aggiornato 2026-09-18 via daily what's new. Fonte: [GitHub Releases v2.1.275](https://github.com/anthropics/claude-code/releases/tag/v2.1.275).</sub>

---

← [10 MCP](./10-mcp.md) · Successivo → [12 Agent Teams](./12-agent-teams.md)
