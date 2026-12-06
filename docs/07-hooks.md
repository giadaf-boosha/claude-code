# 07 — Hooks

> 📍 [README](../README.md) → [Estensibilita'](../README.md#estensibilita) → **07 Hooks**
> 🔧 Operational · 🔴 Advanced

Gli hook permettono di intercettare deterministicamente il lifecycle di Claude Code: 28+ eventi, 5 tipi di handler, condizioni `if`, scope multipli.

## Cosa e' concettualmente

> Gli hook sono **interrupt deterministici** del lifecycle agent. Sono il modo in cui dichiari **regole non negoziabili** che il modello non puo' aggirare: il check viene eseguito da uno script (shell, HTTP, MCP tool), non dall'LLM. Layer 3 dell'Authority dell'harness.

**Modello mentale**: come i `pre-commit` hook di git, ma per ogni evento del ciclo di vita dell'agent (PreToolUse, PostToolUse, Stop, Notification, ...). Deterministici per definizione.

**Componente harness IMPACT**: Authority (Layer 3) + Control flow (lifecycle injection).

**Per il deep-dive**: [04b — Authority model § Layer 3](./04b-authority-model.md#layer-3-—-hooks-custom-logic).

> Fonte: [`/en/hooks`](https://code.claude.com/docs/en/hooks).

> 🆕 Da v2.1.287, i plugin possono aggiungere anche **hook a funzione** (JS/TypeScript, con UI e stato) oltre agli hook JSON qui descritti — vedi [11.1b — Claude Mods](./11-plugins-marketplace.md#111b-claude-mods-plugin-con-hook-a-funzione-da-v21287).

---

## 7.1 Eventi supportati (30+)

| Evento | Quando fire | Bloccabile? |
|---|---|---|
| `SessionStart` | Inizio o resume sessione | No |
| `SessionEnd` | Termine sessione | No |
| `UserPromptSubmit` | Prompt utente prima di processing | Si' |
| `UserPromptExpansion` | Slash command appena espanso | Si' |
| `PreToolUse` | Prima di tool call | Si' |
| `PermissionRequest` | Permission dialog | Si' |
| `PermissionDenied` | Auto mode classifier nega | No |
| `PostToolUse` | Tool success | No |
| `PostToolUseFailure` | Tool fail | No |
| `PostToolBatch` | Fine batch parallelo | Si' |
| `Stop` | Claude termina turn | Si' |
| `StopFailure` | Turn ends per API error | No |
| `Notification` | Notifica Claude Code | No |
| `SubagentStart` / `SubagentStop` | Subagent spawn / finish | Stop=Si' |
| `TaskCreated` / `TaskCompleted` | Task list events | Si' |
| `TeammateIdle` | Teammate sta per idle (Agent Teams) | Si' |
| `InstructionsLoaded` | CLAUDE.md / rules caricati | No |
| `ConfigChange` | Config file cambia | Si' |
| `CwdChanged` | cwd cambia | No |
| `FileChanged` | File watched cambia | No |
| `WorktreeCreate` / `WorktreeRemove` | Worktree events | Create=Si' |
| `PreCompact` (da v2.1.106) | Prima di compaction | Si' |
| `PostCompact` | Dopo compaction | No |
| `Elicitation` / `ElicitationResult` | MCP server input request | Si' |
| `MessageDisplay` | Messaggio assistente prima della visualizzazione (da v2.1.152) | Si' |
| `PreModelSwitch` / `PostModelSwitch` (da v2.1.251) | Prima/dopo un cambio di modello a runtime | Pre=Si' |
| `Interrupt` (da v2.1.335) | Turno interrotto: persona, altra sessione o sistema | No |

---

## 7.2 Anatomia (`settings.json`)

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "if": "Bash(rm *)",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-rm.sh",
            "timeout": 600,
            "statusMessage": "Validating...",
            "shell": "bash"
          }
        ]
      }
    ]
  }
}
```

Conditional `if:` (da v2.1.83): permette di matchare pattern fini-grained dentro lo stesso evento+tool.

---

## 7.3 Cinque tipi di handler

1. **`command`** — esegue uno shell script
   - Input via stdin JSON (event payload)
   - Output via stdout (JSON) + exit code
   - Errori su stderr
   - **`args: string[]`** (exec form, da v2.1.139): se presente, il comando viene eseguito direttamente senza shell intermediaria (no `sh -c`). Evita shell injection, utile per script con argomenti controllati:
     ```json
     { "type": "command", "args": ["/path/to/script.sh", "--flag", "value"] }
     ```

2. **`http`** — POST con JSON body verso URL
   - Header configurabili
   - `allowedEnvVars` (whitelist) per secret in env
   - Timeout configurabile

3. **`mcp_tool`** (da v2.1.118) — chiama un tool di un server MCP
   - Output formato come `command`

4. **`prompt`** — single-turn al model con yes/no decision

5. **`agent`** — spawna subagent (Read, Grep, Glob), restituisce decision JSON

---

## 7.4 Matcher syntax

- `*` o `""` o omesso → match all
- Solo `[A-Za-z0-9_|]` → exact o list (`Bash`, `Edit|Write`)
- Altri caratteri → JS regex (`^Notebook`, `mcp__memory__.*`)

---

## 7.5 Exit codes (handler `command`)

| Exit | Significato |
|---|---|
| `0` + JSON output | Process decision |
| `2` | Blocking, stderr → Claude (motivazione) |
| altro | Non-blocking, stderr → log (default) |

**`onFailure: "block"`** (handler `command`/`http`, da v2.1.295): di default un hook che non parte, va in timeout o esce con un codice inatteso e' trattato come "altro" — non-blocking, l'azione prosegue. Per regole di sicurezza non negoziabili questo e' un fail-open indesiderato: con `"onFailure": "block"` sullo stesso oggetto hook, un fallimento del processo diventa equivalente a exit `2` e blocca l'azione invece di lasciarla passare.

```json
{ "type": "command", "command": "./guard.sh", "onFailure": "block" }
```

<sub>Aggiornato 2026-10-09 via daily what's new. Fonte: [GitHub Releases v2.1.295](https://github.com/anthropics/claude-code/releases/tag/v2.1.295).</sub>

---

## 7.6 Output JSON tipici

### PreToolUse

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow|deny|ask|defer",
    "permissionDecisionReason": "...",
    "updatedInput": { "field": "modified" },
    "additionalContext": "..."
  }
}
```

