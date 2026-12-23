# 10 — MCP (Model Context Protocol)

> 📍 [README](../README.md) → [Estensibilita'](../README.md#estensibilita) → **10 MCP**
> 🔧 Operational · 🟡 Intermediate

MCP e' il protocollo open per collegare LLM a tool esterni (DB, API, file, app). Donato a Linux Foundation a dicembre 2025 — lo stesso percorso seguito da Agent Skills a ottobre 2026, donato alla Agentic AI Foundation (vedi [09 Skills § 9.0b](./09-skills.md#90b-governance-agent-skills-donato-alla-agentic-ai-foundation-ott-2026)): MCP copre il Tool layer (accesso a dati/azioni esterne), Skills il layer procedurale (come usarli).

## Cosa e' concettualmente

> MCP e' il **protocollo standard per il Tool layer**. Trasforma "ogni LLM ha la sua syntax di tool calling" in "tutti gli LLM compatibili con MCP usano server scritti una sola volta". E' lo stesso paradigma di USB: un protocollo, infinite peripheriche.

**Modello mentale**: MCP = USB per LLM. Server MCP = device USB. Client MCP (Claude Code) = host USB. Plug-and-play, vendor-agnostic.

**Componente harness IMPACT**: Tool layer (extensibile + standardizzato).

**Per il deep-dive**: [11 — Plugins & marketplace](./11-plugins-marketplace.md) per come distribuire server MCP via plugin.

> Fonte: [`/en/mcp`](https://code.claude.com/docs/en/mcp).

---

## 10.1 Configurazione base

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    },
    "github-remote": {
      "type": "http",
      "url": "https://mcp.githubapp.com/v1/sse",
      "headers": { "Authorization": "Bearer ${GITHUB_TOKEN}" }
    }
  }
}
```

---

## 10.2 Transports

| Transport | Quando |
|---|---|
| `stdio` | Server eseguito come comando locale (default) |
| `http` / `sse` | Server remoto su URL |

---

## 10.2b Spec MCP 2026-07-28 (core stateless)

Il 28 luglio 2026 e' uscita la spec **MCP 2026-07-28**, il maggior aggiornamento del protocollo dal lancio: il layer protocollare passa da un modello **bidirezionale stateful** a **request/response stateless**. Concretamente:

- Sparisce l'header `Mcp-Session-Id`: ogni request e' autosufficiente e puo' essere gestita da **qualsiasi istanza** del server, non serve piu' affinita' di sessione.
- I server remoti possono girare su infrastruttura **serverless/edge** invece di dover mantenere processo e stato tra una request e l'altra.
- **OAuth/OIDC rafforzati** per l'autorizzazione dei server remoti (vedi [10.11](#1011-oauth-per-server-remoti)).
- **Extension versionate** per Apps e Tasks, per far evolvere queste superfici senza rompere i client esistenti.

Il supporto e' in rollout sui prodotti Claude, incluso Claude Code — i server `http`/`sse` esistenti restano compatibili, la migrazione riguarda soprattutto chi implementa server MCP. Da tenere distinto dagli **MCP tunnels** (research preview da maggio 2026): quelli risolvono l'accesso a server dentro reti private via connessione outbound-only, non riguardano lo stato del protocollo.

<sub>Aggiornato 2026-07-29 via daily what's new. Fonte: [Anthropic blog](https://claude.com/blog/bringing-mcp-2026-07-28-to-claude).</sub>

---

## 10.3 Comandi

```bash
claude mcp add <name>            # CLI wizard
claude mcp add --web             # aggiunge un server MCP remoto come connector claude.ai (da v2.1.335)
claude mcp serve                 # gestione
claude mcp login <name>          # autentica server MCP da CLI (senza /mcp interattivo)
claude mcp login <name> --no-browser  # per sessioni SSH headless (token via stdin)
claude mcp logout <name>         # rimuove credenziali salvate per il server
/mcp                              # UI interattiva (in sessione) + OAuth
--mcp-config <file-or-json>       # ripetibile
--strict-mcp-config               # solo server elencati
```

`claude mcp login/logout` (introdotti in v2.1.186) semplificano i workflow CI/CD e SSH dove aprire il browser per il flusso OAuth non e' praticabile. Equivalenti funzionali del flusso "Authorize" nel menu `/mcp`, ma invocabili da script o prima ancora di aprire una sessione.

Da **v2.1.335** (2 dicembre 2026), `claude mcp add --web` fa il percorso inverso: invece di collegare un server MCP a una sessione CLI, lo registra come **connector di claude.ai** direttamente dal terminale, senza passare dalla UI web dei settings (richiede un piano a pagamento). Utile per chi gestisce i server MCP come codice/config versionata e vuole propagarli anche ai connector claude.ai senza un passaggio manuale via browser.

<sub>Aggiornato 2026-12-14 via daily what's new. Fonte: [GitHub Releases v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335).</sub>

<sub>Aggiornato 2026-06-23 via daily what's new. Fonte: [GitHub Releases v2.1.186](https://github.com/anthropics/claude-code/releases/tag/v2.1.186).</sub>

---

## 10.3b Task MCP in background (da v2.1.319)

Quando un server MCP esegue una tool call come **task** (lavoro lungo, non una risposta immediata), Claude Code la sposta in background e riporta il risultato a Claude quando finisce, invece di bloccare il turno in attesa. Il comportamento riusa lo stesso pattern dei comandi shell background e di Monitor: il thread principale resta libero, il risultato arriva come notifica quando e' pronto.

Per tornare al comportamento precedente (attesa sincrona dentro la tool call):

```bash
CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND=1
```

<sub>Aggiornato 2026-11-07 via daily what's new. Fonte: [GitHub Releases v2.1.319](https://github.com/anthropics/claude-code/releases/tag/v2.1.319).</sub>

---

## 10.3c Invio file locali ai connector (beta, da v2.1.354)

Da v2.1.354, Claude Code puo' mandare un file del progetto direttamente a un connector che supporta l'invio — terminale, VS Code e desktop app (non disponibile in `-p`). Alla prima richiesta verso ciascun connector Claude chiede conferma prima di procedere; sui piani Team ed Enterprise un owner deve prima abilitare **File transfers** nei settings dell'organizzazione. Non funziona con API key diretta o via cloud provider (Bedrock, Vertex, Foundry).

Simmetricamente, i file che un connector restituisce (report generati, export, allegati) si salvano in `~/.claude/projects/<progetto>/connector-downloads`, con la stessa richiesta di conferma e lo stesso requisito **File transfers** su Team/Enterprise. I connector custom e i server MCP aggiunti manualmente non supportano (ancora) l'invio/ricezione file — la feature riguarda i connector claude.ai di prima parte.

<sub>Aggiornato 2026-12-23 via daily what's new. Fonte: [GitHub Releases v2.1.354](https://github.com/anthropics/claude-code/releases/tag/v2.1.354) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Vedi anche [docs/19-changelog.md](./19-changelog.md).</sub>

---

## 10.4 Scope settings

| Campo | Effetto |
|---|---|
| `enabledMcpjsonServers` | Whitelist server da `.mcp.json` |
| `disabledMcpjsonServers` | Blacklist |
| `enableAllProjectMcpServers` | Abilita tutti i server progetto |
| `allowedMcpServers` / `deniedMcpServers` | Allow/deny rules |
| `allowManagedMcpServersOnly` | Enterprise: solo server policy |

> **Sicurezza `.mcp.json` auto-approvati** (da v2.1.196): `claude mcp list`/`get` non avvia piu' server elencati in `.mcp.json` che un repository ha auto-approvato tramite un `.claude/settings.json` committato. I workspace non affidabili mostrano `⏠ Pending approval` invece di avviare i server direttamente. Per approvare esplicitamente un server da repo di terze parti, usare `enabledMcpjsonServers` in `.claude/settings.local.json` (gitignored) anziche' affidarsi all'auto-approvazione da settings committati.

<sub>Aggiornato 2026-06-30 via daily what's new. Fonte: [GitHub Releases v2.1.196](https://github.com/anthropics/claude-code/releases/tag/v2.1.196).</sub>

---

## 10.5 MCP Registry ufficiale

Anthropic mantiene un registry pubblico:
```
https://api.anthropic.com/mcp-registry/v0/servers
```

Server "commercial" includono: GitHub, GitLab, Atlassian, Slack, Notion, Figma, Vercel, Sentry, Linear, Asana, Firebase, Supabase, ecc.

> 770+ MCP server censiti tra ufficiali e community (riferimento: [claudemarketplaces.com](https://claudemarketplaces.com)).

---

## 10.6 MCP tool search (scale)

Per server con molti tool, Claude Code carica gli schemi **on-demand** via `ToolSearch`. Quando un tool diventa rilevante per il task, viene "promosso" e diventa direttamente chiamabile.

> Fonte: [`/en/mcp#scale-with-mcp-tool-search`](https://code.claude.com/docs/en/mcp#scale-with-mcp-tool-search).

