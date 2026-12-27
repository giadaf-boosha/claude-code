# 04 — Modalita' permessi, Sandbox, Checkpoints

> 📍 [README](../README.md) → [Workflow](../README.md#workflow) → **04 Permessi**
> 🔧 Operational · 🟡 Intermediate

Claude Code ha 6 permission modes, una sandbox OS-level e un sistema di checkpoint per il rollback. Questo documento li copre tutti.

## Cosa e' concettualmente

> Le modalita' permessi sono il **Layer 1** dell'Authority dell'harness: dichiari cosa l'agent puo' fare a runtime. La sandbox e' il **Layer 2** (OS-level). I checkpoint sono il **layer State**: snapshot per recovery deterministico.

**Modello mentale**: permission mode = profilo `sudoers`; sandbox = container Docker; checkpoint = snapshot di filesystem.

**Componente harness IMPACT**: Authority (permission + sandbox) + State (checkpoints).

**Per il deep-dive**: [04b — Authority model](./04b-authority-model.md) per il framework completo.

---

## 4.1 Permission modes

Cycle: `Shift+Tab` → `manual` → `acceptEdits` → `plan`.

> **v2.1.200 (3 lug 2026)**: il mode precedentemente chiamato `default` e' stato rinominato `manual` in tutta la UI (CLI, VS Code, JetBrains). Comportamento invariato — solo letture auto-approvate. Aggiornare eventuali script che passavano `--permission-mode default` in `--permission-mode manual`.

| Mode | Run senza prompt | Use case |
|---|---|---|
| `manual` | Solo reads | Sensitive work (ex `default`, rinominato v2.1.200) |
| `acceptEdits` | Reads + file edits + filesystem cmd (mkdir, touch, mv, cp, rm, rmdir, sed) entro working dir | Iterazione |
| `plan` | Solo reads | Esplora prima di modificare |
| `auto` | Tutto + classifier | **Default su Pro/Max/Team dal 14 ago 2026** (v. [4.3](#43-auto-mode-da-v2183-default-promaxteam-da-14-ago-2026)); richiede Max/Team/Enterprise/Pro/API + Anthropic provider + Sonnet 4.6+ / Opus 4.6+ |
| `dontAsk` | Solo pre-approved tools + read-only Bash | CI |
| `bypassPermissions` | Tutto eccetto protected paths | Container/VM isolated |

CLI: `--permission-mode manual|acceptEdits|plan|auto|dontAsk|bypassPermissions`.

> **`AskUserQuestion` (v2.1.200)**: i dialog non auto-continuano piu' dopo timeout idle — richiedono risposta esplicita. Per le sessioni background che si affidavano all'auto-continue: `/config` per riattivarla o strutturare il task per evitare pause.

<sub>Aggiornato 2026-07-04 via daily what's new. Fonte: [GitHub Releases v2.1.200](https://github.com/anthropics/claude-code/releases/tag/v2.1.200).</sub>

### Protected paths (mai auto-approved)
- Directories: `.git`, `.vscode`, `.idea`, `.husky`, `.claude` (eccetto `.claude/commands`, `.claude/agents`, `.claude/skills`, `.claude/worktrees`)
- Files: `.gitconfig`, `.gitmodules`, `.bashrc`, `.zshrc`, `.profile`, `.ripgreprc`, `.mcp.json`, `.claude.json`

> Fonte: [`/en/permission-modes`](https://code.claude.com/docs/en/permission-modes).

### File con prompt di conferma aggiuntivo in `acceptEdits` (v2.1.160)

Oltre ai protected paths, v2.1.160 introduce un prompt di conferma esplicita prima di scrivere su due categorie di file sensibili, anche quando `acceptEdits` e' attivo:

**File di avvio shell** (eseguiti ad ogni nuova sessione terminale):
- `.zshenv`, `.zlogin`, `.bash_login`
- `~/.config/git/`

**File di configurazione build-tool** (possono concedere accesso all'esecuzione di codice):
- `.npmrc`, `.yarnrc*`, `bunfig.toml`
- `.bazelrc`, `.pre-commit-config.yaml`
- `.devcontainer/`

La differenza rispetto ai protected paths: questi file possono comunque essere modificati, ma richiedono conferma esplicita a prescindere dal permission mode attivo. Rilevante per sessioni CI/headless con `acceptEdits` di default.

<sub>Aggiornato 2026-06-02 via daily what's new. Fonte: [GitHub Releases v2.1.160](https://github.com/anthropics/claude-code/releases/tag/v2.1.160).</sub>

### Blocco (non solo conferma) di `rm` su home/disco/cartelle di sistema (v2.1.330 → v2.1.347)

Da v2.1.330 (20 nov 2026), i comandi `rm` diretti su `/`, sulla home utente o su altre cartelle top-level richiedevano una conferma esplicita in piu' casi rispetto a prima. Da v2.1.347 (14 dic 2026) il controllo diventa un **blocco**, non piu' solo una richiesta di approvazione: su **macOS, Linux e WSL** un check rifiuta sempre `rm` quando cancellerebbe la home dell'utente, l'intero disco o una cartella di sistema di primo livello — anche se il comando arriva da dentro uno script, non solo da una shell invocation diretta. Self-hosted runner e cartelle di config temporanee sono esentati.

Da v2.1.347 c'e' anche una precisazione importante sulle allow rule esistenti: `Bash(rm *)` e pattern simili **non coprono piu'** i comandi eseguiti tramite `xargs` (es. `find . -name "*.tmp" | xargs rm`) — chi si affidava a questa allow rule per pipeline con `xargs` deve aggiungere una regola dedicata.

Si affianca ai [protected paths](#protected-paths-mai-auto-approved) sopra (che coprono file/directory specifici come `.git`, `.env`) come ulteriore livello di protezione contro comandi distruttivi, questa volta a livello di intero filesystem piuttosto che di singolo path.

<sub>Aggiornato 2026-12-15 via daily what's new. Fonte: [GitHub Releases v2.1.347](https://github.com/anthropics/claude-code/releases/tag/v2.1.347).</sub>

> **2026-12-27 (auto-update)**: su **Windows**, da v2.1.358 l'auto mode riconosce anche un `rm` in Git Bash il cui target non e' scritto per esteso (es. `cd out && rm -rf *`, dove il bersaglio dipende dalla `cd` precedente), invece di chiederne sempre conferma o rifiutarlo a prescindere. Fonte: [GitHub Releases v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358). Vedi anche README "What's new today" del giorno.

---

## 4.2 Plan mode

Annunciato giugno 2025 ([@_catwu](https://x.com/_catwu/status/1932857816131547453)), GA su tutti i piani.

### Entrare
- `Shift+Tab` (cycle)
- `/plan [task]`
- `--permission-mode plan`

### Comportamento
- Read-only: Claude esplora, ma non modifica
- Quando il piano e' pronto, dialog con 3 opzioni:
  1. **Yes, implement here** (esce da plan mode)
  2. **No, refine with Ultraplan on Claude Code on the web** (web review piu' profondo, vedi [15](./15-ultraplan-ultrareview.md))
  3. **No, give feedback** (continua a iterare)

### Tip Cat Wu
> "Give Claude Code your full task context upfront: goal, constraints, acceptance criteria in the first turn." — [@_catwu](https://x.com/_catwu/status/2044808536790847693)

### `/model` Opus per plan mode
Da agosto 2025: Opus 4.x per plan + Sonnet per execution. [@_catwu](https://x.com/_catwu/status/1955694117264261609)

---

## 4.3 Auto mode (da v2.1.83, default Pro/Max/Team da 14 ago 2026)

Lanciato w13 (24 mar 2026). Alternativa piu' sicura a `--dangerously-skip-permissions`: un classifier separato decide cosa Claude puo' fare senza chiedere.

### Diventa il permission mode di default (da 14 ago 2026)

Dal **14 agosto 2026**, `auto` sostituisce `manual` come permission mode di partenza per le nuove sessioni su Pro, Max e Team — non serve piu' attivarlo esplicitamente con `--permission-mode auto` o Shift+Tab. Un default impostato manualmente dall'utente resta valido finche' non si accetta il prompt di switch one-time mostrato una tantum; un default gestito a livello organizzativo non viene toccato. Enterprise, API diretta, Bedrock, Vertex AI, Foundry e le sessioni [Claude apps gateway](./17-ide-surface.md) restano opt-in per ora — Anthropic prevede di renderlo default anche li' nelle settimane successive, insieme alla rimozione del sovrapprezzo per l'overhead del classifier.

La decisione si appoggia su dati di un test interno con 1.053 tester paganti: il classifier ha intercettato l'**89%** delle azioni potenzialmente dannose, contro il **13,6%** della sola revisione manuale — Anthropic attribuisce il divario alla "approval fatigue" (il 97% dei prompt di conferma viene approvato per riflesso). La release aggiunge anche uno screening contro prompt injection e regole `hard_deny` personalizzabili per bloccare in modo permanente categorie di azioni (es. tentativi di esfiltrazione dati).

```bash
# tornare a manual dopo il passaggio a default
claude --permission-mode manual
```

<sub>Aggiornato 2026-08-10 via daily what's new. Fonte: [Anthropic blog](https://claude.com/blog/auto-mode-default-in-claude-code) · [@ClaudeDevs](https://x.com/ClaudeDevs/status/2085794862608318627) · [code.claude.com/docs/en/auto-mode-config](https://code.claude.com/docs/en/auto-mode-config).</sub>

### Caratteristiche
- Classifier model review actions (separato dal main model)
- Boundaries dichiarate in conversation rispettate (ma non rules permanenti)
- Block dopo 3 consecutivi / 20 totali → fallback prompts
- Ancora chiede conferma per delete/force-push/reset, non per build/test/edit

### Prerequisiti
- Plan: Max, Team, Enterprise (o API + Anthropic provider)
- Provider cloud: Bedrock, Vertex e Foundry (Opus 4.7 e Opus 4.8) con `CLAUDE_CODE_ENABLE_AUTO_MODE=1`
- Modello: Sonnet 4.6, Opus 4.6, Opus 4.7, Opus 4.8

### Comandi
```bash
claude auto-mode defaults    # vedi regole classifier
claude auto-mode config      # config attuale
```

### Settings
```json
{
  "autoMode": {
    "environment": "trusted",
    "soft_deny": false
  },
  "useAutoModeDuringPlan": true
}
```
Disable: `disableAutoMode: "disable"` in managed settings.

### Da v2.1.111 (16 apr 2026)
- Auto mode disponibile su Opus 4.7 per Max
- `--enable-auto-mode` non piu' richiesto
- `/effort` slider interattivo

### Da v2.1.158 (30 mag 2026)

Auto mode disponibile su **AWS Bedrock**, **Google Vertex AI** e **Azure Foundry** per Opus 4.7 e Opus 4.8. Opt-in:

```bash
export CLAUDE_CODE_ENABLE_AUTO_MODE=1
claude --permission-mode auto
```

Prima di questa release, auto mode richiedeva il provider diretto Anthropic (claude.ai/code, Desktop, CLI via API key). Da v2.1.158 funziona anche su deployment enterprise su cloud provider.

<sub>Aggiornato 2026-05-31 via daily what's new. Fonte: [GitHub Releases v2.1.158](https://github.com/anthropics/claude-code/releases/tag/v2.1.158).</sub>

### Hard deny rules (v2.1.134–136, Week 19)

`settings.autoMode.hard_deny` definisce una lista di azioni bloccate incondizionatamente in auto mode, indipendentemente da eventuali eccezioni "allow" configurate. A differenza di `soft_deny`, le hard deny non possono essere sovrascritte da allow rules.

```json
{
  "autoMode": {
    "hard_deny": ["bash:rm -rf *", "bash:git push --force"]
  }
}
```

Utile per garantire che operazioni distruttive non vengano mai auto-approvate indipendentemente dalla configurazione.

<sub>Aggiornato 2026-05-09 via daily what's new. Fonte: [code.claude.com/docs/en/whats-new/2026-w19](https://code.claude.com/docs/en/whats-new/2026-w19).</sub>

> Fonti: [`/en/auto-mode-config`](https://code.claude.com/docs/en/auto-mode-config), [Auto mode guide claudefa.st](https://claudefa.st/blog/guide/development/auto-mode).

### Blocco comandi distruttivi in auto mode (v2.1.183)

Da v2.1.183 (19 giu 2026), auto mode blocca automaticamente una serie di azioni distruttive quando **non esplicitamente richieste** dall'utente nel prompt corrente:

**Git distruttivo:**
- `git reset --hard`
- `git checkout -- .`
- `git clean -fd`
- `git stash drop`
- `git commit --amend` (quando il commit originale non e' stato creato dall'agente)

**Infra destroy:**
- `terraform destroy`
- `pulumi destroy`
- `cdk destroy`

Il blocco e' contestuale: se il task dichiarato esplicitamente nel turno e' "resetta il repo allo stato pulito", `git reset --hard` viene permesso. Complementa le regole `autoMode.hard_deny` configurabili manualmente (che bloccano incondizionatamente, indipendentemente dal contesto del prompt).

<sub>Aggiornato 2026-06-19 via daily what's new. Fonte: [GitHub Releases v2.1.183](https://github.com/anthropics/claude-code/releases/tag/v2.1.183).</sub>

### `autoMode.classifyAllShell` e denial reasons (v2.1.193)

Da v2.1.193 (25 giu 2026), due aggiunte al sistema auto mode:

**`autoMode.classifyAllShell`**: instrada **tutti** i comandi Bash e PowerShell attraverso il classificatore auto mode, non solo i pattern riconosciuti come arbitrary-code-execution. Utile in ambienti dove si vuole una supervisione piu' granulare su ogni shell invocation.

```json
{
  "autoMode": {
    "classifyAllShell": true
  }
}
```

**Denial reasons trasparenti**: quando auto mode blocca un'azione, la motivazione viene ora scritta in tre posti:
- **Transcript**: riga visibile nella conversazione
- **Toast**: notifica momentanea nell'interfaccia
- **`/permissions` → "Recently denied"**: tab consultabile per capire pattern di blocco nel tempo

Utile per diagnosticare perche' un comando specifico viene fermato e affinare le regole `allow`/`deny` o `hard_deny` di conseguenza.

<sub>Aggiornato 2026-06-26 via daily what's new. Fonte: [GitHub Releases v2.1.193](https://github.com/anthropics/claude-code/releases/tag/v2.1.193).</sub>

### Regola "Containment Escape" (v2.1.257)

Da v2.1.257 (1 set 2026), auto mode aggiunge una regola dedicata al contenimento: fetch di credenziali dal metadata endpoint del cloud provider, tentativi di egress evasion e reach cross-tenant non vengono piu' auto-approvati di default. Il classificatore li blocca a meno che l'ambiente non li dichiari esplicitamente attesi (per esempio un task che richiede legittimamente di leggere il metadata service). Si affianca al Blocco comandi distruttivi (v2.1.183) e a `autoMode.classifyAllShell` (v2.1.193) come ulteriore livello del sistema di contenimento di auto mode.

<sub>Aggiornato 2026-09-02 via daily what's new. Fonte: [GitHub Releases v2.1.257](https://github.com/anthropics/claude-code/releases/tag/v2.1.257).</sub>

---

## 4.3b Code Mode (sperimentale, da v2.1.323) {#code-mode}

Da v2.1.323 (12 nov 2026) Claude puo' smettere di chiamare i tool uno a uno e scrivere invece un pezzo di JavaScript che fa piu' tool call in un colpo solo — Claude Code esegue quel codice nella sessione. E' sperimentale, disattivato di default, e puo' cambiare o essere rimosso in qualsiasi release (feedback via `/feedback`).

**Perche' conviene**: su task con molte tool call collegate — una modifica che si ripete su tanti file, una ricerca i cui risultati vanno filtrati prima di leggerli, piu' comandi indipendenti lanciabili in parallelo — un solo script fa il lavoro di decine di round trip Claude ↔ tool, e Claude legge solo l'output rilevante (l'ultima riga del codice decide cosa tornare).

**Attivazione**:
```bash
CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude
# oppure, persistente, in ~/.claude/settings.json
{ "env": { "CLAUDE_CODE_EXPERIMENTAL_CODE_MODE": "1" } }
```
Richiede confirm alla prima sessione, Claude Opus/Sonnet/Haiku 5.5 o Fable 5.2, un account Claude/Console o un cloud provider (Bedrock, Agent Platform, Foundry — serve v2.1.331+), e un terminale `claude` interattivo (non VS Code, Desktop, cloud session). Una sessione avviata in Code Mode si riprende solo con la variabile ancora a `1`.

**Cosa si vede**: in conversazione compaiono solo i tool call (es. il diff di una `Edit`), non il codice. `Ctrl+O` apre il transcript viewer e mostra la riga **Code** da espandere.

**Permessi**: le regole `allow`/`deny`/`ask` e gli hook `PreToolUse`/`PostToolUse` restano scoped ai singoli tool (`Bash`, nome del tool MCP, ecc.) dentro il codice. In più, in auto mode un classificatore rivede lo script prima dell'esecuzione (non ogni singola call) — non vede valori calcolati a runtime, quindi conviene comunque tenere regole o hook sulle call critiche. Per leggere il codice stesso serve un hook `PreToolUse` sul tool `REPL` (quello che esegue lo script), via `tool_input.code`. Esempio minimo:

```javascript
const files = await $`rg -l "function retryPolicy" src`.text();
await edit(files.trim().split("\n")[0], "maxAttempts: 3", "maxAttempts: 5");
```

**Limitazioni principali**: niente Remote Control, Claude in Chrome, computer use; niente fork in background né spostamento su Desktop; il codice si ferma dopo 10 minuti a meno che non girhi in background (fino a 2 ore, solo in auto/`bypassPermissions`); per usarlo in un subagent aggiungi `REPL` alla sua `tools` list.

<sub>Aggiornato 2026-11-27 via daily what's new. Fonte: [code.claude.com/docs/en/code-mode](https://code.claude.com/docs/en/code-mode) · [GitHub Releases v2.1.323](https://github.com/anthropics/claude-code/releases/tag/v2.1.323) · [v2.1.331](https://github.com/anthropics/claude-code/releases/tag/v2.1.331). Vedi anche [docs/07-hooks.md](./07-hooks.md) per l'hook `PreToolUse`/`PostToolUse` su `REPL` e [docs/19-changelog.md](./19-changelog.md).</sub>

---

## 4.4 Sandbox mode {#sandbox}

OS-level enforcement su Bash e child processes. Filesystem isolation + network isolation. Riduce permission prompt dell'~84% in uso interno Anthropic.

### Piattaforme
- **macOS**: Seatbelt (out of the box)
- **Linux/WSL2**: bubblewrap + socat (`apt-get install bubblewrap socat`). WSL1 NON supportato.
- **Windows nativo**: non supportato (usare WSL2)

### Attivazione
- CLI: `/sandbox` (toggle)
- Settings: `sandbox.mode`, `sandbox.failIfUnavailable: true`

### Modalita'
| Mode | Cosa fa |
|---|---|
| `auto-allow` | Sandboxed cmd auto-approved; cmd non sandboxabili tornano al permission flow normale |
| `regular` | Standard prompt flow con sandbox come protezione extra |

### Filesystem isolation
```json
{
  "sandbox": {
    "filesystem": {
      "allowWrite": ["/Users/me/repo/**"],
      "denyWrite": ["/Users/me/repo/.env"],
      "allowRead": ["/Users/me/configs/**"],
      "denyRead": [],
      "ask": ["~/.ssh/**"]
    }
  }
}
```
Paths merge across scopes (managed > project > user). Da **v2.1.354**, `sandbox.filesystem.ask` aggiunge una terza via tra `allow` e `deny`: i path elencati restano chiusi ai comandi sandboxed finche' non li approvi esplicitamente a un prompt — utile per path sensibili come `~/.ssh` che non vuoi ne' sempre negare ne' sempre concedere.

<sub>Aggiornato 2026-12-23 via daily what's new. Fonte: [GitHub Releases v2.1.354](https://github.com/anthropics/claude-code/releases/tag/v2.1.354) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Vedi anche [docs/19-changelog.md](./19-changelog.md).</sub>

### Network isolation
```json
{
  "sandbox": {
    "network": {
      "allowedDomains": ["api.github.com", "*.npmjs.org"],
      "deniedDomains": ["*.evil.example"],
      "httpProxyPort": 8443,
      "socksProxyPort": 8444
    }
  }
}
```

### Altre opzioni
- `allowUnixSockets`, `allowMachLookup`, `allowLocalBinding`
- `allowUnsandboxedCommands: false` per blockare escape hatch

### Open source runtime
```bash
npx @anthropic-ai/sandbox-runtime <command>
```
Repo: https://github.com/anthropic-experimental/sandbox-runtime

### Aggiornamenti aprile 2026
- v2.1.113-v2.1.117 (17-22 apr): tightening bash sandbox + security checks. Possibili leggermente piu' prompt su edge case.
- v2.1.113: `sandbox.network.deniedDomains` aggiunto

> Fonti: [`/en/sandboxing`](https://code.claude.com/docs/en/sandboxing), [Engineering blog](https://www.anthropic.com/engineering/claude-code-sandboxing).

---

## 4.5 Safe Mode {#safe-mode}

Safe Mode (da v2.1.169) avvia Claude Code con **tutte le customizzazioni disabilitate** per sessioni di troubleshooting isolate.

### Cosa disabilita

| Componente | Disabilitato in safe mode |
|---|---|
| `CLAUDE.md` | Si' (non viene caricato) |
| Plugin | Si' (nessun plugin attivo) |
| Skills | Si' (bundled e custom non disponibili) |
| Hooks | Si' (nessun hook eseguito) |
| MCP servers | Si' (nessun server MCP connesso) |

### Attivazione

```bash
# Flag CLI
claude --safe-mode

# Env var (persistente per la sessione)
CLAUDE_CODE_SAFE_MODE=1 claude
```

Safe Mode non modifica nessun file di configurazione: le customizzazioni restano in place per le sessioni normali. Utile per verificare se un comportamento inatteso e' causato da hook, plugin, skill o CLAUDE.md prima di fare un debug piu' specifico.

<sub>Aggiornato 2026-06-09 via daily what's new. Fonte: [GitHub Releases v2.1.169](https://github.com/anthropics/claude-code/releases/tag/v2.1.169).</sub>

---

## 4.5b Tool `EndConversation` {#end-conversation}

Da v2.1.214, Claude ha accesso a un tool primitivo built-in — **`EndConversation`** — pensato per i casi limite in cui la conversazione stessa e' l'attacco: utenti fortemente abusivi o tentativi di jailbreak ripetuti dopo un rifiuto. Invece di continuare a rispondere o affidarsi solo al giudizio del modello, Claude puo' chiamare esplicitamente il tool per terminare la sessione.

E' complementare, non sostitutivo, agli altri layer di Authority (permission rules, sandbox, hooks): quei layer limitano *cosa* Claude puo' fare sul sistema, `EndConversation` limita *quanto a lungo* Claude resta impegnato in un'interazione dannosa. Disponibile anche via Agent SDK (vedi [16 — Headless / Agent SDK](./16-headless-agent-sdk.md#capabilities)).

<sub>Aggiornato 2026-07-18 via daily what's new. Fonte: [GitHub Releases v2.1.214](https://github.com/anthropics/claude-code/releases/tag/v2.1.214).</sub>

---

## 4.6 Checkpoints e rewind

Claude Code traccia automaticamente edit. **NON** traccia bash file mods (`rm`, `mv`, `cp`).

### Comandi
- `/rewind` (alias `/checkpoint`, `/undo`)
- **Esc Esc**: menu scrollable con prompts della sessione

### Opzioni per ogni messaggio
- **Restore code and conversation**
- **Restore conversation** (mantiene code)
- **Restore code** (mantiene conversation)
- **Summarize from here** (compatta da quel punto in avanti, simile a `/compact` targeted)
- **Never mind**

### Recupero post-`/clear` (da v2.1.191)

Da v2.1.191, `/rewind` recupera anche il context di conversazione azzerato da un `/clear` — in precedenza `/clear` era irreversibile nella sessione corrente. Nel menu Esc Esc i punti precedenti al `/clear` appaiono ora come checkpoint selezionabili come tutti gli altri.

### Persistenza
- Cross-session
- Cleanup default: 30 giorni (`cleanupPeriodDays`)
- Non sostituisce git

> Fonte: [`/en/checkpointing`](https://code.claude.com/docs/en/checkpointing).

<sub>Aggiornato 2026-06-25 via daily what's new. Fonte: [GitHub Releases v2.1.191](https://github.com/anthropics/claude-code/releases/tag/v2.1.191).</sub>

---

## 4.7 Tip operative

1. **Default a `default`**: il prompt ti protegge. Passa a `acceptEdits` solo quando sai cosa stai facendo.
2. **Plan mode prima di refactor grosso**: Shift+Tab e descrivi obiettivo + constraints + acceptance.
3. **Auto mode quando hai task lunghi**: meglio del bypass; il classifier blocca le cose pericolose.
4. **Sandbox e' tuo amico**: il prompt-fatigue si riduce molto. Su macOS funziona out of the box, su Linux installa bubblewrap.
5. **`/rewind` come undo cognitivo**: se Claude prende strada sbagliata, torna indietro e riformula, invece di "correggi". Piu' veloce.
6. **`/fewer-permission-prompts`** scansiona la transcript e crea allowlist read-only mirate.

---

← [03 Slash commands](./03-slash-commands.md) · Successivo → [05 Fast mode + 1M context](./05-fast-mode-1m-context.md)