### Top-level (UserPromptSubmit, PostToolUse, Stop)

```json
{
  "decision": "block",
  "reason": "...",
  "additionalContext": "..."
}
```

### PostToolUse — output override (da v2.1.121)

I PostToolUse hook possono sostituire l'output restituito a Claude tramite `hookSpecificOutput.updatedToolOutput`. Prima di v2.1.121 era disponibile solo per tool MCP; ora funziona su qualsiasi tool (Bash, Edit, Write, ecc.).

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "updatedToolOutput": "output trasformato o sanitizzato"
  }
}
```

Casi d'uso: redact token/secret nell'output Bash prima che il modello li legga, normalizzare JSON verbose, aggiungere metadata di contesto.

### PostToolUse — `continueOnBlock` (da v2.1.139)

Per default, se un PostToolUse hook ritorna `decision: block`, il turno corrente si interrompe. Con `continueOnBlock: true` nella configurazione dell'hook, il turno prosegue anche dopo il rifiuto — utile per validazioni non critiche che non devono bloccare il flusso.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{
          "type": "command",
          "command": ".claude/hooks/warn-large-output.sh",
          "continueOnBlock": true
        }]
      }
    ]
  }
}
```

### MessageDisplay (da v2.1.152)

Il nuovo evento `MessageDisplay` intercetta ogni messaggio dell'assistente prima che venga visualizzato. Permette di trasformare il testo o nasconderlo completamente — utile per redact di token/segreti, formatting custom, logging selettivo.

```json
{
  "hookSpecificOutput": {
    "hookEventName": "MessageDisplay",
    "suppressOutput": true
  }
}
```