Vantaggi:
- Riduce token consumption all'avvio
- Permette di tenere connessi decine di server senza esplodere il context

### `alwaysLoad` (da v2.1.121)

Per server critici dove la deferral causa frizione — tool sempre usati o con nomi non disambiguabili dalla ricerca — `alwaysLoad: true` disabilita la deferral:

```json
{
  "mcpServers": {
    "my-core-server": {
      "command": "npx",
      "args": ["my-mcp-server"],
      "alwaysLoad": true
    }
  }
}
```

Tutti i tool del server vengono caricati all'avvio della sessione, indipendentemente dal task. Usare con parsimonia su server con molti tool: incrementa token consumption iniziale.

<sub>Aggiornato 2026-04-28 via daily what's new. Fonte: [GitHub Releases v2.1.121](https://github.com/anthropics/claude-code/releases).</sub>

---

## 10.7 MCP prompts come slash commands

I server possono esporre prompts che diventano automaticamente:
```
/mcp__<server>__<prompt>
```

Discovery: `/mcp` mostra tutti i prompts dei server connessi.

---

## 10.8 Channels (research preview)

Server MCP possono **pushare eventi** nella sessione attiva (notifications real-time invece di polling). Tipici use case: Telegram, Discord, iMessage, webhook custom.

CLI:
```bash
claude --channels    # ascolta eventi Channels
```

