# 03 — Slash commands

> 📍 [README](../README.md) → [Fondamenta](../README.md#fondamenta) → **03 Slash commands**
> 🔧 Operational · 🟢 Beginner-friendly

Riferimento completo dei comandi `/` built-in e bundled skills al v2.1.183. Type `/` in sessione per vederli filtrati. Convenzione: **[Skill]** = bundled skill (prompt-based, anche auto-invocabile da Claude); altri = built-in CLI.

## Cosa e' concettualmente

> Gli slash commands sono il **vocabolario condiviso** tra utente e agent. Sono shortcut a workflow ricorrenti: ognuno e' un'intent capture pre-codificato. I bundled skills (`/loop`, `/simplify`, `/batch`, `/debug`) sono skill markdown auto-installate; i built-in (`/plan`, `/compact`, `/effort`) sono comandi nativi del CLI.

**Modello mentale**: come le funzioni built-in di una shell vs gli script in `~/bin`. Stessa cosa, due classi.

**Componente harness IMPACT**: Tool layer (espongono capabilities) + Intent capture (riducono ambiguita' del prompt).

**Per il deep-dive**: [09 — Skills](./09-skills.md) per come scrivere i tuoi.

> **2026-12-22 (auto-update)**: v2.1.354 corregge `/code-review --base <branch>` che spesso revisionava quel branch invece delle tue modifiche (regressione v2.1.349), e `/usage` Stats che mostrava i totali token 2-3 volte troppo alti. Fonte: [GitHub Releases v2.1.354](https://github.com/anthropics/claude-code/releases/tag/v2.1.354). Vedi anche README "What's new today" del giorno.

---

## 3.1 Tabella completa

| Comando | Tipo | Funzione |
|---|---|---|
| `/add-dir <path>` | built-in | Aggiunge working directory file-access |
| `/agents` | built-in | Gestione [subagents](./08-subagents.md) |
| `/autofix-pr [prompt]` | built-in | Spawn web session che watcha la PR e pusha fix su CI failure / review comment (richiede `gh`) |
| `/batch <instruction>` | **Skill** | Refactor large-scale: 5-30 unit, 1 worktree+PR per agente |
| `/branch [name]` (alias `/fork`) | built-in | Copia la conversazione in una nuova **sessione background** (riga separata in `claude agents`), lasciando libero il thread principale — non spawna piu' un subagent in-sessione (quel comportamento e' ora `/subtask`, da v2.1.212) |
| `/btw <question>` | built-in | Side question senza inquinare la conversation |
| `/cd <path>` | built-in | Sposta la sessione in una nuova working directory senza rompere il prompt cache (da v2.1.169) |
| `/chrome` | built-in | Configura Claude in Chrome |
| `/claude-api [migrate\|managed-agents-onboard\|latency-optimize]` | **Skill** | Reference Claude API + tool migration; `latency-optimize` individua dove il codice che chiama la Claude API fa attendere l'utente e testa settaggi piu' rapidi contro il tuo eval (da v2.1.319) |
| `/clear` (alias `/reset`, `/new`) | built-in | Nuova conversation, pregresso resta in `/resume` |
| `/color [color\|default]` | built-in | Colore prompt bar (sync claude.ai con Remote Control) |
| `/compact [instructions]` | built-in | Comprime context |
| `/config [key=value]` (alias `/settings`) | built-in | UI settings; `/config key=value` imposta qualsiasi setting dal prompt senza modificare files (es. `/config thinking=false`) — funziona in interactive, `-p`, Remote Control (da v2.1.181) |
| `/context` | built-in | Visualizza uso context window |
| `/copy [N]` | built-in | Copia ultima risposta (o N-esima); `w` per write to file |
| `/cost` (alias `/usage`, `/stats`) | built-in | Costi e utilizzo |
| `/debug [description]` | **Skill** | Debug logging mid-session |
| `/deep-research <domanda>` | **Skill** | Workflow bundled di ricerca: fan-out di web search da piu' angolazioni, fetch e cross-check delle fonti, voto su ogni claim, report citato con i claim non verificati gia' filtrati (richiede il WebSearch tool). Vedi [24](./24-workflows.md) |
| `/design-sync [pull\|push]` | built-in | Sync bidirezionale tra Claude Code e Claude Design: `pull` importa il design system nel repo (componenti, font, colori) per buildare con i componenti reali; `push` esporta il codice prodotto verso il canvas Claude Design. Richiede accesso a Claude Design (da 19 giu 2026). |
| `/desktop` (alias `/app`) | built-in | Continua su Desktop app (macOS/Windows) |
| `/diff` | built-in | Diff viewer interattivo (uncommitted + per-turn) |
| `/doctor` (alias `/checkup`) | built-in | Diagnostica install + `f` per fix automatico. Da v2.1.205 e' un setup checkup completo: propone skill/MCP/plugin inutilizzati da rimuovere (in base al costo di context), deduplica `CLAUDE.md` locali contro le versioni committate e segnala hook lenti — riporta prima i risultati, chiede conferma prima di modificare |
| `/effort [level\|auto]` | built-in | Imposta effort, slider interattivo, applica subito |
| `/eval-builder [target]` | **Skill** | Beta (piani a pagamento): testa `/code-review` sulle PR passate del repo per misurare se una modifica a `REVIEW.md` migliora davvero la qualita' della review, prima di adottarla (da v2.1.347) |
| `/exit` (alias `/quit`) | built-in | Esci CLI |
| `/export [filename]` | built-in | Esporta conversation come testo |
| `/extra-usage` | built-in | Configura extra usage |
| `/fast [on\|off]` | built-in | Toggle [fast mode](./05-fast-mode-1m-context.md) (Opus 4.6) |
| `/feedback [report]` (alias `/bug`) | built-in | Submit feedback |
| `/fewer-permission-prompts` | **Skill** | Scansiona transcript e crea allowlist read-only |
| `/focus` | built-in | Focus view (solo ultimo prompt + risposta), fullscreen only |
| `/goal [condition]` | built-in | Imposta/verifica/azzera una condizione di completamento; Claude lavora su piu' turni fino al raggiungimento, con overlay live tempo/turni/token. Funziona in modalita' interattiva, `-p` e Remote Control (da v2.1.139). Vedi [25](./25-goal.md) |
| `/heapdump` | built-in | Heap snapshot per troubleshooting memoria |
| `/help` | built-in | Help comandi |
| `/hooks` | built-in | View hook configurations (read-only browser) |
| `/ide` | built-in | Manage integrazioni IDE |
| `/init` | built-in | Genera CLAUDE.md (con `CLAUDE_CODE_NEW_INIT=1` flow interattivo multi-fase) |
| `/insights` | built-in | Report analytics sessioni |
| `/install-github-app` | built-in | Setup GitHub Actions |
| `/install-slack-app` | built-in | Setup Slack OAuth |
| `/keybindings` | built-in | Apre/crea config keybindings |
| `/login` / `/logout` | built-in | Auth |
| `/loop [interval] [prompt]` (alias `/proactive`) | **Skill** | Re-run prompt: con interval (cron), senza interval (Claude self-paces), senza prompt (maintenance prompt o `loop.md`). Vedi [14](./14-loop-monitor.md) |
| `/mcp` | built-in | Manage MCP server + OAuth |
| `/memory` | built-in | Edita CLAUDE.md, toggle auto-memory |
| `/mobile` (alias `/ios`, `/android`) | built-in | QR code app mobile |
| `/model [model]` | built-in | Cambia modello, slider effort |
| `/passes` | built-in | Free week to friends (se eligible) |
| `/permissions` (alias `/allowed-tools`) | built-in | Manage allow/ask/deny rules |
| `/plan [description]` | built-in | Entra in plan mode (con task opzionale) |
| `/plugin` | built-in | Gestione [plugins](./11-plugins-marketplace.md); `/plugin list [--enabled\|--disabled]` elenca plugin installati filtrando per stato (da v2.1.163) |
| `/powerup` | built-in | Lessons interattive con demo animati |
| `/privacy-settings` | built-in | Privacy (Pro/Max only) |
| `/recap` | built-in | One-line summary on demand |
| `/release-notes` | built-in | Changelog interattivo |
| `/reload-plugins` | built-in | Reload plugins live (no restart) |
| `/reload-skills` | built-in | Ricarica le directory skill nella sessione corrente senza riavvio (da v2.1.152) |
| `/remote-control` (alias `/rc`) | built-in | Espone sessione a [Remote Control](./17-ide-surface.md#remote-control) |
| `/remote-env` | built-in | Configura env remote per `--remote` |
| `/rename [name]` | built-in | Rinomina sessione |
| `/resume [session\|PR-URL]` (alias `/continue`) | built-in | Riprende sessione per ID/nome; accetta URL di PR (GitHub, GitHub Enterprise, GitLab, Bitbucket) per trovare la sessione che ha creato quella PR (da v2.1.122). Da v2.1.144 include anche le sessioni background avviate via `claude --bg` o Agent View (mostrate con tag `bg` nella lista). Da v2.1.212 apre un picker delle sessioni passate, incluse quelle cancellate |
| `/review [PR]` | built-in | Da v2.1.223 e' tornato ad essere **alias di `/code-review`**: `/review` revisiona il diff corrente o una PR (`/code-review <level> <pr#>`), `/code-review ultra` per la deep review cloud. Senza effort level riusa l'ultimo digitato. Inverte la scelta v2.1.202 (single-pass separato) |
| `/rewind` (alias `/checkpoint`, `/undo`) | built-in | Checkpoint rewind; da v2.1.191 recupera anche il context azzerato da `/clear` |
| `/sandbox` | built-in | Toggle [sandbox mode](./04-modalita-permessi.md#sandbox) |
| `/schedule [description]` (alias `/routines`) | built-in | Gestione [routines](./13-routines-cloud.md) |
| `/scroll-speed [speed]` | built-in | Regola velocita' scroll rotella mouse con anteprima live (da v2.1.139) |
| `/security-review` | built-in | Analizza diff per security issues |
| `/setup-bedrock` / `/setup-vertex` | built-in | Wizard provider |
| `/skill-doctor` | built-in | Individua le skill caricate ma mai invocate nella sessione e il loro costo di context, per ripulire il setup (da v2.1.261) |
| `/code-review [focus] [effort] [--comment\|--fix\|--stack]` | **Skill** | 3 review agent paralleli; `effort` opzionale (es. `high`); `--comment` pubblica i risultati come commenti inline sulla PR GitHub corrente; `--fix` applica automaticamente i suggerimenti al working tree. (da v2.1.146; `--comment` v2.1.147; `--fix` da v2.1.152). Da v2.1.215 non piu' auto-invocata a fine task: va lanciata esplicitamente (idem per la skill `/verify`, vedi [09 Skills](./09-skills.md#invocazione-manuale-per-verify-e-code-review-da-v2115)). **Da v2.1.328**: sulla maggior parte dei modelli riporta solo bug di correttezza (e violazioni di `CLAUDE.md`); i suggerimenti di cleanup/reuse/semplificazione sono passati a `/simplify`, che non e' piu' un semplice alias di `--fix`. Per capire se una modifica a `REVIEW.md` migliora davvero i risultati, testala con `/eval-builder` prima di adottarla. **Da v2.1.352**: `--stack` revisiona il branch corrente insieme a tutti quelli su cui e' stacked (Graphite, git-town) in un solo run, con i finding raggruppati per branch; con `--comment` ogni finding va sulla PR del branch a cui appartiene |
| `/skills` | built-in | Lista skills, `t` per sort by token |
| `/simplify [focus] [effort]` | **Skill** | Review del diff per reuse, semplificazione, efficienza e cleanup di altitudine, poi applica i fix. Solo qualita': non caccia bug, per quello usa `/code-review`. Fino a v2.1.327 era un semplice alias di `/code-review --fix`; da v2.1.328 e' un comando distinto con questo scope ristretto |
| `/status` | built-in | Settings → Status (version, model, account) |
| `/statusline` | built-in | Configura status line |
| `/stickers` | built-in | Order stickers |
| `/subtask <instruction>` | built-in | Spawna un subagent dentro la sessione corrente (comportamento ex `/fork`, da v2.1.212) — vedi [08 Subagents](./08-subagents.md#85-forking-di-sessione) |
| `/tasks` (alias `/bashes`) | built-in | Background tasks (incluse cron, ultraplan, ultrareview); da v2.1.329 elenca anche gli scheduled task cloud, i wakeup di `/loop` e i fork — vedi [13](./13-routines-cloud.md), [14](./14-loop-monitor.md) |
| `/team-onboarding` | built-in | Genera onboarding guide da usage history |
| `/teleport` (alias `/tp`) | built-in | Pull web session nel terminale |
| `/terminal-setup` | built-in | Keybindings shell (VS Code/Cursor/Windsurf/Alacritty/Zed) |
| `/theme` | built-in | Color theme + custom themes da `~/.claude/themes/` |
| `/tui [default\|fullscreen]` | built-in | Renderer TUI (fullscreen flicker-free da v2.1.110) |
| `/ultrareview [PR]` | built-in | [Multi-agent cloud code review](./15-ultraplan-ultrareview.md) (3 free runs Pro/Max → 5 mag 2026) |
| `/upgrade` | built-in | Upgrade plan |
| `/usage` | built-in | Cost + plan usage + activity |
| `/voice [hold\|tap\|off]` | built-in | Voice dictation (Claude.ai account) |
| `/web-setup` | built-in | Connect GitHub a Claude Code on the web |
| `/workflows [description]` | built-in | Lista e gestisce i dynamic workflow run; crea ed esegue un workflow dinamico che orchestra decine/centinaia di agenti background; descrivi il task, Claude genera e lancia il workflow (da v2.1.154). Vedi [24](./24-workflows.md) |

> Fonte: [`/en/commands`](https://code.claude.com/docs/en/commands).

<sub>Aggiornato 2026-06-19 via daily what's new. Fonte: [GitHub Releases v2.1.183](https://github.com/anthropics/claude-code/releases/tag/v2.1.183) · [@ClaudeDevs](https://x.com/ClaudeDevs/status/2067391951725629941).</sub>
<sub>Aggiornato 2026-07-08 via daily what's new. Fonte: [GitHub Releases v2.1.202](https://github.com/anthropics/claude-code/releases/tag/v2.1.202).</sub>
<sub>Aggiornato 2026-07-12 via daily what's new. Fonte: [GitHub Releases v2.1.205](https://github.com/anthropics/claude-code/releases/tag/v2.1.205).</sub>
<sub>Aggiornato 2026-07-18 via daily what's new. Fonte: [GitHub Releases v2.1.212](https://github.com/anthropics/claude-code/releases/tag/v2.1.212).</sub>
<sub>Aggiornato 2026-07-19 via daily what's new. Fonte: [GitHub Releases v2.1.215](https://github.com/anthropics/claude-code/releases/tag/v2.1.215).</sub>
<sub>Aggiornato 2026-08-06 via daily what's new. Fonte: [GitHub Releases v2.1.222](https://github.com/anthropics/claude-code/releases/tag/v2.1.222) · [v2.1.223](https://github.com/anthropics/claude-code/releases/tag/v2.1.223).</sub>
<sub>Aggiornato 2026-11-07 via daily what's new. Fonte: [GitHub Releases v2.1.319](https://github.com/anthropics/claude-code/releases/tag/v2.1.319).</sub>
<sub>Aggiornato 2026-11-27 via daily what's new. Fonte: [GitHub Releases v2.1.328](https://github.com/anthropics/claude-code/releases/tag/v2.1.328) · [v2.1.329](https://github.com/anthropics/claude-code/releases/tag/v2.1.329). `/code-review`/`/simplify` split e riga `/tasks` aggiornata su scheduled task/loop wakeup/fork.</sub>

---

## 3.2 Comandi rimossi / migrati

| Comando | Stato | Sostituto |
|---|---|---|
| `/vim` | rimosso v2.1.92 | `/config` → Editor mode (Vim ora con visual mode `v`/`V` da v2.1.118) |
| `/pr-comments` | rimosso v2.1.91 | Chiedere a Claude direttamente sui commenti PR |
| `/ultraplan` | **rimosso v2.1.222** | Nessun sostituto diretto — planning in cloud non piu' disponibile come comando dedicato; usare `/plan` locale o `/schedule` per routine cloud. Vedi [15.1](./15-ultraplan-ultrareview.md#151-ultraplan-rimosso-da-v21222) |

---

## 3.3 MCP prompts come comandi

I server MCP possono esporre prompts che diventano automaticamente comandi:

```
/mcp__<server>__<prompt>
```

Discovery dinamica: `/mcp` mostra prompts disponibili per ogni server connesso.

---

## 3.4 Skills custom come comandi

Qualsiasi skill che metti in `.claude/skills/<name>/SKILL.md` diventa `/<name>`.
Stesso per `.claude/commands/<name>.md` (legacy, ancora supportato).

I plugin namespace i loro comandi: `/<plugin>:<name>`.

### Invocazione multipla (stacked, da v2.1.199)

Piu' skill possono essere impilate sulla stessa riga come prefissi (fino a 5); il runtime le carica tutte prima di passare il prompt rimanente a Claude:

    /skill-a /skill-b testo del prompt

Utile per combinare skill senza modificare il frontmatter. Vedi [09 Skills § Invocazione in cascata](./09-skills.md).

<sub>Aggiornato 2026-07-03 via daily what's new. Fonte: [GitHub Releases v2.1.199](https://github.com/anthropics/claude-code/releases/tag/v2.1.199).</sub>

---

## 3.5 Fonti / annunci

- `/loop` self-pacing: [@noahzweben](https://x.com/noahzweben/status/2042670949003153647)
- `/ultraplan`: [@trq212](https://x.com/trq212/status/2042671370186973589)
- `/ultrareview`: [@ClaudeDevs](https://x.com/ClaudeDevs/status/2046999435239133246), [@claudeai](https://x.com/claudeai/status/2044785266590622185)
- Routines / `/schedule`: [@claudeai](https://x.com/claudeai/status/2044095086460309790)
- Remote Control: [@_catwu](https://x.com/_catwu/status/2026421789476401182)
- `/simplify` e `/batch`: [@bcherny](https://x.com/bcherny/status/2027534984534544489)
- `/loop` + `/schedule` (tip Boris): [@bcherny](https://x.com/bcherny/status/2038454341884154269)

---

← [02 CLI](./02-cli-installazione.md) · Successivo → [04 Modalita' permessi](./04-modalita-permessi.md)