Per trasformare il testo invece di nasconderlo, ometti `suppressOutput` e ritorna `transformedContent`:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "MessageDisplay",
    "transformedContent": "testo trasformato o filtrato"
  }
}
```

### Stop / SubagentStop — `additionalContext` (da v2.1.163)

I hook `Stop` e `SubagentStop` possono ora restituire `hookSpecificOutput.additionalContext` per iniettare feedback nel turn e farlo continuare, senza che l'output venga classificato come errore hook. Precedentemente questi hook potevano solo bloccare (exit 2) o non fare nulla: ora possono guidare il comportamento del modello alla fine di un turn o al termine di un subagent.

```json
{
  "hookSpecificOutput": {
    "hookEventName": "Stop",
    "additionalContext": "La task non e' ancora completa: verifica che il file di test esista prima di terminare."
  }
}
```

Casi d'uso tipici: validazioni post-turn (es. test obbligatori prima di chiudere), checklist di completamento, istruzioni di follow-up automatiche alla fine di ogni subagent.

<sub>Aggiornato 2026-06-05 via daily what's new. Fonte: [GitHub Releases v2.1.163](https://github.com/anthropics/claude-code/releases/tag/v2.1.163).</sub>

### SessionStart — `reloadSkills` e `sessionTitle` (da v2.1.152)

I `SessionStart` hook possono restituire due output aggiuntivi che agiscono sulla sessione appena avviata:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "reloadSkills": true,
    "sessionTitle": "Titolo custom della sessione"
  }
}
```

- `reloadSkills: true`: riscansiona le directory skill nella sessione corrente — utile per SessionStart hook che installano plugin o copiano file SKILL.md prima dell'inizio della sessione (equivalente a invocare `/reload-skills`).
- `sessionTitle`: imposta il titolo della sessione visibile in Agent View (`claude agents`) e nel tab del terminale.

Da v2.1.251, i `SessionStart` hook di tipo resume ricevono in input anche la staleness della sessione (da quanto e' inattiva) e una stima del costo di re-cache (token di prompt cache da ricaricare) — utile per script che decidono se avvisare l'utente o proporre un `/compact` prima di riprendere una sessione molto vecchia.

<sub>Aggiornato 2026-05-27 via daily what's new. Fonte: [GitHub Releases v2.1.152](https://github.com/anthropics/claude-code/releases/tag/v2.1.152).</sub>

### PreModelSwitch / PostModelSwitch (da v2.1.251)

Due nuovi hook event attorno ai cambi di modello a runtime: passaggio automatico dell'auto mode a un modello di fallback, uso di `/model`, o switch avviato da script/hook. `PreModelSwitch` puo' bloccare il cambio o chiederne conferma restituendo `decision: "block"`; `PostModelSwitch` riceve il cambio gia' avvenuto e serve a osservarlo (annotare la sessione, loggare il motivo su un canale esterno).

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreModelSwitch",
    "decision": "block",
    "reason": "Downgrade a Haiku non consentito su questo repo: usa /effort invece."
  }
}
```

Casi d'uso tipici: bloccare downgrade di modello non autorizzati su repo sensibili, notificare un canale Slack quando l'auto mode passa a un modello di fallback, tenere un audit trail dei cambi modello per motivi di costo o compliance.

<sub>Aggiornato 2026-08-29 via daily what's new. Fonte: [GitHub Releases v2.1.251](https://github.com/anthropics/claude-code/releases/tag/v2.1.251).</sub>

### Interrupt (da v2.1.335)

A differenza di `Stop` (fine naturale del turno), `Interrupt` scatta quando il turno viene **interrotto** prima della conclusione normale, e porta con se' **chi** l'ha fermato: una persona (Esc, Ctrl+C), un'altra sessione (es. un teammate che invia uno stop via `SendMessage`) o il sistema (restart, usage limit raggiunto). Utile per distinguere in audit/log un'interruzione volontaria da un arresto automatico, o per notificare un canale esterno solo quando e' stata una persona a fermare il lavoro.

<sub>Aggiornato 2026-12-06 via daily what's new. Fonte: [GitHub Releases v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335).</sub>

---

## 7.7 Scope dei hook

| Scope | Path |
|---|---|
| User-wide | `~/.claude/settings.json` |
| Project (git-shared) | `.claude/settings.json` |
| Project (gitignore) | `.claude/settings.local.json` |
| Plugin | `<plugin>/hooks/hooks.json` |
| Skill / Agent | frontmatter `hooks:` (component-scoped) |

Da v2.1.0: hooks possono stare direttamente nel frontmatter di skill e agent, scoped al componente.

---

## 7.8 Esempi pratici

### 1. Blocca `rm -rf` su path critici

`.claude/hooks/block-rm.sh`:
```bash
#!/bin/bash
read -r EVENT
PATTERN=$(echo "$EVENT" | jq -r '.tool_input.command')
if [[ "$PATTERN" == *"rm -rf"* && "$PATTERN" == *"/"* ]]; then
  echo '{"decision":"block","reason":"rm -rf su / bloccato"}'
  exit 0