Settings:
```json
{
  "channelsEnabled": true,
  "allowedChannelPlugins": ["telegram", "discord"]
}
```

> Fonte: [`/en/channels`](https://code.claude.com/docs/en/channels).

### 10.8b Sottoscrizione a eventi da server MCP (beta, da v2.1.349)

Da v2.1.349 (16 dic 2026) Claude Code puo' **sottoscrivere gli eventi emessi da un server MCP qualsiasi** (opt-in beta, piani Pro/Max/Ultra), un primitivo piu' generale rispetto ai Channels sopra (pensati per plugin canale specifici come Telegram/Discord): qui e' il protocollo MCP stesso a far arrivare l'evento, senza passare da un plugin dedicato. Da v2.1.352 (17 dic) le sottoscrizioni non scadono piu' dopo 30 minuti in sessioni Remote Control, VS Code e Claude Desktop (prima si interrompevano e andavano riattivate).

> Fonte: [`/en/mcp`](https://code.claude.com/docs/en/mcp).

<sub>Aggiornato 2026-12-19 via daily what's new. Fonte: [GitHub Releases v2.1.349](https://github.com/anthropics/claude-code/releases/tag/v2.1.349) · [v2.1.352](https://github.com/anthropics/claude-code/releases/tag/v2.1.352).</sub>

---

## 10.9 Permission per tool MCP

Sintassi nelle deny/allow rules:
```
MCP(server)            // tutti i tool del server
MCP(server *)          // prefix match
MCP(server.tool)       // tool specifico
```

---

## 10.10 Per-tool result-size override

Da v2.1.94 (Week 14):
```json
{
  "mcpResultSizeOverrides": {
    "playwright.screenshot": 524288,    // 500KB per questo tool
    "github.fetch_pr": 65536
  }
}
```

Default cap: ~25KB. Se troppo basso, tool restituiscono "TRUNCATED".

---

## 10.11 OAuth per server remoti

I server HTTP/SSE possono richiedere OAuth. Flow:
1. `/mcp` → seleziona server → Authorize
2. Browser apre OAuth provider
3. Redirect locale → token salvato in keychain
4. Refresh automatico

Esempio: server GitHub remoto, Linear, Asana, Notion, Atlassian.

---

## 10.12 Tips operative

1. **MCP > custom CLI tool** quando il tool serve a piu' Claude Code session.
2. **Stdio per local-only** (es. database in dev), HTTP per shared (es. servizio team).
3. **`--strict-mcp-config`** in CI per riproducibilita'.
4. **Channels per real-time**: invece di `/loop` polling, lascia che il server pushi gli eventi.
5. **Restringi permessi MCP** specialmente in plan/auto mode: alcuni tool MCP possono fare azioni con effetto esterno (POST, delete).
6. **Valuta tool search** se hai molti server connessi: meno token in init.

---

## 10.13 Risorse

- Specifica MCP: https://modelcontextprotocol.io
- Server ufficiali: vedi `claude mcp list` o registry
- Community list: https://github.com/punkpeye/awesome-mcp-servers
- Marketplace plugin con MCP integrati: https://claudemarketplaces.com

---

← [09 Skills](./09-skills.md) · Successivo → [11 Plugins & Marketplace](./11-plugins-marketplace.md)