fi
exit 0
```

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash", "hooks": [{ "type": "command", "command": ".claude/hooks/block-rm.sh" }] }
    ]
  }
}
```

### 2. Linter automatico post-edit

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "npm run lint:fix" }]
      }
    ]
  }
}
```

### 3. Nudge fine-turno (tip Boris Cherny)

> "Set up hooks. Hooks are a way to deterministically hook into Claude's lifecycle. Use them to: Automatically route permission requests to Slack or Opus; Nudge Claude to keep going when it reaches the end of a turn (you can even kick off an agent or use a prompt to decide..." — [@bcherny](https://x.com/bcherny/status/2021701059253874861)

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [{
          "type": "prompt",
          "prompt": "Hai completato tutto il task? Se no, continua. Se si', conferma e ferma."
        }]
      }
    ]
  }
}
```

### 4. Slack approval per permission request

```json
{
  "hooks": {
    "PermissionRequest": [
      {
        "hooks": [{
          "type": "http",
          "url": "https://hooks.slack.com/...",
          "allowedEnvVars": ["SLACK_WEBHOOK"]
        }]
      }
    ]
  }
}
```

### 5. PreCompact hook (da v2.1.106)

```json
{
  "hooks": {
    "PreCompact": [
      {
        "hooks": [{
          "type": "command",
          "command": "echo 'Salvataggio stato pre-compact' && ./scripts/snapshot.sh"
        }]
      }
    ]
  }
}
```

Exit 2 / `decision: block` → blocca compaction.

---

## 7.9 Disabilitazione e safety

- `disableAllHooks: true` (managed)
- `allowManagedHooksOnly: true`
- `allowedHttpHookUrls: [...]`
- `httpHookAllowedEnvVars: [...]`

Slow helper warning se hook >10s. PostToolUse hooks da v2.1.119 includono `duration_ms`.

---

## 7.10 Fonti / annunci

- Docs: [`/en/hooks`](https://code.claude.com/docs/en/hooks)
- Tip Boris su hooks: [@bcherny](https://x.com/bcherny/status/2021701059253874861)
- `effort.level` + `$CLAUDE_EFFORT` nei hook: v2.1.133 (7 mag 2026)
- PostToolUse output override universale: v2.1.121 (28 apr 2026)
- `mcp_tool` hook type: v2.1.118 (23 apr 2026)
- `PreCompact`: v2.1.106 (13 apr 2026)
- Conditional `if:`: v2.1.83 (24 mar 2026)

---

## 7.11 Input payload (stdin)

Ogni hook `command` riceve via stdin un JSON con i campi dell'evento. I campi variano per tipo di evento; questi sono comuni a tutti:

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": { },
  "effort": {
    "level": "high"
  }
}
```

**`effort.level`** (da v2.1.133): stringa con il livello di effort corrente della sessione (`low` | `medium` | `high` | `xhigh` | `max`). Accessibile anche come variabile d'ambiente `$CLAUDE_EFFORT` nel processo hook.

Caso d'uso tipico — linting condizionale sull'effort:

```bash
#!/bin/bash
read -r EVENT
EFFORT=$(echo "$EVENT" | jq -r '.effort.level // "high"')
if [[ "$EFFORT" == "xhigh" || "$EFFORT" == "max" ]]; then
  npm run lint:full
else
  npm run lint:quick
fi
exit 0
```

Il campo `$CLAUDE_EFFORT` e' lo stesso disponibile in [`${CLAUDE_EFFORT}` nelle skill](./09-skills.md) introdotto in v2.1.120 — ora accessibile uniformemente anche negli hook.

<sub>Aggiornato 2026-05-08 via daily what's new. Fonte: [GitHub Releases v2.1.133](https://github.com/anthropics/claude-code/releases).</sub>

---

← [06 CLAUDE.md + memory](./06-claude-md-memory.md) · Successivo → [08 Subagents](./08-subagents.md)
