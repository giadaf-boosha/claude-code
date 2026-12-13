# 19 — Changelog completo Claude Code (feb 2025 → nov 2026)

> 📍 [README](../README.md) → [Riferimenti](../README.md#riferimenti) → **19 Changelog**
> 📚 Riferimento · 🟢 Beginner-friendly

Cronologia completa di Claude Code dalla research preview (24 febbraio 2025, v0.2.0) all'ultima versione (25 novembre 2026, v2.1.332). 7 fasi storiche + tabella versione per versione + post-mortem aprile 2026.

## Cosa e' concettualmente

> Il changelog non e' solo elenco di feature: e' la **traiettoria evolutiva dell'harness**. Si vede come Claude Code sia partito come CLI agentic (research preview), abbia aggiunto Plan mode (Planning), poi Hooks (Authority), poi Sub-agents (Orchestration), poi Skills (Memory eseguibile), poi Routines (Control flow cloud). Ogni release amplifica un componente IMPACT.

**Modello mentale**: come la storia di Linux — ogni patch aggiunge un pezzo del sistema operativo. Qui ogni release aggiunge un pezzo dell'agent harness.

**Componente harness IMPACT**: traccia evolutiva di tutti i pilastri.

**Per il deep-dive**: [00 — Harness overview](./00-harness-overview.md) per leggere il changelog in chiave IMPACT.

> Fonti master: [GitHub CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md), [`/en/changelog`](https://code.claude.com/docs/en/changelog), [`/en/whats-new`](https://code.claude.com/docs/en/whats-new), [Anthropic news](https://www.anthropic.com/news), [Help Center release notes](https://support.claude.com/en/articles/12138966-release-notes), [GitHub Releases](https://github.com/anthropics/claude-code/releases).

---

## 19.1 Fase 1 — Research preview (feb 2025 → mag 2025)

**Timeline**: 24 feb 2025 (v0.2.0) → 21 mag 2025 (v0.2.125, ultima preview).

### Versioni rilasciate (selezione, ~125 patch nella serie 0.2.x)

| Data | Versione | Highlight |
|---|---|---|
| 24 feb 2025 | v0.2.0 | **Lancio research preview**. CLI agentic con file editing, codebase scan, esecuzione bash. Annunciato col blog "Introducing Claude 3.7 Sonnet". |
| 8 mar 2025 | v0.2.34 | Vim mode, custom slash commands |
| 14 mar 2025 | v0.2.44 | Deep Reasoning / extended thinking mode |
| 15 mar 2025 | v0.2.47 | Auto-compaction conversazioni |
| 25 mar 2025 | v0.2.54 | Memory persistente con prefisso `#`, MCP SSE |
| 20 apr 2025 | v0.2.75 | Concurrent queries, drag-drop immagini, @-mentions |
| 25 apr 2025 | v0.2.82 | `--disallowedTools`, tool rinominati |
| 1 mag 2025 | v0.2.93 | Sessioni: `--continue` e `--resume` |
| 14 mag 2025 | v0.2.102 | Thinking mode migliorato |
| 16 mag 2025 | v0.2.105 | Web search via fetch tool, comando `/status` |
| 18 mag 2025 | v0.2.108 | Real-Time Steering durante thinking |
| 20 mag 2025 | v0.2.117 | JSON output annidato; rinomina `DEBUG=true` → `ANTHROPIC_LOG` |
| 21 mag 2025 | v0.2.125 | Bedrock ARN format. Ultima patch preview |

### Feature flagship della fase
- **Agentic CLI in terminale**: lettura/scrittura file, ricerca codice, esecuzione bash, git commit/push
- **Memory `#` prefix** + `CLAUDE.md` per istruzioni persistenti progetto
- **MCP SSE + thinking mode**: prima integrazione MCP e ragionamento esteso
- **Auto-compaction**: conversazioni "infinite" senza esaurire context

### Link
- Annuncio launch: https://www.anthropic.com/news/claude-3-7-sonnet
- Anniversario primo anno: [@swyx](https://x.com/swyx/status/2026462001933988094) — "Feb 24 2025 was the launch"

---

## 19.2 Fase 2 — GA + sub-agents (giu 2025 → ago 2025)

**Timeline**: 22 mag 2025 (v1.0.0 GA) → fine ago 2025 (v1.0.70+).

### Versioni rilasciate (selezione)

| Data | Versione | Highlight |
|---|---|---|
| 22 mag 2025 | **v1.0.0** | **GA release** — graduated from preview. Disponibile con piani Pro/Max |
| 4 giu 2025 | v1.0.10 | Markdown table rendering |
| 9 giu 2025 | v1.0.17 | `--add-dir` per multi-directory |
| 11 giu 2025 | v1.0.23 | Pacchetto npm ufficiale `@anthropic-ai/claude-code` |
| 11 giu 2025 | — | **Lancio Plan mode** (annuncio Cat Wu su X) |
| 18 giu 2025 | v1.0.27 | SSE Support + OAuth 2.0 per MCP |
| 25 giu 2025 | v1.0.24 | `/mcp` formatting |
| 30 giu 2025 | v1.0.38 | **Sistema Hooks** introdotto |
| 3 lug 2025 | v1.0.44 | `/export` transcript |
| 7 lug 2025 | v1.0.48 | `PreCompact` hook |
| 8 lug 2025 | v1.0.51 | **Native Windows** (no WSL), Bedrock support |
| 16 lug 2025 | v1.0.54 | `UserPromptSubmit` hook, OAuth Windows |
| 18 lug 2025 | v1.0.56 | Shift+Tab mode switching su Windows |
| 20 lug 2025 | v1.0.58 | Lettura PDF |
| 23 lug 2025 | v1.0.60 | **Sub-agents**: "create custom subagents for specialized tasks" |
| 26 lug 2025 | v1.0.62 | @-mention agenti custom |
| 30 lug 2025 | v1.0.64 | Modello custom per agente |
| 4 ago 2025 | v1.0.68 | Upgrade Opus 4.1 |
| 6 ago 2025 | v1.0.70 | @-mentions in slash commands |
| ago 2025 | — | `/model` Opus per Plan mode (Opus 4.1 plan, Sonnet 4 lavoro) |

### Feature flagship della fase
- **Plan mode** (giu 2025): review del piano prima di eseguire — [@_catwu](https://x.com/_catwu/status/1932857816131547453), GA: [@_catwu](https://x.com/_catwu/status/1932857819151413734)
- **Hooks system** (lug 2025): `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `PreCompact`
- **Sub-agents** (23 lug 2025, v1.0.60): agenti specializzati con frontmatter, tool/model custom
- **Native Windows + Bedrock**: deployment enterprise
- **`/model` Opus per plan**: [@_catwu](https://x.com/_catwu/status/1955694117264261609)

### Link
- npm package: https://www.npmjs.com/package/@anthropic-ai/claude-code
- Plan mode deep dive: https://lucumr.pocoo.org/2025/12/17/what-is-plan-mode/

---

## 19.3 Fase 3 — Claude Code 2.0 (set 2025 → nov 2025)

**Timeline**: 29 set 2025 (Sonnet 4.5 + Code 2.0) → 14 nov 2025 (Opus 4.5 + Desktop App, v2.0.51).

### Versioni rilasciate (selezione)

| Data | Versione | Highlight |
|---|---|---|
| 29 set 2025 | **v2.0.0** | **Claude Code 2.0 + Sonnet 4.5**. Checkpoints, VS Code extension nativa, parallel agents, hook expansion |
| ott 2025 | v2.0.x | **Claude Code on the Web** launch (claude.ai/code) |
| nov 2025 | v2.0.4x | **Code Review beta** (Team/Enterprise) |
| 14 nov 2025 | **v2.0.51** | **Opus 4.5 lancio + Claude Desktop App** |
| 20 nov 2025 | v2.0.55 | DNS proxy fix, fuzzy matching |
| 22 nov 2025 | v2.0.56 | Terminal progress bar, secondary VS Code sidebar |
| 24 nov 2025 | v2.0.57 | Plan Feedback, VS Code streaming |
| 26 nov 2025 | v2.0.58 | Pro users access Opus 4.5 |
| 28 nov 2025 | v2.0.59 | `--agent` flag e `agent` setting |

### Feature flagship della fase
- **Checkpoints + rewind** (Esc Esc o `/rewind`): salva stato pre-modifica
- **VS Code extension** GA: sidebar nativa con inline diff, sync real-time. Annuncio @claudeai (RT [@_catwu](https://x.com/claudeai/status/2013704053226717347))
- **Parallel agents + Subagent maturation**
- **Claude Code on the Web** (ott 2025) — [@_catwu](https://x.com/_catwu/status/1980338889958257106)
- **Code Review beta** (nov 2025): team di agenti scansiona PR per bug — [@claudeai](https://x.com/claudeai/status/1998109172634902629)
- **Desktop App** (14 nov 2025): app nativa macOS/Windows

### Storico — Annuncio Claude Code 2.0 + Sonnet 4.5 (29 set 2025)

> Anthropic annuncia Sonnet 4.5 come "the best coding model in the world", con guadagni sostanziali su reasoning e math. Drop-in replacement per Sonnet 4 allo stesso prezzo (cit. Alex Albert).

**Benchmark riportati al lancio** (selezione):

| Benchmark | Sonnet 4.5 | Opus 4.1 | Sonnet 4 | GPT-5 |
|---|---|---|---|---|
| Agentic coding (self-hosted) | 82.0% | 79.4% | 77.2% | 72.8% |
| Agentic reasoning (coding) | 80.2% | 46.5% | 34.4% | 43.8% |
| Computer use (OSWorld) | 96.0% | 71.5% | 49.6% | 96.7% |
| High school math (competition) | 100% | 78.0% | 70.5% | 99.6% |
| Financial analysis (Finance Agent) | 55.3% | 50.9% | 44.6% | 40.9% |

**Novita' lanciate insieme a CC 2.0**:
- **`/rewind`**: rollback instantaneo dei cambi codice — citazione Ian Nuttall ("Model messes up? No biggie, just rewind it back")
- **Checkpoints**: snapshot automatico pre-edit
- **VS Code extension nativa**: sidebar con inline diff
- **Context editing** + 1M context API (Cognition/Devin team consigliava di capparlo a 200K per evitare "anxiety-driven shortcuts")
- **Parallel agents + subagent maturation**

> Nota: Sonnet 4.5 e Opus 4.1 sono superati da Sonnet 4.6 / Opus 4.6 / Opus 4.7 (apr 2026). I benchmark sopra sono storici al 29 set 2025. Per i modelli correnti vedi [05 — Fast mode + 1M context](./05-fast-mode-1m-context.md).

### Link
- Sonnet 4.5: https://www.anthropic.com/news/claude-sonnet-4-5
- "Enabling Claude Code to work more autonomously": https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously
- Opus 4.5: https://www.anthropic.com/news/claude-opus-4-5
- Code 2.0 deep dive: https://smartscope.blog/en/generative-ai/claude/claude-code-2-0-release/

---

## 19.4 Fase 4 — 2.1 + Cowork + Web (dic 2025 → gen 2026)

**Timeline**: 3 dic 2025 (background agents, v2.0.60) → fine gen 2026 (v2.1.30+).

### Versioni rilasciate (selezione)

| Data | Versione | Highlight |
|---|---|---|
| 3 dic 2025 | v2.0.60 | **Background agents**, `/mcp enable` toggle |
| 5 dic 2025 | v2.0.62 | `attribution` setting per commit |
| 7 dic 2025 | v2.0.64 | Auto-compacting istantaneo, `/stats` |
| 9 dic 2025 | v2.0.65 | Quick model switch `alt+p`, `CLAUDE_CODE_SHELL` |
| 11 dic 2025 | v2.0.67 | Prompt suggestions, thinking di default |
| dic 2025 | **v2.1.0** | **Claude Code 2.1** (annuncio Boris Cherny). **Cowork** in Claude Desktop. **Claude Code for Slack** |
| gen 2026 | v2.1.17 | Session forking |
| 19 gen 2026 | v2.1.19 | **Skills** (`SKILL.md` in `.claude/skills/`) |
| 25 gen 2026 | v2.1.25 | Arrow-key history, sandbox improvements |
| 26 gen 2026 | v2.1.29 | TeammateTool feature-flagged scoperto in binary |

### Feature flagship della fase
- **Cowork** (dic 2025): Claude Code agentico nella Claude Desktop app, runs in VM isolata, accesso file locali e MCP — [@claudeai](https://x.com/claudeai/status/2010805682434666759)
- **Background agents + named sessions**: agenti che girano off-thread
- **Claude Code for Slack**: tag `@claude-code` in qualsiasi thread
- **Skills system** (gen 2026, v2.1.19): `.claude/skills/*/SKILL.md` per conoscenza domain-specific
- **Session forking + .claude/rules/**

### Link
- Boris Cherny annuncio 2.1: [@bcherny](https://x.com/bcherny/status/2009072293826453669)
- Cowork roadmap CC: [@swyx](https://x.com/swyx/status/2016258918297829719) — "CC started as humble CLI side project; today forms basis for Claude Cowork"
- Q1 2026 roundup: https://www.mindstudio.ai/blog/claude-code-q1-2026-update-roundup

---

## 19.5 Fase 5 — Opus 4.6 + Fast mode + Security (feb 2026)

**Timeline**: 5 feb 2026 (v2.1.32, Opus 4.6) → 28 feb 2026 (v2.1.37+).

### Versioni rilasciate

| Data | Versione | Highlight |
|---|---|---|
| 5 feb 2026 | v2.1.32 | **Claude Opus 4.6 + Agent Teams preview** (sperimentale, dietro flag `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS`) |
| 7 feb 2026 | v2.1.36 | **Fast mode** Opus 4.6 (1M context) |
| feb 2026 | — | **Claude Code Security** annunciato |
| feb 2026 | v2.1.37 | Hardening pre-versioni 2.1.4x |
| 19 feb 2026 | v2.1.39 | 5 CLI + 1 prompt change ([ClaudeCodeLog](https://x.com/ClaudeCodeLog/status/2021362954864648607)) |
| feb 2026 | — | **Sonnet 4.6** in CC + free tier upgraded a Sonnet 4.6 — [@claudeai](https://x.com/claudeai/status/2023817132581208353), [@claudeai](https://x.com/claudeai/status/2023817147303292948) |
| feb 2026 | — | **Built-in git worktree support** (`claude --worktree`) — [@bcherny](https://x.com/bcherny/status/2025007393290272904) |

### Feature flagship della fase
- **Opus 4.6**: salto qualita' coding/reasoning — annuncio: https://www.anthropic.com/news/claude-opus-4-6
- **Agent Teams** (sperimentale): team lead + teammate agents indipendenti, mailbox peer-to-peer, shared task list — [@bcherny](https://x.com/bcherny/status/2019472394696683904)
- **Fast mode** Opus 4.6 (2.5x latenza ridotta) — [@claudeai](https://x.com/claudeai/status/2020207322124132504), [@bcherny](https://x.com/bcherny/status/2020223254297031110)
- **Claude Code Security**: scansione vulnerabilita' integrata — [@claudeai](https://x.com/claudeai/status/2024907535145468326)
- **Sonnet 4.6 1M context** in beta
- **Async hooks** (`async: true`) — [@bcherny](https://x.com/bcherny/status/2015524460481388760)
- **Built-in worktree CLI** + subagent worktree per migrazioni cross-modulo
- **Hackathon Opus 4.6 ($100K)** — [@claudeai](https://x.com/claudeai/status/2019833113418035237)

### Link
- Opus 4.6: https://www.anthropic.com/news/claude-opus-4-6
- Q1 2026 guide: https://aimaker.substack.com/p/anthropic-claude-updates-q1-2026-guide

---

## 19.6 Fase 6 — Remote + Code Review GA + Routines precursor (mar 2026, fino al 22)

**Timeline**: 1 mar 2026 (v2.1.38) → 22 mar 2026 (v2.1.82).

### Versioni rilasciate

| Data | Versione | Highlight |
|---|---|---|
| 1–2 mar 2026 | v2.1.38–40 | Git worktrees, MCP enhancements |
| 3–4 mar 2026 | v2.1.41–43 | Plugin tools `PluginCall`, agent access rules |
| 5 mar 2026 | v2.1.44 | Ultra-thinking mode (`ultratlk`), `/sandbox` |
| 6–7 mar 2026 | v2.1.45–46 | Tool `SendMessage`, `/mcp` upgrade |
| 8–9 mar 2026 | v2.1.47–48 | Quick-fix commands, `PreCompact` hook |
| 10–11 mar 2026 | v2.1.49–50 | Task management tools, deferred loading |
| 17 mar 2026 | v2.1.76 | MCP elicitation, comando `/effort` |
| 18 mar 2026 | v2.1.77 | Output 64K token, `/copy N` |
| 19 mar 2026 | v2.1.78 | PowerShell tool preview, `StopFailure` hook |
| 20 mar 2026 | v2.1.79 | **VS Code Remote Control** + memory tightening (system prompt) — [ClaudeCodeLog](https://x.com/ClaudeCodeLog/status/2034402575634612594) |
| 21 mar 2026 | v2.1.80 | Rate limits in statusline, `--channels`. Memory tightening 2 — [ClaudeCodeLog](https://x.com/ClaudeCodeLog/status/2034759402796818648) |
| 22 mar 2026 | v2.1.81–82 | `--bare` flag, channel servers |

### Feature flagship della fase
- **Remote Control GA-track**: connetti sessione locale da claude.ai/code, app iOS, app Android — [@noahzweben](https://x.com/noahzweben/status/2026371260805271615), [@_catwu](https://x.com/_catwu/status/2026421789476401182). Pro rollout: [@noahzweben](https://x.com/i/status/2027460961884639663)
- **Code Review GA** (research preview Team/Enterprise): https://claude.com/blog/code-review — [@bcherny](https://x.com/bcherny/status/2031089411820228645), [@claudeai](https://x.com/claudeai/status/2031088171262554195)
- **Computer use Desktop**: Claude apre app, click UI — [@claudeai](https://x.com/claudeai/status/2036195789601374705)
- **Computer use Windows** — [@claudeai](https://x.com/claudeai/status/2039836891508261106)
- **Cowork scheduled tasks** — [@claudeai](https://x.com/claudeai/status/2026720870631354429)
- **Cowork Projects** — [@claudeai](https://x.com/claudeai/status/2035025492617961704)
- **Routines precursor**: cron-like scheduling primi prototipi — [@noahzweben](https://x.com/noahzweben/status/2035122989533163971)
- **Cloud Auto-Fix PR** — [@noahzweben](https://x.com/noahzweben/status/2037219115002405076)
- **PowerShell native tool** (Windows preview)
- **`/btw` side-chain** — [@trq212](https://x.com/trq212/status/2031506296697131352)
- **`/simplify` e `/batch`** — [@bcherny](https://x.com/bcherny/status/2027534984534544489)
- **Ultra-thinking** + `/effort` + 64K output tokens
- **Hidden features thread** — [@bcherny](https://x.com/bcherny/status/2038454336355999749)
- **Code with Claude conf** SF/London/Tokyo — [@claudeai](https://x.com/claudeai/status/2034308517964956051)

### Link
- Code Review blog: https://claude.com/blog/code-review
- Remote Control: https://claudefa.st/blog/guide/development/remote-control-guide
- Routines precursor coverage: https://venturebeat.com/orchestration/anthropic-just-released-a-mobile-version-of-claude-code-called-remote
- Builder.io March recap: https://www.builder.io/blog/claude-code-updates

---

## 19.7 Fase 7 — Auto mode + Ultraplan/Ultrareview + Routines GA (24 mar → apr 2026)

**Timeline**: 24 mar 2026 (v2.1.83) → 23 apr 2026 (v2.1.119+).

### Week 13 (March 23–27, 2026, v2.1.83–v2.1.85)

**Lancio Auto mode** (research preview): classifier model gestisce permission prompts; safe actions auto, risky bloccate.

- Computer use in Desktop app
- PR auto-fix on Web
- Transcript search con `/`
- Native PowerShell tool per Windows
- Conditional `if` hooks

> https://code.claude.com/docs/en/whats-new/2026-w13

### Week 14 (March 30 – April 3, 2026, v2.1.86–v2.1.91)

**Lancio Computer use in CLI** (research preview).
**Lancio `/ultrareview`** (v2.1.86).

- `/powerup` interactive lessons
- Flicker-free alt-screen rendering
- Per-tool MCP result-size override fino 500K
- Plugin executables in Bash $PATH
- `/pr-comments` rimosso (v2.1.91)

> https://code.claude.com/docs/en/whats-new/2026-w14

### Week 15 (April 6–10, 2026, v2.1.92–v2.1.101)

**Lancio Ultraplan** (early preview, v2.1.91+).

- `/loop` self-paces senza interval
- **Monitor tool** stream background events (v2.1.98) — [@noahzweben](https://x.com/noahzweben/status/2042332268450963774), [@alistaiir](https://x.com/alistaiir/status/2042345049980362819)
- `/team-onboarding` packages setup as replayable guide
- `/autofix-pr` PR auto-fix dal terminale
- Auto-creazione cloud env per ultraplan first run (v2.1.101)
- `/vim` rimosso (v2.1.92), Vim mode via `/config`
- POSIX `which` fallback security fix

> https://code.claude.com/docs/en/whats-new/2026-w15

### Week 16 (April 13–17, 2026, v2.1.102–v2.1.110)

**Lancio Routines** GA in research preview (14 apr 2026) — [@claudeai](https://x.com/claudeai/status/2044095086460309790), [blog](https://claude.com/blog/introducing-routines-in-claude-code).

- Desktop redesign multi-session — [@claudeai](https://x.com/claudeai/status/2044131493966909862)
- `/ultrareview + auto mode esteso a Max` — [@claudeai](https://x.com/claudeai/status/2044785266590622185)
- `EnterWorktree` `path` param
- **`PreCompact` hook** support (v2.1.106)
- **Plugin background monitor support** (`monitors` manifest)
- `/proactive` alias `/loop`
- **Skill description 250 → 1,536 chars cap**
- `WebFetch` strip CSS-heavy pages
- Token counts ≥1M display "1.5m"
- `/tui` fullscreen flicker-free (v2.1.110)
- **Push notification tool Remote Control**
- SDK `TRACEPARENT`/`TRACESTATE` distributed trace

### Week 16+ (April 16–23, 2026, v2.1.111–v2.1.119)

**Opus 4.7 + xhigh effort** (v2.1.111, 16 apr 2026) — [@bcherny](https://x.com/bcherny/status/2044802532388774313), [@bcherny](https://x.com/bcherny/status/2044847856872546639).
**`/ultrareview` general availability** (v2.1.111).

- Effort level `xhigh` (tra `high` e `max`)
- `/effort` interactive slider
- Auto mode disponibile su Opus 4.7 per Max
- `/fewer-permission-prompts` skill
- **`/resume` 67% piu' veloce** (v2.1.116, 40MB+ sessions)
- **Fix issue post-mortem qualita'** (v2.1.116, vedi 19.8)
- `sandbox.network.deniedDomains` (v2.1.113)
- **CLI spawna native binary** (v2.1.113)
- `/loop` Esc cancel pending wakeups (v2.1.113)
- **Plugin dependencies auto-install** (v2.1.117)
- Forked subagents su external builds (v2.1.117)
- **Default effort `high` per Pro/Max** su Opus 4.6 + Sonnet 4.6 (v2.1.117)
- **Vim visual mode** (`v`) + visual-line (`V`) (v2.1.118)
- `/usage` unifica `/cost` + `/stats` (v2.1.118)
- **Custom themes** in `~/.claude/themes/` (v2.1.118)
- **Hooks `mcp_tool` type** (v2.1.118)
- `prUrlTemplate` per custom code-review URL (v2.1.119)
- `CLAUDE_CODE_HIDE_CWD` env (v2.1.119)
- `--from-pr` accepts GitLab MR/Bitbucket PR/GHE (v2.1.119)
- PostToolUse hooks include `duration_ms` (v2.1.119)
- **`claude ultrareview [target]`** non-interactive subcommand per CI/script (v2.1.120) — [ClaudeCodeLog](https://x.com/ClaudeCodeLog/status/2047882231343878309)
- **`${CLAUDE_EFFORT}` nelle skill** (v2.1.120): le skill possono referenziare il livello di effort corrente nel proprio contenuto con `${CLAUDE_EFFORT}`
- **Windows: PowerShell senza Git Bash** (v2.1.120): quando Git for Windows non e' installato, Claude Code usa PowerShell come shell tool nativo
- **`alwaysLoad` MCP config** (v2.1.121): bypassa tool-search deferral per server specifici — tutti i tool sempre disponibili all'avvio
- **PostToolUse output override universale** (v2.1.121): `hookSpecificOutput.updatedToolOutput` funziona su tutti i tool, non solo MCP
- `claude plugin prune` (v2.1.121): rimuove dipendenze orfane dei plugin
- MCP server auto-retry 3x su errori transienti (v2.1.121)
- **`/resume` con PR URL** (v2.1.122): incollare URL di PR (GitHub, GitHub Enterprise, GitLab, Bitbucket) trova la sessione che ha creato quel PR
- `ANTHROPIC_BEDROCK_SERVICE_TIER` env (v2.1.122): seleziona tier Bedrock (`default`, `flex`, `priority`)
- Fix OAuth auth retry loop con `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` (v2.1.123)
- **`claude project purge [path]`** (v2.1.126, 1 mag 2026): elimina tutto lo stato di Claude Code per un progetto — trascrizioni, task, file history, config. Opzioni: `--dry-run`, `-y/--yes`, `-i/--interactive`, `--all`
- **OAuth paste-in-terminal** (v2.1.126): `claude auth login` accetta codice OAuth incollato nel terminale — risolve login in WSL2, SSH, container
- **`CLAUDE_CODE_SESSION_ID`** (v2.1.132, 6 mag 2026): env var passata all'ambiente dei subprocess Bash — permette a hook e script di correlare l'esecuzione alla sessione Claude Code corrente
- **`CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN=1`** (v2.1.132): opt-out dal renderer fullscreen; mantiene lo scrollback nativo del terminale
- **Hook input `effort.level` + `$CLAUDE_EFFORT`** (v2.1.133, 7 mag 2026): ogni hook riceve il livello di effort corrente nel JSON stdin (`effort.level`) e come variabile d'ambiente `$CLAUDE_EFFORT` — abilita logica hook condizionale in base all'effort
- **`worktree.baseRef`** (v2.1.133): nuova opzione settings (`"fresh"` | `"head"`) che controlla il branch di partenza dei worktree generati dall'harness; `"fresh"` (default) dirama da `origin/<default>`, `"head"` da HEAD locale
- **`autoMode.hard_deny`** (v2.1.134–136, 8 mag 2026): nuove regole di blocco assoluto per auto mode — azioni matching vengono bloccate incondizionatamente indipendentemente da eccezioni "allow" configurate. Vedi [04 Permessi](./04-modalita-permessi.md).
- **Agent View** (`claude agents`, research preview, v2.1.139, 11 mag 2026): vista unificata di tutte le sessioni Claude Code — in esecuzione, bloccate su input, o completate. Primo passo verso session management nativo multi-istanza. [@trq212](https://x.com/trq212/status/2053979505346425179).
- **`/goal [condition]`** (v2.1.139): nuovo slash command che imposta una condizione di completamento; Claude lavora su piu' turni fino al raggiungimento con overlay live tempo/turni/token. Funziona in modalita' interattiva, `-p` e Remote Control. [ClaudeCodeLog](https://x.com/ClaudeCodeLog/status/2053913638197416198).
- **Hook exec form `args: string[]`** (v2.1.139): il handler `command` accetta ora `args: string[]` per eseguire il processo direttamente senza shell intermediaria — previene injection, migliora sicurezza hook.
- **Hook `continueOnBlock`** (v2.1.139): nuova proprieta' su hook PostToolUse — il turno prosegue anche se l'hook ritorna `block`, utile per validazioni non critiche non bloccanti.

### 6 maggio 2026 — "Code with Claude" SF: raddoppio limiti

Alla conferenza "Code with Claude" di San Francisco (6 maggio 2026), Anthropic annuncia l'accordo con SpaceX per l'accesso al data center Colossus 1 (Memphis, TN) con oltre 300 MW di capacita' e 220.000+ GPU NVIDIA. Effetto immediato su Claude Code:

- **Limiti 5-ore raddoppiati** per Pro, Max, Team e seat-based Enterprise
- **Peak-hour limits rimossi** per Pro e Max
- **Rate limits API Opus** aumentati considerevolmente (pay-per-token)

Fonte: [Anthropic blog](https://www.anthropic.com/news/higher-limits-spacex), [CNBC](https://www.cnbc.com/2026/05/06/anthropic-spacex-data-center-capacity.html).

---

## 19.8 Post-mortem qualita' (apr 2026)

> "Over the past month, some of you reported Claude Code's quality had slipped. We investigated, and published a post-mortem on the three issues we found. All are fixed in v2.1.116+ and we've reset usage limits for all subscribers." — [@ClaudeDevs](https://x.com/ClaudeDevs/status/2047371123185287223)

> "The issues stemmed from Claude Code and the Agent SDK harness, which also impacted Cowork since it runs on the SDK. The models themselves didn't regress, and the Claude API was not affected." — [@ClaudeDevs](https://x.com/ClaudeDevs/status/2047371124238062069)

Vedi anche [@bcherny](https://x.com/bcherny/status/2047375800945783056).

---

## 19.9 Tabella versione per versione (v0.2.0 → v2.1.197)

| Data | Versione | Feature principali |
|---|---|---|
| 24 feb 2025 | v0.2.0 | **Lancio research preview** |
| 8 mar 2025 | v0.2.34 | Vim mode, custom slash commands |
| 14 mar 2025 | v0.2.44 | Deep Reasoning mode |
| 15 mar 2025 | v0.2.47 | Auto-compaction |
| 25 mar 2025 | v0.2.54 | Memory `#`, MCP SSE |
| 20 apr 2025 | v0.2.75 | Concurrent queries, drag-drop, @-mentions |
| 25 apr 2025 | v0.2.82 | `--disallowedTools` |
| 1 mag 2025 | v0.2.93 | `--continue`, `--resume` |
| 14 mag 2025 | v0.2.102 | Thinking improvements |
| 16 mag 2025 | v0.2.105 | Web search fetch, `/status` |
| 18 mag 2025 | v0.2.108 | Real-Time Steering |
| 20 mag 2025 | v0.2.117 | Nested JSON output |
| 21 mag 2025 | v0.2.125 | Bedrock ARN |
| 22 mag 2025 | **v1.0.0** | **GA release** |
| 4 giu 2025 | v1.0.10 | Markdown tables |
| 9 giu 2025 | v1.0.17 | `--add-dir` |
| 11 giu 2025 | v1.0.23 | npm package, **Plan mode launch** |
| 18 giu 2025 | v1.0.27 | MCP SSE + OAuth 2.0 |
| 30 giu 2025 | v1.0.38 | **Hooks** |
| 3 lug 2025 | v1.0.44 | `/export` |
| 7 lug 2025 | v1.0.48 | `PreCompact` hook |
| 8 lug 2025 | v1.0.51 | **Native Windows**, Bedrock |
| 16 lug 2025 | v1.0.54 | `UserPromptSubmit` hook |
| 18 lug 2025 | v1.0.56 | Shift+Tab Windows |
| 20 lug 2025 | v1.0.58 | PDF support |
| 23 lug 2025 | v1.0.60 | **Sub-agents** |
| 26 lug 2025 | v1.0.62 | @-mention agents |
| 30 lug 2025 | v1.0.64 | Custom model per agent |
| 4 ago 2025 | v1.0.68 | Opus 4.1 |
| 6 ago 2025 | v1.0.70 | @-mentions slash |
| ago 2025 | v1.0.7x | `/model` Opus per Plan mode |
| 29 set 2025 | **v2.0.0** | **Claude Code 2.0 + Sonnet 4.5** |
| ott 2025 | v2.0.1x | **Claude Code on the Web** |
| nov 2025 | v2.0.4x | **Code Review beta** |
| 14 nov 2025 | **v2.0.51** | **Opus 4.5 + Desktop App** |
| 20 nov 2025 | v2.0.55 | DNS proxy fix |
| 22 nov 2025 | v2.0.56 | Terminal progress |
| 24 nov 2025 | v2.0.57 | Plan Feedback |
| 26 nov 2025 | v2.0.58 | Pro Opus 4.5 |
| 28 nov 2025 | v2.0.59 | `--agent` flag |
| 3 dic 2025 | v2.0.60 | Background agents |
| 5 dic 2025 | v2.0.62 | `attribution` |
| 7 dic 2025 | v2.0.64 | Instant auto-compact, `/stats` |
| 9 dic 2025 | v2.0.65 | `alt+p` model switch |
| 11 dic 2025 | v2.0.67 | Prompt suggestions |
| dic 2025 | **v2.1.0** | **Claude Code 2.1 + Cowork + Slack** |
| 16–18 gen 2026 | v2.1.17 | Session forking |
| 19 gen 2026 | v2.1.19 | **Skills (`SKILL.md`)** |
| 25 gen 2026 | v2.1.25 | Arrow-key history |
| 26 gen 2026 | v2.1.29 | TeammateTool flagged |
| 5 feb 2026 | v2.1.32 | **Opus 4.6 + Agent Teams preview** |
| 7 feb 2026 | v2.1.36 | **Fast mode** |
| feb 2026 | v2.1.37 | Hardening |
| 19 feb 2026 | v2.1.39 | 5 CLI + 1 prompt change |
| feb 2026 | v2.1.4x | Sonnet 4.6 in CC, built-in worktree |
| 1 mar 2026 | v2.1.38–40 | Worktrees |
| 5 mar 2026 | v2.1.44 | Ultra-thinking, `/sandbox` |
| 17 mar 2026 | v2.1.76 | MCP elicitation, `/effort` |
| 18 mar 2026 | v2.1.77 | 64K output, `/copy N` |
| 19 mar 2026 | v2.1.78 | PowerShell preview, `StopFailure` |
| 20 mar 2026 | v2.1.79 | **VS Code Remote Control**, memory tightening |
| 21 mar 2026 | v2.1.80 | Rate limits statusline |
| 22 mar 2026 | v2.1.81–82 | `--bare`, channels |
| 24 mar 2026 | v2.1.83 | **Auto mode launch** |
| 30 mar 2026 | v2.1.86 | **`/ultrareview` launch** |
| 9 apr 2026 | v2.1.98 | **Monitor tool** |
| 10 apr 2026 | v2.1.91 | **`/ultraplan` launch** |
| 14 apr 2026 | v2.1.106 | **Routines GA** + PreCompact + plugin monitors |
| 15 apr 2026 | v2.1.110 | `/tui` flicker-free, push notifications |
| 16 apr 2026 | v2.1.111 | **Opus 4.7 + xhigh effort + `/ultrareview` GA** |
| 20 apr 2026 | v2.1.116 | `/resume` 67% piu' veloce, fix post-mortem |
| 22 apr 2026 | v2.1.117 | Plugin deps auto-install, default effort high |
| 23 apr 2026 | v2.1.118 | Vim visual mode, custom themes, `mcp_tool` hooks |
| 23 apr 2026 | v2.1.119 | `/config` persist, `prUrlTemplate`, `CLAUDE_CODE_HIDE_CWD` |
| 24 apr 2026 | v2.1.120 | `claude ultrareview` non-interactive subcommand, `${CLAUDE_EFFORT}` nelle skill, PowerShell senza Git Bash |
| 28 apr 2026 | v2.1.121 | `alwaysLoad` MCP config, PostToolUse output override universale, `claude plugin prune`, MCP auto-retry 3x |
| 28 apr 2026 | v2.1.122 | **`/resume` con PR URL**, `ANTHROPIC_BEDROCK_SERVICE_TIER`, fix `/branch` con timeline riavvolte |
| 29 apr 2026 | v2.1.123 | Fix OAuth auth retry loop con `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` |
| 1 mag 2026 | v2.1.126 | **`claude project purge`**, OAuth paste-in-terminal, model picker gateway |
| 2–3 mag 2026 | v2.1.127–128 | `/color` random, tool count in `/mcp`, archive support `--plugin-dir`, subagent summary improvements |
| 3 mag 2026 | v2.1.129 | `--plugin-url <url>` flag, `CLAUDE_CODE_FORCE_SYNC_OUTPUT=1`, auto-update Homebrew/WinGet, gateway model discovery opt-in |
| 6 mag 2026 | v2.1.131 | Fix VS Code extension Windows (hardcoded build path); fix Mantle auth (header `x-api-key`) |
| 6 mag 2026 | v2.1.132 | `CLAUDE_CODE_SESSION_ID` in Bash subprocess env, `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN=1`, "Pasting..." hint clipboard, SIGINT graceful shutdown |
| 6 mag 2026 | — | **Raddoppio limiti Claude Code**: limiti 5-ore 2x per Pro/Max/Team/Enterprise; rimossi peak-hour limits Pro e Max; aumento rate limits API Opus. Accordo Anthropic-SpaceX (Colossus 1, 300 MW+). [Anthropic blog](https://www.anthropic.com/news/higher-limits-spacex) |
| 7 mag 2026 | v2.1.133 | **Hook input `effort.level` + `$CLAUDE_EFFORT`**; `worktree.baseRef` (`fresh`\|`head`); `sandbox.bwrapPath`/`socatPath`; `parentSettingsBehavior` managed |
| 8 mag 2026 | v2.1.134–136 | `autoMode.hard_deny` (blocco assoluto in auto mode); fix OAuth parallel sessions (401 race); fix MCP OAuth refresh token race |
| 11 mag 2026 | v2.1.139 | **Agent View** (`claude agents`, research preview); **`/goal`** command (completamento multi-turno con overlay); **`/scroll-speed`** per regolare la velocita' di scroll del transcript; hook `args: string[]` exec form (no-shell); hook `continueOnBlock` PostToolUse; `CLAUDE_PROJECT_DIR` per MCP stdio; Remote MCP reconnect retry GA |
| 13 mag 2026 | v2.1.141 | **Rewind "Summarize up to here"**: comprime il context accumulato mantenendo intatti i turni recenti; `claude agents --cwd <path>` filtra session list per directory; `terminalSequence` field negli hook JSON; `CLAUDE_CODE_PLUGIN_PREFER_HTTPS` per clone plugin via HTTPS; `ANTHROPIC_WORKSPACE_ID` per workload identity federation; `/feedback` include ultime 24h/7gg; spinner amber dopo 10s thinking; plugin menu keyboard shortcuts |
| 13 mag 2026 | — | **Crediti mensili per uso programmatico** (attivi dal 15 giu 2026): i piani paid Claude ottengono un credito mensile dedicato per `claude -p`, Agent SDK, Claude Code GitHub Actions e app terze parti basate sull'Agent SDK. [@ClaudeDevs](https://x.com/ClaudeDevs/status/2054610152817619388) |
| 14 mag 2026 | v2.1.142 | **Fast mode → Opus 4.7 di default** (era Opus 4.6); override via `CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE=1`. **Plugin SKILL.md root come skill**: plugin con `SKILL.md` a livello root esposto automaticamente come skill. Nuovi flag `--add-dir/--settings/--mcp-config/--plugin-dir/--permission-mode/--model/--effort` per `claude agents`. LSP server visibili in `/plugin details`. |
| 15 mag 2026 | v2.1.143 | **Plugin dependency enforcement**: `claude plugin disable` rifiuta se un plugin dipendente e' attivo (hint copy-pasteable); `claude plugin enable` forza dipendenze transitive. **`worktree.bgIsolation: "none"`**: sessioni background editano la working copy direttamente senza `EnterWorktree`. Sessioni background preservano modello ed effort dopo idle; `/bg` preserva `--mcp-config/--settings/--add-dir/--plugin-dir/--fallback-model`. PowerShell: `-ExecutionPolicy Bypass` di default (opt-out via env var). |
| 19 mag 2026 | v2.1.144 | **`/usage-credits`**: nuovo comando che mostra i crediti mensili per uso programmatico (`claude -p`, Agent SDK, GitHub Actions). **`/resume` sessioni background**: `/resume` include ora le sessioni avviate via `claude --bg` o Agent View (tag `bg` nella lista). **`/model` per-session**: cambia modello solo per la sessione corrente; `d` per impostare il default per le nuove sessioni. MCP `tools/list` paginato: ritorna tutte le pagine, non solo la prima. Elapsed duration nelle notifiche di completamento background. `/plugin` browse/discover mostra data ultimo aggiornamento. |
| 19 mag 2026 | v2.1.145 | **`claude agents --json`**: output JSON della lista sessioni live per scripting, tmux-resurrect, status bar. **`/plugin` pre-install preview**: tab Discover/Browse mostrano comandi, agenti, skill, hook, server MCP/LSP prima dell'installazione. `agent_id` e `parent_agent_id` negli span OTEL `claude_code.tool`. Status line JSON include info GitHub repo e PR. Mouse hover/click su slash command e @-mention in fullscreen. Hook Stop/SubagentStop include `background_tasks` e `session_crons`. |
| 21 mag 2026 | v2.1.146 | **`/simplify` → `/code-review`**: command rinominato con parametro effort opzionale (es. `/code-review high`); il vecchio nome non e' piu' valido. Auto mode non sopprime piu' `AskUserQuestion` quando esplicitamente richiesto da utente o skill. |
| 21 mag 2026 | v2.1.147 | **`/code-review --comment`**: nuovo flag pubblica i risultati come commenti inline sulla PR GitHub corrente. **Sessioni background pinnate** (`Ctrl+T` in Agent View): restano attive idle, si riavviano automaticamente per applicare update CC, vengono scaricate per ultime sotto pressione di memoria. Auto-updater con retry su errori di rete e reporting dettagliato. Diff rendering migliorato per file grandi. |
| 22 mag 2026 | v2.1.148 | Fix: Bash tool restituiva exit code 127 su ogni comando per alcuni utenti (regressione da v2.1.147). |
| 22 mag 2026 | v2.1.149 | `/usage` breakdown per categoria (skills, subagent, plugin, MCP server); `/diff` detail view scrollable con tastiera; `allowAllClaudeAiMcps` setting per Enterprise MCP cloud |
| 27 mag 2026 | **v2.1.152** | **`/reload-skills`** built-in; **`MessageDisplay` hook event** (trasforma/nasconde messaggi assistente); `/code-review --fix` applica review al working tree + alias `/simplify`; `disallowed-tools` in frontmatter skill; `--fallback-model` auto-switch; SessionStart hook: `reloadSkills` e `sessionTitle` |
| 28 mag 2026 | v2.1.153 | Stabilizzazione: `skipLfs` per plugin GitHub/git; `/doctor` mostra ultimo risultato update; fix stateful MCP servers reconnect-looping (regressione v2.1.147); fix memory usage su resume sessioni |
| 28 mag 2026 | **v2.1.154** | **Opus 4.8** (modello premium) come default per effort `xhigh`, con `xhigh` che diventa il nuovo `high`; **Dynamic Workflows** in research preview via **`/workflows`** per orchestrare decine/centinaia di agenti background (vedi [./24-workflows.md](./24-workflows.md)); **`! <command>`** in Agent View per eseguire comandi in sessione background; Fast Mode su Opus 4.8 (2x rate per 2.5x velocita'); lean system prompt default per Opus 4.8; `/effort` slider rinominato "Faster"/"Smarter"; `CLAUDE_CODE_SESSION_ID` in stdio MCP subprocess |
| 29 mag 2026 | v2.1.156 | Fix: thinking blocks Opus 4.8 venivano modificati causando errori API |
| 29 mag 2026 | **v2.1.157** | **Plugin auto-loading** da `.claude/skills/`: plugin locali caricati senza marketplace. **`claude plugin init <name>`**: scaffolding plugin in `.claude/skills/`. **`agent` in `settings.json` per dispatch** con override `--agent <name>`. Autocomplete `/plugin`. EnterWorktree multi-switch. Telemetria `tool_parameters` con `OTEL_LOG_TOOL_DETAILS=1`. |
| 30 mag 2026 | v2.1.158 | **Auto mode su Bedrock, Vertex e Foundry**: disponibile per Opus 4.7 e Opus 4.8 su AWS Bedrock, Google Vertex AI e Azure Foundry; opt-in con `CLAUDE_CODE_ENABLE_AUTO_MODE=1`. |
| 31 mag 2026 | **v2.1.159** | Stabilizzazione post-Opus 4.8: fix rendering thinking blocks in Fast Mode; affinamento Dynamic Workflows (`/workflows`) in research preview; correzioni minori auto mode su Bedrock/Vertex/Foundry. |
| 2 giu 2026 | **v2.1.160** | **Protezione file sensibili in `acceptEdits`**: prompt di conferma esplicita prima di scrivere su file di avvio shell (`.zshenv`, `.zlogin`, `.bash_login`, `~/.config/git/`) e file di configurazione build-tool (`.npmrc`, `.yarnrc*`, `bunfig.toml`, `.bazelrc`, `.pre-commit-config.yaml`, `.devcontainer/`). Ottimizzazione read-before-edit: `Edit` dopo `grep`/`egrep`/`fgrep` su singolo file non richiede `Read` separata. Keyword trigger Dynamic Workflows rinominata da `workflow` a `ultracode`. Auto Mode: ridotto reasoning su azioni routine per abbassare latenza classifier. Fix WSL copy-on-select (PowerShell interop), IME CJK positioning, sessioni background che perdevano chat history al ripristino. Rimosso `CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE`. |
| 2 giu 2026 | v2.1.161 | OTEL: `OTEL_RESOURCE_ATTRIBUTES` inclusi come labels su metric datapoints. `claude agents` mostra `done/total` per work fanned-out. `/mcp` collassa connettori claude.ai non utilizzati. Parallel tool calls: Bash fallito non cancella piu' gli altri. Fix `forceLoginOrgUUID`/`forceLoginMethod` con provider third-party. Fix `/usage-credits` per admin Team/Enterprise. Fix subagent frontmatter MCP servers che ignoravano `--strict-mcp-config`. Fix background subagent output che corrompeva stdout. |
| 3 giu 2026 | v2.1.162 | `claude agents --json` aggiunge campo `waitingFor` per mostrare su cosa e' bloccata una sessione. `/effort` conferma quando il livello scelto persistera' come default. Click su slash command in autocomplete riempie il prompt invece di eseguire immediatamente. Remote Control appare come pill persistente nel footer. macOS: background agents appaiono come "Claude Code" in Privacy & Security e mantengono i permessi dopo aggiornamenti. Fix WebFetch rules per domini preapprovati. Fix permission rules Windows con backslash/case-variant. Fix LSP `workspaceSymbol`. Fix startup silenzioso con config directory read-only. Fix Bash interrupt (Esc) ignorato all'inizio di un turn. |
| 4 giu 2026 | **v2.1.163** | **`/plugin list [--enabled\|--disabled]`**: nuovo sottocomando elenca plugin installati, filtrando per stato. **Managed Settings version enforcement**: `requiredMinimumVersion` e `requiredMaximumVersion` in `managed-settings.json` bloccano l'avvio se fuori range — policy enterprise per versioni approvate. **Stop/SubagentStop `additionalContext`**: questi hook possono ora restituire `hookSpecificOutput.additionalContext` per iniettare feedback e continuare il turn senza etichetta di errore. Aggiunta sintassi `\$` per letterali `$` prima di cifre in command body delle skill. "c to copy" in `/btw` copia la risposta in markdown preservando la formattazione. Fix: sessioni background non perdono piu' task in background dopo un aggiornamento; fix terminal misalignment e hang su uscita da agent view; fix bash failure sotto bazel/EDR; fix org-managed permission rules durante startup. |
| 5 giu 2026 | v2.1.165 | Bug fixes e miglioramenti di affidabilita'. |
| 6 giu 2026 | **v2.1.166** | **`fallbackModel` setting**: configura fino a 3 modelli di fallback provati in sequenza quando il primario e' sovraccarico o non disponibile; `--fallback-model` funziona ora anche in sessioni interattive. **Thinking Token Control**: `MAX_THINKING_TOKENS=0`, `--thinking disabled` e toggle per-modello disabilitano il thinking su modelli che lo attivano di default via Claude API (provider third-party invariati). **Cross-session messaging hardening**: messaggi inoltrati via `SendMessage` non portano piu' l'autorita' dell'utente — sessioni riceventi rifiutano richieste di permesso inoltrate, auto mode le blocca. `claude update` annuncia versione target prima del download. `claude agents` filtra sessioni per URL. Fix: remote sessions bloccate dopo disruption backend; orphaned `claude --bg-pty-host` a 100% CPU su macOS; background agents crash-loop "No conversation found"; flickering JetBrains 2026.1+; Shift+non-ASCII scartati su terminali Kitty; PowerShell validation hang su Windows; voice mode richiedeva `/login` dopo toggle `/voice`. |
| 6 giu 2026 | v2.1.167 | Bug fixes e miglioramenti di affidabilita'. |
| 8 giu 2026 | **v2.1.169** | **Safe Mode** (`--safe-mode` / `CLAUDE_CODE_SAFE_MODE`): avvia CC con tutte le customizzazioni disabilitate (CLAUDE.md, plugin, skill, hook, MCP) per troubleshooting isolato. **`/cd <path>`**: sposta la sessione in una nuova working directory senza rompere il prompt cache. **`disableBundledSkills`** (`CLAUDE_CODE_DISABLE_BUNDLED_SKILLS`): nasconde skill bundled e comandi built-in dal modello. `claude agents --json` include ora anche sessioni blocked/dispatched; aggiunto `--all` flag e campi `id`/`state`. Fix: policy MCP enterprise non applicate su reconnect; stall UI 30-50ms macOS; lentezza `claude -p` su Windows; Remote Control stuck su reconnect; popup Git Credential Manager Windows; footer hints assenti con statusline custom; permission prompt stale su reattach remoto. |

| 9 giu 2026 | **v2.1.170** | **Claude Fable 5** (`claude-fable-5`): primo modello Mythos-class disponibile pubblicamente — prestazioni superiori a Opus 4.8, ottimizzato per reasoning profondo e agentico long-horizon. Context window 1M token, 128k output max, $10/$50 per MTok, adaptive thinking sempre attivo. Disponibile su Claude API, Bedrock, Vertex AI, Foundry. |
| 10 giu 2026 | **v2.1.172** | **Sub-agenti annidati fino a 5 livelli**: un sub-agente puo' ora lanciare propri sub-agenti, con gerarchia fino a depth 5; ogni livello ha context window isolato e restituisce solo summary al padre. Plugin marketplace search bar. Bedrock region da `~/.aws` config. |
| 11 giu 2026 | v2.1.173 | Fix: normalizzazione nomi modelli Fable 5 con suffix `[1m]`; rimosso warning spurio "sandbox dependencies missing" su Windows. |
| 12 giu 2026 | v2.1.174 | **Usage attribution nel dialog Account & usage**: breakdowns granulari per skill, agent, plugin e server MCP; cache misses; long context. Fix `/model` picker che nascondeva la famiglia del Default model; fix Bedrock GovCloud prefix (`us-gov` anziche' `global`); fix background sessions che ereditavano variabili provider da altre sessioni. `wheelScrollAccelerationEnabled` setting per disabilitare l'accelerazione scroll in fullscreen. |
| 12 giu 2026 | **v2.1.175** | **`enforceAvailableModels`** (managed setting): se attivo, l'allowlist `availableModels` vincola anche il Default model e user/project settings non possono espandere la lista gestita — governance enterprise strict sul modello consentito. |
| 12 giu 2026 | v2.1.176 | **Session titles in conversation language**: i titoli delle sessioni vengono generati nella lingua della conversazione (configurabile via setting `language`). **`footerLinksRegexes`** setting: link badge regex-matched nel footer row, configurabile via user o managed settings. **Bedrock credential caching**: credenziali da `awsCredentialExport` cachate fino alla loro `Expiration` (prima 1h fissa). Auto mode fallback al miglior modello Opus disponibile quando il modello configurato non e' raggiungibile. |
| 13 giu 2026 | v2.1.177 | Aggiornamento CHANGELOG.md e feed.xml (maintenance). |
| 15 giu 2026 | — | **Credito programmatico attivo**: il budget mensile dedicato per `claude -p`, Agent SDK, GitHub Actions e app terze parti entra in vigore per tutti i piani paid. Vedi [16.5](./16-headless-agent-sdk.md#crediti-mensili-per-uso-programmatico-attivi-dal-15-giu-2026). |
| 15 giu 2026 | **v2.1.178** | **`Tool(param:value)` in permission rules**: sintassi per filtrare per parametro del tool — es. `Agent(model:opus)` in `deny` blocca sub-agenti Opus; wildcard `*` supportato. **Nested `.claude/` directory precedence**: skill/agenti/workflow/output-style nella `.claude/` piu' vicina alla working directory prevalgono; clash di nome risolti con prefisso `<dir>:<name>`. Auto mode: subagent spawns valutati dal classifier prima del lancio. `/doctor` rinnovato (layout flat, icone status, nomi comando evidenziati). |
| 17 giu 2026 | **v2.1.181** | **`/config key=value`**: imposta qualsiasi setting direttamente dal prompt senza modificare files (es. `/config thinking=false`) — funziona in interactive, `-p`, Remote Control. **`CLAUDE_CLIENT_PRESENCE_FILE`** (env var): sopprime push notification mobile finche' il file marker esiste. `sandbox.allowAppleEvents` opt-in per Apple Events su macOS. Streaming paragrafi lunghi riga-per-riga. Auto-retry su drop connessione mid-thinking. Subagent panel: idle auto-hide 30s, cap 5 righe con scroll hints. MCP OAuth page allineata allo stile CC. URL in fullscreen: richiede Cmd+click (macOS)/Ctrl+click. Bun runtime 1.4. |
| 19 giu 2026 | **v2.1.183** | **Artifacts** (beta Team/Enterprise): pagine web interattive generate da sessione, condivisibili via link privato al team — PR walkthrough, dashboard di progetto, visualizzazioni codice — aggiornate in tempo reale. **`/design-sync [pull\|push]`**: sync bidirezionale Claude Code ↔ Claude Design (pull design system nel repo, push codice verso canvas Design). **Auto mode safety**: blocco automatico comandi distruttivi non richiesti (`git reset --hard`, `git checkout -- .`, `git clean -fd`, `git stash drop`, `git commit --amend`, `terraform/pulumi/cdk destroy`). **`/config --help`**: lista tutti gli shorthand disponibili. **`attribution.sessionUrl`**: omette link sessione claude.ai da commit e PR (web/Remote Control). Rimosso "setup issues" dallo startup — usa `/doctor`. |
| 20 giu 2026 | v2.1.185 | Stream-stall hint rinominato "Waiting for API response · will retry in …" (era "No response from API…"); soglia silenziosa da 10s a 20s. |
| 22 giu 2026 | **v2.1.186** | **`claude mcp login <name>` / `claude mcp logout <name>`**: autenticazione server MCP da CLI senza menu interattivo `/mcp`; `--no-browser` per flussi SSH headless. **Bash `!` auto-response**: comandi `!<bash>` triggherano risposta automatica di Claude sull'output (`"respondToBashCommands": false` per comportamento precedente). Skills section nella tab Installed di `/plugin`. Workflow status filter (`f` in `/workflows`). `teammateMode: "iterm2"`. 18+ bug fix (streaming post-sleep, sub-agent scroll, Chrome tab isolation, `Agent(type)` deny rules, strikethrough rendering). |
| 23 giu 2026 | v2.1.187 | **`sandbox.credentials`**: blocca comandi sandboxati dalla lettura di file di credenziali e variabili d'ambiente segrete — isolamento multi-tenant. Restrizioni modello organizzazione visibili nel model picker e via `--model`/`/model`/`ANTHROPIC_MODEL`. Mouse click in menu fullscreen (permission prompts, `/model`, `/config`). Navigazione ←/→ in `/btw`. `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` per timeout tool MCP remoti configurabile. Bug fix: `--resume` su run senza model turn; `agent({schema})` StructuredOutput loop; Remote Control lag ridotto ~2.7s; mojibake CJK su terminali paste-per-byte. |
| 24 giu 2026 | v2.1.190 | Bug fix e miglioramenti di affidabilita'. |
| 24 giu 2026 | **v2.1.191** | **`/rewind` post-`/clear`**: `/rewind` recupera ora la conversazione da prima dell'esecuzione di `/clear` — il context azzerato torna selezionabile nel menu Esc Esc. Prestazioni streaming +~37% via coalescing aggiornamenti testo a 100ms; riduzione memory growth su sessioni lunghe. MCP: capability discovery (`tools/list` etc.) ritenta errori transienti con backoff; OAuth discovery/token retry su errori transienti; headless salta popup browser; HTTP 404 mostra URL e punta a config MCP. Vim mode: history search (`NORMAL /`) aggiunge hint per slash command. Fix: matchers CSV negli hook (es. `"Bash,PowerShell"`) non si silenziavano; approvazione denial in `/permissions` non persisteva. |
| ~25 giu 2026 | — | **Claude Tag** (beta Enterprise/Team): Claude Code reso multiplayer in Slack — si integra come team member condiviso, visibile a tutto il canale; async e proattivo. Gira su Opus 4.8. 65% del codice del product team Anthropic generato dalla versione interna. [@claudeai](https://x.com/claudeai/status/2069468694552461375) · [@ClaudeDevs](https://x.com/ClaudeDevs/status/2069468913264644419) · [Anthropic blog](https://www.anthropic.com/news/introducing-claude-tag). Vedi [12.17 Claude Tag](./12-agent-teams.md#1217-claude-tag). |
| 25 giu 2026 | **v2.1.193** | **`autoMode.classifyAllShell`**: nuova setting instrada tutti i comandi Bash/PowerShell attraverso il classificatore auto mode (non solo arbitrary-code-execution patterns). **Auto mode denial reasons** nel transcript, nel toast e nel tab "Recently denied" di `/permissions`. Live file path autocomplete in bash mode (`!`). Startup notice per MCP server che richiedono autenticazione. Memory-pressure reaping automatico per background shell idle (`CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP=1` per disabilitare). `claude_code.assistant_response` OTEL log event (redatto di default; `OTEL_LOG_ASSISTANT_RESPONSES=1` per abilitare). Plugin auto-rename da `renames` map marketplace. Fix: `/model` e UI client-data-gated mostravano stato stale dopo `/login`; backgrounding cancellava spuriamente; background agents re-prompting dopo auto-update; phantom subagent "general-purpose (resumed)". |
| 26 giu 2026 | v2.1.195 | `CLAUDE_CODE_DISABLE_MOUSE_CLICKS`: disabilita click/drag/hover mouse in fullscreen mantenendo lo scroll. Hook matchers: identificatori con trattini (es. `code-reviewer`, `mcp__brave-search`) ora exact-match invece di substring-match. Plugin da `.claude/settings.json` non richiedono piu' consenso esplicito di installazione. Provisioning checklist per Remote session startup. Bug fix voice dictation macOS e lingue senza spazi (giapponese, cinese, thai); crash background tasks; background agents re-prompting post auto-update. |
| 29 giu 2026 | **v2.1.196** | **Modello default organizzativo**: admin configurano il modello predefinito per tutta l'org dalla console (mostrato come "Org default" o "Role default" in `/model`). **Sicurezza MCP**: `claude mcp list`/`get` non avvia piu' server da `.mcp.json` auto-approvati via settings committati; workspace non affidabili mostrano `⏠ Pending approval`. **Background jobs sopravvivono a restart sessione** (incluso Windows: shell background trasferite anziche' terminate). `/code-review`: 5 finder consolidati in 1, -25% utilizzo token. Streaming idle watchdog abilitato di default per tutti i provider (ritenta dopo 5 min senza risposta; `CLAUDE_ENABLE_STREAM_WATCHDOG=0` per disabilitare). Nomi sessioni leggibili all'avvio. File allegati in chat cliccabili (Cmd/Ctrl-click rivela in Finder/Explorer). Auto-resume sessioni Remote interrotte da restart server. |
| 30 giu 2026 | **v2.1.197** | **Claude Sonnet 5 — nuovo modello default**: `claude-sonnet-5` sostituisce Sonnet 4.6 come modello di default per Free e Pro. Context window 1M token nativa, 128k output max. Pricing promozionale $2/$10 per MTok fino al 31 ago 2026 (poi $3/$15). Performance: 43.7% Pass@1 su APEX-SWE (#3 dopo Fable 5 e Opus 4.8). |
| 1 lug 2026 | **v2.1.198** | **Claude in Chrome GA**: accesso browser-native alle sessioni e agli agenti senza installazione aggiuntiva. **Background agents auto-delivery**: al termine del lavoro in worktree, commit + push + apertura draft PR automatici. **`/dataviz` skill built-in**: progettazione grafici e dashboard con validatore tavolozza colori e linee guida accessibilita'. Hook `Notification`: sottotipi `agent_needs_input` e `agent_completed`. Explore agent eredita il modello della sessione principale. Extended thinking ereditato da subagent e compaction. |
| 2 lug 2026 | **v2.1.199** | **Stacked slash-skill invocations**: `/skill-a /skill-b do XYZ` carica fino a 5 skill in cascata da un unico prompt — composizione senza modifiche al frontmatter. SSL: fallimento immediato con hint correttivo (no retry burn). Streaming: risposte parziali conservate su errori mid-stream. Subagent: lavoro parziale restituito al parent su rate limit; daemon Linux fix self-termination ~50s. Auto-retry 429 transient. `CLAUDE_CODE_RETRY_WATCHDOG` rimuove cap 15 retry per sessioni unattended. |
| 2 lug 2026 | — | **Artifacts esteso a Pro e Max**: Artifacts in Claude Code (pagine web condivisibili da sessione) ora disponibili su Pro e Max — prima solo Team/Enterprise. [@ClaudeDevs](https://x.com/ClaudeDevs/status/2072770790114914317). |
| 3 lug 2026 | **v2.1.200** | **Permission mode rinominato `manual`**: il mode `default` diventa `manual` in CLI, VS Code e JetBrains (comportamento invariato — solo reads auto). `AskUserQuestion` no auto-continue by default; opt-in via `/config`. Accessibilita': screen reader migliorato, nested tables come "Header: value". Fix: sessioni background interrotte da sleep/wake, subagent tagliati da rate limit, flicker tmux 3.4+. |
| 3 lug 2026 | v2.1.201 | Fix: sessioni Sonnet 5 non usano piu' mid-conversation system role per harness reminders. |
| 6 lug 2026 | **v2.1.202** | **Dynamic workflow size** in `/config`: linea guida small/medium/large su quanti agent Claude tende a usare in un [dynamic workflow](./24-workflows.md) (indicativa, non un tetto). Attributi OpenTelemetry `workflow.run_id`/`workflow.name` sugli agent spawnati da workflow. `/review <PR>` torna a single-pass veloce (multi-agent resta su `/code-review <level> <PR#>`). Fix: crash ricerca history Ctrl+R, `/rename` su sessioni background revertito al restart job, handshake mTLS durante rotazione certificati, comandi da Remote Control falliti in sessioni interattive, allegati Remote Control senza caption scartati silenziosamente, skill ricaricate che duplicavano le istruzioni nel context. |
| 7 lug 2026 | v2.1.203 | Warning di scadenza login prima che interrompa le sessioni background. Badge grigio ⏠ in footer per il permission mode manual. Working directory di sessione esposte a MCP `roots/list` con change notification. Fix: falso rilevamento low-memory su macOS (regressione v2.1.196), sessioni background bloccate in modo permanente, PATH stale su Windows per background agent, worktree annidati, auto-upgrade daemon che uccideva sessioni. |
| 8 lug 2026 | v2.1.204 | Fix: eventi hook non streammati durante `SessionStart` in sessioni headless, poteva causare idle-reap dei remote worker a meta' hook. |
| 8 lug 2026 | **v2.1.205** | **`/checkup`**: nuovo alias di `/doctor`, diventa un setup checkup completo — diagnostica e propone fix per skill/MCP/plugin inutilizzati (per costo di context), deduplica `CLAUDE.md` locali contro le versioni committate, segnala hook lenti; riporta i risultati e chiede conferma prima di modificare. Auto mode: nuova regola blocca la manomissione dei file transcript di sessione. Notifiche task background dichiarano esplicitamente l'assenza di input umano (mitigazione approvazioni fabbricate nel transcript). Agent view: riga con stato colorato e headline scritta dal classifier al posto del raw tool call. Nome MCP server `Claude Browser` riservato lato client. |
| 9 lug 2026 | v2.1.206 | Directory path suggestion su `/cd` (come `/add-dir`). `/doctor`/`/checkup`: check per il trimming dei `CLAUDE.md` committati. `/commit-push-pr` auto-allow su `git push` verso il remote configurato (non solo `origin`). `EnterWorktree` chiede conferma prima di entrare in un worktree fuori da `.claude/worktrees/`. Background agent aggiornati subito dopo l'update, non al primo attach. Fix: `/model`, MCP timeout per-server, OAuth MCP re-auth, `claude rm`/`claude agents` roster desync. |
| 10 lug 2026 | — | **Browser in-app su Desktop**: Claude Code su Desktop apre un browser integrato sandboxato — Claude legge documentazione, design e siti esterni, clicca ed interagisce come coi dev server locali. Sessioni persistenti opzionali, permessi per-sito (Allow once / Always / Deny), scorciatoia `Ctrl+Shift+B` / `Cmd+Shift+B`. [@ClaudeDevs](https://x.com/ClaudeDevs/status/2075635283211772279). Vedi [17.3 Desktop app](./17-ide-surface.md#173-desktop-app-endesktop). |
| 11 lug 2026 | v2.1.207 | Auto mode disponibile senza opt-in `CLAUDE_CODE_ENABLE_AUTO_MODE` su Bedrock/Vertex/Foundry (`disableAutoMode` per disattivare). Bedrock/Vertex/Claude Platform su AWS passano a Opus 4.8 come default. Fix shell-injection: `${user_config.*}` non piu' interpolato in hook/monitor/MCP headersHelper shell-form. Fix: freeze terminale su risposte molto lunghe, consenso remote settings non mostrato in run non interattivi, falsi warning prompt-injection su aggiornamenti di sistema. |
| 14 lug 2026 | v2.1.210 | Contatore tempo trascorso live sulla riga riassuntiva dei tool collassati. Warning allo startup per regole di permesso `Write(path)`/`NotebookEdit(path)`/`Glob(path)` (usare `Edit`/`Read`). Fix: subagent con `isolation: 'worktree'` che eseguivano comandi git-mutating contro il repo principale, keyword `ultracode` innescata da input non-umano (webhook, commenti PR), crash sessione su risultati tool bigint/plain text, timeout hook callback riportato al modello come rifiuto utente. |
| 15 lug 2026 | v2.1.211 | Flag `--forward-subagent-text` + env `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT` per output `stream-json`. Hardening dell'Agent tool contro prompt injection indiretta. Fix: permission preview inoltrate a canali chat non neutralizzavano caratteri bidirectional-override, auto mode che scavalcava la decisione `ask` degli hook PreToolUse su Bash non-sandboxato, sessioni parallele disconnesse simultaneamente dopo sleep/wake. |
| 17 lug 2026 | **v2.1.212** | **`/fork` → sessione background + `/subtask`**: `/fork` copia ora l'intera conversazione in una nuova sessione background (riga propria in `claude agents`) invece di spawnare un subagent in-sessione — quel comportamento e' il nuovo `/subtask`. Aggiunti tetti di sicurezza per-sessione: WebSearch (default 200, `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`) e subagent spawn (default 200, `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION`); chiamate MCP oltre 2 minuti passano automaticamente in background. `claude auto-mode reset` per ripristinare la config auto mode di default. `/resume` mostra un picker delle sessioni passate, incluse quelle cancellate. Fix: plan mode che eseguiva comandi Bash file-modifying senza prompt di permesso. |
| 18 lug 2026 | **v2.1.214** | **Tool `EndConversation`**: nuovo tool primitivo che permette a Claude di terminare autonomamente conversazioni con utenti fortemente abusivi o tentativi di jailbreak ripetuti. Aggiunto heartbeat periodico di progresso per tool call di lunga durata e timestamp ISO `modified` nel frontmatter dei memory file. Fix di sicurezza: regole di permesso a singolo segmento tipo `Edit(src/**)` che auto-approvavano scritture in directory annidate ovunque nel repo (ora solo `<cwd>/dir`), bypass dei permission check su Windows PowerShell 5.1, comandi Bash oltre 10.000 caratteri che bypassavano il prompt di conferma. |
| 19 lug 2026 | v2.1.215 | Claude non lancia piu' in autonomia le skill `/verify` e `/code-review` durante il normale flusso di lavoro — vanno invocate esplicitamente quando servono. |
| 20 lug 2026 | v2.1.216 | `sandbox.filesystem.disabled`: nuova opzione salta l'isolamento filesystem mantenendo il controllo di egress network. Fix: rallentamento quadratico nelle sessioni lunghe (normalizzazione messaggi cresceva col numero di turni, causava stall e resume lenti), auto mode che negava comandi con errori classifier "HTTP 401" dopo rotazione/scadenza token OAuth mid-sessione. |
| 21 lug 2026 | v2.1.217 | Autocomplete emoji shortcode nel prompt (`:heart:` → ❤️, disattivabile con `emojiCompletionEnabled`). Warning quando la scrittura del transcript fallisce (es. disco pieno) invece di perdere silenziosamente la sessione. **Cap su subagent concorrenti** (default 20, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`) e subagent che non spawnano piu' subagent annidati di default (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`). Fix: memory leak su output MCP troncati, auto-update Windows che poteva lasciare `claude.exe` mancante, isolamento sessioni background su working directory symlinkate, `--max-budget-usd` che non fermava i subagent background. |
| 22 lug 2026 | **v2.1.218** | **`/code-review` gira ora come subagent in background** — la review non riempie piu' la conversazione principale e mantiene come target gli stacked slash command. Fix: `/ultrareview` con argomenti descrittivi (es. "review my auth changes") ora lancia la review sul branch corrente usando il testo come nota ai findings; `/code-review ultra` non gira piu' silenziosamente in locale nelle sessioni non interattive. Miglioramenti accessibilita' (screen reader su cancellazioni di testo), sicurezza hook (richiedono trust della cartella dell'agent file) e numerosi fix di stabilita'. |
| 24 lug 2026 | **v2.1.219** | **Claude Opus 5**: nuovo modello Opus premium, default su Max, effort toggle low/medium/high, sostituisce Opus 4.7 in Fast mode (ora Opus 5 + Opus 4.8) — vedi [05.9](./05-fast-mode-1m-context.md#59-claude-opus-5-da-v21219). **Subagent annidati fino a depth 3** di default (era 1). `sandbox.network.strictAllowlist`: nega host non in allowlist senza prompt. Nuovo hook `DirectoryAdded` dopo `/add-dir`. `workflowSizeGuideline` in settings; dynamic workflow default a medium (<15 agent). |
| 25 lug 2026 | v2.1.220 | Bug fix e miglioramenti di affidabilita'. |
| 28 lug 2026 | **spec MCP 2026-07-28** | **Core MCP stateless**: il protocollo passa da bidirezionale stateful a request/response — sparisce `Mcp-Session-Id`, i server remoti possono girare su infrastruttura serverless/edge. OAuth/OIDC rafforzati, extension versionate per Apps e Tasks. Rollout in corso sui prodotti Claude, incluso Claude Code — vedi [10.2b](./10-mcp.md#102b-spec-mcp-2026-07-28-core-stateless). |
| 4 ago 2026 | **v2.1.221** | **Focus view VS Code**: toggle (`Ctrl+Alt+F`) che nasconde l'attivita' dei tool dietro un riassunto per-turno espandibile — vedi [17.1](./17-ide-surface.md#171-vs-code). Sandbox credential masking (`mode: "mask"`) su Linux/WSL: comandi sandboxati leggono una copia sentinella del file, il proxy sostituisce il valore reale in uscita. Background sessions ora committano/pushano sempre per preservare il lavoro, aprendo una draft PR solo se serve. Fix sicurezza: bypass permessi Bash via regex zsh in `[[ ]]`, gestione quote PowerShell su Windows. |
| 4 ago 2026 | **v2.1.222** | **Rimosso `/ultraplan`**: la feature di planning in cloud (lanciata v2.1.91, apr 2026) e' stata eliminata senza sostituto dedicato — vedi [15.1](./15-ultraplan-ultrareview.md#151-ultraplan--rimosso-da-v21222). Fix sicurezza: sessioni worktree-isolated potevano eseguire comandi git distruttivi contro il checkout principale; hook PreToolUse in background agent potevano bypassare le restrizioni sui tool. |
| 6 ago 2026 | **v2.1.223** | **`/review` torna alias di `/code-review`**: revisiona diff corrente o PR (`/code-review <level> <pr#>`), inverte la scelta single-pass di v2.1.202 — vedi [03](./03-slash-commands.md#31-tabella-completa). Wildcard `"owner/*"` per marketplace allow/blocklist. `/teleport` hint nelle sessioni cloud. Fix sicurezza: padding tab/Unicode nei permission prompt, `import()` dinamico nei workflow script fuori sandbox, `bypassPermissions` che ignorava policy org. |
| 7 ago 2026 | **v2.1.224** | **Ambienti self-hosted** (beta, Team/Enterprise): `claude self-hosted-runner` sposta le sessioni web/mobile/desktop dall'infrastruttura cloud Anthropic a macchine o container del team, in modalita' fixed o on-demand — vedi [13.7b](./13-routines-cloud.md#137b-self-hosted-runner-beta-da-v21224-7-ago-2026). **Cross-session messaging** (`SendMessage` + `ListAgents`): le sessioni Claude Code indipendenti possono scambiarsi messaggi tra loro, su una macchina, tra macchine o verso il web via Remote Control — vedi [17.6](./17-ide-surface.md#remote-control). Installazione plugin da archivio zip via HTTPS (senza git/npm, pinning SHA-256). Rimosso il tetto di 200 subagent per sessione. |
| 8 ago 2026 | v2.1.225 | Warning di spesa gateway con dettaglio limite/reset. Prompt di trust workspace per `claude agents` su cartelle non fidate. Fix: token 401 transitori su replacement OAuth, MCP OAuth su macOS dopo timeout keychain, cronologia Remote Control rotta dopo compaction, messaggi cross-session rimasti in coda senza scadenza in sessioni headless. |
| 8 ago 2026 | v2.1.226 | Bug fix e miglioramenti di affidabilita'. |
| 9 ago 2026 | — | **Auto mode diventa default** per Pro, Max e Team dal 14 agosto: sostituisce `manual` come permission mode di partenza per le nuove sessioni. Il classifier ha bloccato l'89% delle azioni pericolose in test interni (1.053 tester paganti) contro il 13,6% della revisione manuale. Enterprise, API e provider cloud (Bedrock/Vertex/Foundry) restano opt-in — vedi [4.3](./04-modalita-permessi.md#43-auto-mode-da-v2183-default-promaxteam-da-14-ago-2026). |
| 10 ago 2026 | v2.1.227 | Fix: feature flag valutati senza il tier di abbonamento su login token scaduto (falso prompt upgrade Fable per utenti Max), comandi Bash falliti sotto `claude-code-action` con `allowed_non_write_users` su GitHub-hosted runner, `/tui` che ripristinava conversazioni riportate indietro (`rewind`) a prima del primo messaggio. Menu slash command: solo la riga selezionata resta blu, i caratteri corrispondenti sono in bold invece che ricolorati. Riduzione stall dell'event loop su suggerimenti file-not-found e controlli dimensione at-mention. |
| 11 ago 2026 | v2.1.228 | Fix: sessioni interattive che smettevano di ridisegnare per un raro errore di layout, `git`/Git Bash non trovato su Windows se lanciato dalla cartella padre, `/tui` che tornava a un modello precedente, cross-session messaging senza inbox dopo install/upgrade, self-hosted runner che fallivano se l'hook `checkout` falliva su repo inutilizzati, cleanup sessione che cancellava contenuti nella memory folder del progetto. `Write` puo' ora sovrascrivere file senza lettura preventiva (come `Edit`). |
| 12 ago 2026 | v2.1.229 | Documentato `claude remote-control --continue` per riprendere sessioni recenti. Aggiunto supporto hook Claude Code lato server per sessioni self-hosted runner, keepalive SSE sul gateway streaming, sorgenti `command` nei plugin marketplace (ri-risolte a ogni sessione). `ListAgents` marca ora le sessioni Remote Control disconnesse come `offline` e quelle cloud come `cloud`. Fix vari su streaming, crash su tool call con valori non-string, MCP OAuth, Claude Code Review workflow. |
| 13 ago 2026 | v2.1.231 | Fix: MCP OAuth che falliva il sign-in per redirect URI mismatch su client OAuth pre-registrati (es. Slack). |
| 13 ago 2026 | **v2.1.232** | **Cross-session messaging con mention `@nome-sessione`**: basta digitare `@` nel prompt per raggiungere un'altra sessione, `SendMessage` recapita subito se il nome e' univoco — vedi [17.6](./17-ide-surface.md#remote-control). **Subagent forking on by default**: `subagent_type: "fork"` eredita conversazione e prompt cache complete, agent non-teammate in sessioni interattive girano ora in background di default — vedi [8.5](./08-subagents.md#85-forking-di-sessione). Aggiunto supporto GitLab nei plugin marketplace (URL bare `gitlab.com`, redazione token `glrt-`/`gloas-`/ecc.), alias settings `additionalMarketplaces`/`allowedMarketplaces`, Fable 5 di nuovo disponibile come advisor per le org con accesso. Fix sicurezza: bypass permessi PowerShell su parametri che scrivono variabili, bypass Windows via symlink Cygwin-style in Git Bash, trust ereditato da repo git annidati. |
| 14 ago 2026 | v2.1.233 | Estensione integrazione GitLab: URL merge request in `--worktree` e agents view, marketplace plugin, redazione token (`glrt-`, `gloas-`, `glptt-`, ecc.). Setting opt-in `forward_user_identity` per l'apps gateway. Supporto memory cgroup per comandi Bash su Linux. Fix: sessioni cloud segnate perse allo shutdown, connessioni MCP v2 che si riaprivano all'infinito, hook Notification per i permission prompt, sessioni idle al 100% CPU su Linux, alias skill bundled che segnalavano "Unknown command", bypass permessi PowerShell/Git Bash su Windows. |
| 17 ago 2026 | v2.1.234 | Continuazione automatica della sessione al reset dei limiti d'uso (configurabile da `/config`). Badge merge request GitLab in footer/statusline. Nuova env var `CLAUDE_CODE_PROJECT_DIR_NAME`, keybinding `selection:clear`. Hardening sicurezza: rifiutati i path Windows NT-namespace (`\??\`) su letture remote, session restore, include di CLAUDE.md. Skill `claude-api` ridotta da ~200k a ~25k token di contesto. Fix: risposte di permesso session-scoped perse nei prompt di subagent in background, crash su risposte API malformate, rallentamenti di rendering markdown con Unicode insoliti. |
| 18 ago 2026 | v2.1.235 | Setting opzionale `spellcheck` (aspell/hunspell/ispell). Fix: invalidazione prompt cache su disconnessione language server, allineamento liste markdown annidate in profondita', comportamento campo permission prompt con Shift+Tab. Migliorati uso memoria/CPU delle sessioni cloud in background e i dialoghi di permesso. |
| 19 ago 2026 | v2.1.236 | Nuova env var `ANTHROPIC_DEFAULT_MODEL` per fissare il modello di partenza delle nuove sessioni (il pick da `/model` continua a prevalere e persiste). `notify_when_idle` per `SendMessage` cross-session. Regole wildcard read-deny con precedenza nel sandbox macOS. Fix: fallback permanente del fullscreen renderer, rendering del model picker, vari problemi di cross-session messaging e Remote Control. |
| 20 ago 2026 | v2.1.237 | Nuovo output style built-in **"Concise"**: Claude va dritto ai risultati senza preamboli ne' narrazione, selezionabile da `/config` → Output style. Fix: prompt caching per sessioni con LLM gateway o base URL custom. |
| 20 ago 2026 | v2.1.238 | Setting `keybindingFlavor` per keybinding stile readline (cancellazione parola). `headersHelper` nei plugin marketplace per generare header HTTP dinamici su catalog/archive fetch. `claude self-hosted-runner --defer-shutdown-max-min` per shutdown graduale preservando le sessioni attive. Opzioni `--proxy-authorization-command`/`--proxy-authorization-file` per proxy di egress. Fix: memory leak non limitato nelle sessioni interattive lunghe, output style custom che tornavano al default a meta' sessione, vari fix MCP/permission/Remote Control. |
| 21 ago 2026 | v2.1.239 | Release ampia: le stime di costo includono ora il premium 1,1x per workspace data-residency US-only, `/claude-api upgrade` per migrare progetti Python dall'SDK `anthropic` 0.x a 1.x, plugin sincronizzati da claude.ai mostrati come `name@synced` nelle sessioni cloud, supporto Alpine/musl per paste immagini/clipboard/cattura audio native. Numerosi fix: streaming Bedrock dietro proxy, avvio bloccato con proxy HTTPS + profilo SSO, memoria di WebFetch su pagine scadute, resume di sessioni cloud fuori da plan mode dopo restart worker, form MCP, riconnessione server MCP remoti. |
| 22 ago 2026 | v2.1.240 | Bug fix e miglioramenti di affidabilita'. |
| 23 ago 2026 | v2.1.241 | Bug fix e miglioramenti di affidabilita'. |
| 24 ago 2026 | v2.1.243 | Breakdown per loop in `/usage` (run count, token, ultima esecuzione). Setting `modelPicker` per curare la selezione modelli con etichette custom. TTL prompt cache configurabile per mantenere cache di 1 ora sulle conversazioni principali. Setting `modelPricing` per tariffe contrattuali org nei display costo. Sign-in keyless in `/login` per org senza supporto API key. Riga "Skipped sources" in `/status` per i managed settings non applicati. Fix: MCP server remoti in sessioni non interattive ora si riconnettono o segnalano fallimento esplicito, auto mode dopo compaction. |
| 25 ago 2026 | v2.1.245 | Fix critico: crash all'avvio su distro Linux con glibc 2.44 (Arch, CachyOS, Fedora Rawhide). |
| 25 ago 2026 | v2.1.246 | Tab dedicato al classificatore auto mode in `/permissions` (regole visibili e modificabili). Warning all'avvio per regole Bash wildcard che matchano opzioni prima del subcommand. Durata del turno mostrata accanto all'orario di completamento. Fix: rallentamento severo del transcript su righe singole molto lunghe (stringhe base64), scrolling erratico in fullscreen dopo resize del terminale, sessioni in background che non si aprivano dopo 45s con directory di partenza cancellata. |
| 26 ago 2026 | v2.1.247 | Tool `SendFeedback`: Claude prepara una bozza di feedback report da rivedere e inviare via `/feedback` (disattivabile con `feedbackDrafts`). `/claude-api cost-optimize` per profilare la spesa API di un progetto esistente e lavorare sulle leve di costo (caching, token hygiene, batch, effort, scelta modello). Auto-compact di Sonnet 5 esteso alla finestra 1M piena (~967K invece di ~934K token). Fix: sub-agent che morivano su un 404 al primo tentativo di modello, overflow della conversazione da output hook/agent molto grande, vari fix tastiera/terminale. |
| 27-28 ago 2026 | **v2.1.248** | **Flag `--restricted`** (o `CLAUDE_CODE_RESTRICTED=1`): nuova modalita' lock-down che rimuove i tool built-in di esecuzione comandi/codice e `WebFetch` (salvo elenco esplicito in `--tools`), confina i tool file alla working directory, rifiuta `bypassPermissions` e ignora i settings utente/progetto/locali — pensata per sessioni CI o contesti non fidati. `experimental.cacheTtl` nel frontmatter agent per il TTL della prompt cache per-agente. Cross-session messaging (`SendMessage`/`ListAgents`) esteso a sessioni sulla stessa macchina su Bedrock, Vertex e Foundry. Fix sicurezza: `/ultrareview` non carica piu' su cloud file tipo `.env`/`.tfvars` non committati o backup/copie temporanee di credenziali (`key.pem.tmp`, `id_rsa.swo`). Fix: cache miss orario nelle sessioni lunghe dopo refresh OAuth, sessioni Desktop/Cowork cancellate dopo 30 giorni (nuovo `desktopSessionCleanupPeriodDays`). |
| 28 ago 2026 | v2.1.250 | Bug fix e miglioramenti di affidabilita'. |
| 28 ago 2026 | **v2.1.251** | **Hook `PreModelSwitch`/`PostModelSwitch`**: bloccano, confermano o annotano un cambio di modello a runtime — vedi [7.6](./07-hooks.md#premodelswitch--postmodelswitch-da-v21251). `SessionStart` di tipo resume riceve ora anche staleness della sessione e stima del costo di re-cache. Streaming live dei tool call di un subagent in foreground verso Remote Control. Spend limit bar in `/usage` e riga prompt-cache per-sessione in `/cost`. Ampi fix di sicurezza sui tool file (symlink post-permesso), path dei comandi plugin, path del Workflow tool e regole `Read(...)` su Glob/Grep. |
| 31 ago 2026 | v2.1.252 | Bug fix: comandi Bash falliti su alcuni Mac, "always allow" non salvato in progetti nuovi, sessioni Remote Control bloccate dopo il completamento di un tool, notifiche di task in background troppo grandi che superavano il limite API. |
| 1 set 2026 | **v2.1.257** | **Claude Fable 5.1** (`claude-fable-5-1`) diventa il modello Fable di default — vedi [5.7](./05-fast-mode-1m-context.md#fable-51--nuovo-modello-fable-di-default-da-v21257). **Regola "Containment Escape"** in auto mode contro fetch di credenziali da metadata cloud, egress evasion e cross-tenant reach — vedi [4.3](./04-modalita-permessi.md#regola-containment-escape-v21257). Setting `timeFormat`/`timeZone` per l'orario di fine turno e i timestamp del transcript. `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` per forzare il modello su tutti i subagent. Release enorme: decine di fix su Remote Control, MCP, sandbox, `claude agents`, VS Code extension. |
| 1 set 2026 | v2.1.258 | Fix: avvio bloccato su macOS 12 Monterey (regressione da 2.1.255), sessioni remote/schedulate che fallivano con errore "user messages must have non-empty content". |
| 2 set 2026 | v2.1.259 | Setting `managedMcpServers` per fornire server MCP HTTP/SSE gestiti dall'organizzazione a tutti gli utenti. Flag `--permission-prompts none` per operativita' unattended: nega automaticamente i prompt di permesso mantenendo attiva la modalita' impostata (utile su host headless). Fix: sessioni concorrenti che si sovrascrivevano a vicenda le modifiche a `~/.claude.json`, conversazioni rifiutate di nuovo dopo un primo rifiuto del thinking, invalidazione della prompt cache durante il refresh dei token OAuth. Rafforzata la regola "Containment Escape" in auto mode. |
| 3 set 2026 | v2.1.260 | **Diff panel in fullscreen mode**, apribile con `/diff`, mostra le modifiche non committate mentre Claude edita il codice — vedi [3.1](./03-slash-commands.md#31-tabella-completa). `/reload-plugins` disponibile in sessioni headless; `/advisor` accessibile in modalita' testuale su desktop e headless. Fix: pattern di permesso file con parentesi scartati come invalidi, revert della modifica alle regole `Read()` deny introdotta in v2.1.259 (era troppo restrittiva). Estesa la rilevazione di comandi `rm -rf` pericolosi. |
| 4 set 2026 | **v2.1.261** | **`/skill-doctor`**: nuovo comando diagnostico che individua le skill caricate ma mai invocate nella sessione e il loro costo di context — vedi [9.1](./09-skills.md#91-bundled-skills-sempre-disponibili). Nuovi settings `bashOutputMaxChars`/`taskOutputMaxChars` per alzare fino a 128K caratteri l'output inline di comandi prima che venga scritto su file. Nuovo flag `--append-subagent-system-prompt-file` per system prompt di subagent troppo lunghi per la CLI. `/status` mostra ora eventuali problemi di caricamento delle policy organizzative. Ampi fix su Remote Control (permission mode e spinner non aggiornati), gestione sessioni (tool call paralleli, preservazione del context al resume) e compatibilita' con proxy TLS-inspecting. |
| 6 set 2026 | v2.1.263 | Bug fix e miglioramenti di affidabilita'. |
| 8 set 2026 | v2.1.265 | Attributi telemetria `user.email`/`user.groups` per sessioni gateway. `--plugin-dir` accetta ora una cartella di piu' plugin (auto-caricati tutti i figli). Tetto di 1 GB sui risultati di tool salvati su disco. Fix: cache dei tool list/system prompt dei subagent al resume, parsing di `/model opusplan[1m]`, bypass di validazione sul path dei plugin via symlink, fallback trasporto MCP HTTP+SSE, permessi file su Windows AppContainer. |
| 8 set 2026 | v2.1.266 | Fix critico: revert della regressione 2.1.265 che forzava il sign-in gateway cloud (`CLAUDE_CODE_USE_GATEWAY`) anche con API key o header custom configurati. |
| 9 set 2026 | v2.1.267 | Setting `maxEffortLevel` per un tetto all'effort su tutti i provider (Bedrock, Vertex, Foundry). Flag `--system-prompt-snapshot off` per rendering fresco del system prompt. Fix: task schedulati Cowork che fallivano per requisiti di sandboxing, `/context` che appariva vuoto su mobile, retry su credenziali AWS/Google scadute. |
| 10 set 2026 | v2.1.268 | Pricing gateway per le Claude apps via `pricing:` in `gateway.yaml`, managed setting `gatewayInternalNetworks`. `claude self-hosted-runner --remove-session-state`. Fix: timeout WebFetch che restava bloccato all'infinito (ora fallisce dopo 300s, override con `CLAUDE_CODE_WEBFETCH_DEADLINE_MS`), CPU alta su sessioni idle lunghe, sessioni cloud che perdevano i file dopo 6 ore (ora persistono fino a 24h). |
| 11 set 2026 | **v2.1.269** | **`claude plugin eval`**: nuovo comando per eseguire la eval suite di un plugin con risultato riproducibile e punteggio (report JSON/HTML) — vedi [11.3](./11-plugins-marketplace.md#claude-plugin-eval-testare-un-plugin-con-risultati-riproducibili-da-v21269). **`/output-style [name]`** per elencare e cambiare output style anche da Remote Control e sessioni headless. Diff dei file modificati incluso nel risultato del tool Bash (`bashEditDiffEnabled`). `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` (1-256) per il limite di agent concorrenti nei Dynamic Workflows. VS Code: agent map con card e transcript per-agente, dialog dedicati per hook e permission rules. |
| 12 set 2026 | v2.1.270 | Fix: comandi git read-only in Bash che chiedevano permesso inaspettatamente in sessioni aperte da tempo. |
| 14 set 2026 | **v2.1.271** | Fast mode esteso alle sessioni **Remote** (cloud e self-hosted runner): si applica l'impostazione fast mode dell'host, o `/fast` digitato in sessione dove l'organizzazione lo consente — vedi [13.7b](./13-routines-cloud.md#137b-self-hosted-runner-beta-da-v21224-7-ago-2026). Nuovo `allowed_domains` per-comando su Bash, PowerShell e Monitor in auto mode con sandboxing: solo gli host che servono a quel comando vengono aperti, gli altri sono rifiutati. Mouse support nel pannello `/config` in fullscreen. `claude self-hosted-runner --drain-marker-file <path>`. `omitClaudeMd` in agent frontmatter/`--agents` JSON per far girare subagent custom/plugin senza i CLAUDE.md di user/project/local. |
| 15 set 2026 | v2.1.272 | Bug fix e miglioramenti di affidabilita'. |
| 16 set 2026 | v2.1.273 | Sessioni **Remote Control** forkabili in sessioni locali in background, preservando lo stato e liberando la UI — vedi [17](./17-ide-surface.md#remote-control). Notifica quando un server MCP si disconnette a meta' sessione e la riconnessione fallisce, con diagnostica `/mcp`. |
| 17 set 2026 | v2.1.274 | Avviso visibile quando la memoria e' a livello critico, con passi per liberarla o riavviare in sicurezza. Fix: sessioni che entravano in loop su errori 400 "unexpected tool_use_id"; transcript che ora si autoripara o mostra un errore chiaro su `/rewind`. |
| 17 set 2026 | **v2.1.275** | **Sync skill/plugin da claude.ai al terminale**: skill e plugin abilitati sull'account claude.ai si sincronizzano nelle sessioni CLI loggate con lo stesso account, opt-out via `syncClaudeAiSkills: false` / `syncClaudeAiPlugins: false` — vedi [9.2b](./09-skills.md#92b-sync-skill-da-claudeai-al-terminale-da-v21275) e [11.4b](./11-plugins-marketplace.md#114b-sync-plugin-da-claudeai-al-terminale-da-v21275). Account collegato mostrato nel sign-in gateway Claude apps, con conferma prima di salvare le credenziali. Tasto "invia subito" (`ctrl+enter` / `ctrl+x ctrl+s`) per interrompere il turno corrente e inviare tutti i messaggi in coda. `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` per limitare l'attesa dei server MCP al primo turno non interattivo. |
| 17 set 2026 | — | **Projects redesign**: nuova esperienza "Projects" in beta, annunciata sul blog Anthropic — una conversazione persistente in cui Claude fa da coordinatore, delega il lavoro a thread paralleli con memoria condivisa e una libreria comune di file/artifact, e assembla il risultato finale; steering possibile anche da telefono. Beta da oggi per un gruppo selezionato di utenti Pro/Max con sessioni cloud e senza progetti esistenti su web/desktop, rollout esteso nei prossimi giorni poi a Team/Enterprise — vedi [12.18](./12-agent-teams.md#1218-projects-redesign-da-cartella-a-conversazione-beta-17-set-2026). Fonte: [Anthropic blog](https://claude.com/blog/projects-redesigned). |
| 18 set 2026 | v2.1.276 | Fix critico: revert della regressione 2.1.275 che rompeva ogni richiesta con errore `400 ... Input tag 'advisor_20260301'` quando `ANTHROPIC_BASE_URL` punta a un proxy o gateway. |
| 18 set 2026 | **v2.1.277** | **Supporto nativo ad AGENTS.md**: nei progetti senza CLAUDE.md, Claude Code legge ora automaticamente AGENTS.md — lo standard cross-tool gia' usato in decine di migliaia di repo condivisi tra piu' agenti AI — al posto del vecchio workaround manuale via `@AGENTS.md`; file preferito configurabile da "Project instructions" in `/config`, non ancora su Bedrock/Vertex/Foundry — vedi [6.2](./06-claude-md-memory.md#agentsmd-interop-nativo-da-v21277). `CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY=1` per gateway Claude apps con egress via forward proxy; mappa opzionale `headers:` sugli upstream gateway per header statici verso il proxy. Notifiche di aggiornamento task in background quando un pannello come `/tasks` e' aperto. Release enorme: oltre 80 fix su sessioni, MCP, editing file, plugin, VS Code, Claude Code on the web e Claude Tag. |
| 19 set 2026 | v2.1.278 | Auto mode per utenti Claude API/Enterprise e su Bedrock/Vertex/Foundry/gateway passa di default al classificatore lato server, non piu' fatturato per l'overhead di classificazione (`CLAUDE_CODE_AUTO_MODE_SERVER=0` per l'opt-out su Bedrock/Vertex/Foundry/gateway); avviso in caso di fallback fatturato. Nuova riga "Auto mode server" in `/status`. |
| 22 set 2026 | **v2.1.280** | **Claude Opus 5.5** diventa il nuovo modello Opus di default in Claude Code — 1M context, $4/$20 per MTok (cache read $0.20/MTok, -60%), output oltre il 30% piu' veloce e il 40% piu' economico di Opus 5; su Pro e Team Standard il modello di default passa da Sonnet a Opus, allineandosi a Max/Premium/Enterprise — vedi [05.10](./05-fast-mode-1m-context.md#510-claude-opus-55-da-v21280). Aggiunto supporto mouse a piu' liste in fullscreen e `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` per il cap sulla lunghezza delle description dei tool MCP. Release enorme di fix su auto mode, dialog, MCP, subagent e sessioni Remote/cloud. |
| 23 set 2026 | v2.1.281 | Gateway Claude apps: `assume_role` e `guardrail: {id, version}` sugli upstream Bedrock (IAM STS, Amazon Bedrock guardrails), `telemetry.resource_attributes` per label fisse. Nuovo `"attribution": false` in `settings.json` per nascondere le righe di attribuzione su commit/PR. MCP URL-mode elicitation per flussi browser-based. Fix su crash nei retry di richieste API, turni che ignoravano `--max-turns`, sessioni riprese che reinviavano turni in forma alterata rompendo il prompt cache. |
| 24 set 2026 | v2.1.282 | `maxProseWidth` per limitare la larghezza del testo prosa nei terminali wide mantenendo tabelle e code block a larghezza piena. Avviso di avvio con elenco delle variabili di telemetria ignorate/disabilitate nei file di settings. `allowClaudeInChromeWithManagedMcp` per eseguire `claude --chrome` con `managed-mcp.json` esclusivo. Fix su errori 400 con risultati di web search non decifrabili, sessioni riprese che reinviavano messaggi precedenti in forma alterata, extended thinking scartato con slash command immediati. |
| 25 set 2026 | — | **Graceful wrap-up al limite delle 5 ore**: quando il turno in corso viene interrotto dal limite di sessione, Claude Code prova ora a trovare un punto di arresto pulito invece di tagliare a meta' una modifica — usa una piccola quota fissa presa dal limite *settimanale* per finire l'edit in corso, far passare i test e lasciare una nota su cosa resta da fare. Su Pro disponibile una volta a settimana, su Max e Team Premium a ogni limite di sessione raggiunto (quota permettendo) — vedi [1.4](./01-snapshot.md#14-pricing-semplificato). Fonte: [@ClaudeDevs](https://x.com/ClaudeDevs/status/2103561342057943314). |
| 25 set 2026 | v2.1.283 | `/doctor prompt-audit` per individuare pattern di prompting scritti per modelli piu' vecchi in CLAUDE.md, skill, agent e comandi. Setting `availableModelsMatch: "exact"` e `deniedModels` per bloccare release di modelli non esplicitamente elencate. Header opt-in `x-claude-code-prompt-id` per il raggruppamento richieste lato gateway LLM. Oltre 90 fix su MCP, plugin, vim mode e dialog dei permessi. |
| 28 set 2026 | **v2.1.284** | **Claude Sonnet 5.5** (`claude-sonnet-5-5`) diventa il nuovo modello Sonnet di default sulla Claude API e in Claude Code — 1M context nativo, stesso pricing di Sonnet 5 ($2/$10 per MTok, cache read $0.20/MTok), output oltre il 30% piu' veloce con meno token/tool call per task, cyber safeguard equivalenti a Opus 5 (prima volta su una Sonnet) e watermarking invisibile del testo — vedi [05.11](./05-fast-mode-1m-context.md#511-claude-sonnet-55-da-v21284). Aggiunta risposta "si', ma richiedimelo di nuovo" al prompt di auto mode per letture fuori dalla working directory, importi in dollari nella spend limit bar di `/usage`, `/mcp reconnect all` per riconnettere in blocco i server MCP falliti. Release enorme di fix su stream di risposta danneggiati, errori "Prompt is too long" persistenti e vim mode. |
| 28 set 2026 | — | **`/claude-api build-eval` e `/claude-api hillclimb`**: la skill ufficiale `claude-api` guadagna due workflow per costruire una eval che rispecchia il lavoro reale in produzione e poi migliorare l'applicazione (system prompt, skill, tool description, modello, effort) un cambiamento alla volta, verificando su un held-out set che il miglioramento non sia overfitting — vedi [9.1b](./09-skills.md#91-bundled-skills-sempre-disponibili). In un caso citato da Anthropic l'accuratezza su un benchmark di supporto clienti sale dal 74,4% al 98,9% con il costo per ticket sceso da 4,6 a circa 1 centesimo. Fonte: [Anthropic](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) · [@ClaudeDevs](https://x.com/ClaudeDevs/status/2104676099083190435). |
| 29 set 2026 | v2.1.285 | `claude --desktop` per aprire la desktop app dalla CLI sulla working directory corrente o su una sessione (`--continue`/`--resume <id>`). `claude plugin configure <plugin>` per leggere/impostare le opzioni di un plugin. Setting gestito `allowedProviders` per limitare quali provider API una macchina puo' usare. Nuove env var `CLAUDE_CODE_DISABLE_WEB_FETCH` e `CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES`. Release enorme di fix su plugin/marketplace, MCP, Remote Control, Artifact tool, `/ultrareview` e VS Code. |
| 30 set 2026 | v2.1.286 | Contatore "2 di 5" quando piu' permission prompt si accumulano in coda, supporto mouse per le righe "N more" delle liste in fullscreen. Migliorata la commit guidance: se progetto o skill utente includono una skill `verify`, Claude la esegue prima di committare (tranne per commit solo docs/test). VS Code: bookmark per salvare e tenere a vista le risposte di Claude, tracking delle domande poste con relative risposte. Release enorme di fix su resume/continue, errori API 400, sessioni cloud che non si risvegliavano, spend meter, login macOS, retry dei modelli e disconnessione Remote Control su policy org. |
| 1 ott 2026 | **v2.1.287** | **Claude Mods**: i plugin possono includere un *hooks module* JS/TypeScript che aggancia funzioni a eventi del harness (`session.start`, `tool.call`, `command.run`, `ui.render`, ...), con accesso a un'API dei mod (`$`) per disegnare interfaccia, registrare comandi, chiamare un modello o mantenere stato — un layer programmabile oltre gli hook JSON dichiarativi, vedi [11.1b](./11-plugins-marketplace.md#111b-claude-mods-plugin-con-hook-a-funzione-da-v21287). Bundlato il primo mod ufficiale **"You should know"** (`/plugin enable cc-plugin-you-should-know@builtin`), side-agent opt-in che segnala cose perse da utente/Claude. Filtro `n:<text>` in Agent View per nome sessione/task. Supporto URL prompt da server MCP (protocollo 2025-11-25, flussi di sign-in). Fix: timeout riconnessione Remote Control (30s invece di attesa indefinita), fast mode disattivato in sessioni remote con agent ownership, notifiche hook duplicate per script mancanti, controlli modello Bedrock/Vertex che ignoravano `availableModels`, safeguard `rm` perse con redirection particolari, accessibilita' screen reader su piu' dialog. |
| 2 ott 2026 | v2.1.288 | `$.ui.selection()` per i mod legge il testo selezionato in fullscreen e la riga di trascrizione associata. `gh api` integrato nelle sessioni cloud senza GitHub CLI. Ctrl+F in Agent View per cercare sessioni per nome (Alt+↑/↓ per saltare tra gruppi). Flag `--max-findings <n>\|all` per `/code-review`. Recovery con Up dopo Ctrl+C sul prompt (testo e immagini incluse). Prompt di ri-autenticazione OAuth quando un server MCP richiede scope aggiuntivo a meta' tool call. Fix: timeout API a meta' risposta ripresi da sessioni non interattive e subagent, "Prompt is too long" risolto con auto-compacting ulteriore, `--resume` che perdeva file e contesto, session titles/memory recall/hook rotti su Mantle o dietro gateway, safeguard `rm` perse in alcuni edge case, MCP tool call duplicate su risultati oltre 16 MB. |
| 3 ott 2026 | v2.1.289 | API mod: `agent.spawn` per le teammate, un id agente unico tra gli hook event dei plugin, stati idle/waiting in `$.agent.list()`. Fix: deny/ask su comandi shell composti non piu' persi dopo l'approvazione di un mod su macchine managed, freeze del terminale su `<script>` non chiusi annidati, deny `Read` non applicate su symlink @-mentioned, `plugin list/eval/update` con copie stale di plugin da cartella locale, mod non caricati alla prima sessione dopo upgrade, deny/ask Bash persi con variabili d'ambiente espanse davanti al comando sotto sandbox auto-allow, oltre una dozzina di freeze/crash su pannelli e band dei mod. |
| 5 ott 2026 | v2.1.290 | API mod: `serverToolUses` nel risultato di `turn.step`, `agentId` nell'evento `tool.check` per distinguere i permessi dei subagent, `ceiling` per il livello di approvazione richiesto da un'organizzazione, tipi `ThemeKey`/`Color` per i pannelli, `gatingHooks` in `claude plugin validate --json`. Pulsante Deny nella pagina di sign-in del gateway Claude apps. `claude attach <name>` e `claude logs <name>` accettano ora parte del nome sessione al posto dell'id. Release enorme (120+ fix): proxy/gateway, sessioni lunghe con centinaia di immagini, subagent ripresi che perdevano thinking/prompt cache, WebFetch che troncava silenziosamente pagine oltre 100.000 caratteri, crash su liste/quote annidate migliaia di livelli, `/rewind` che non elencava un prompt inviato a meta' turno, scheduled task che non tornavano al resume, plan mode che lasciava al classificatore auto mode l'approvazione di tool connector non read-only. |
| 6 ott 2026 | v2.1.291 | Fix di due regressioni: risposte ai permission prompt perse nelle sessioni cloud (introdotta da 2.1.290), ultimi messaggi di sessione persi in chiusura (introdotta da 2.1.288). |
| 6 ott 2026 | v2.1.292 | `claude plugin install --marketplace <source>`. Parametro `effort` sullo strumento Agent (vedi [8](./08-subagents.md)). `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` per allungare il backoff sugli errori 529. Fix di sicurezza: approvazioni da hook PreToolUse e auto mode che bypassavano il prompt dei permessi sulle letture di file via rete UNC. Fix: `NO_PROXY` ignorata dalle richieste API di Claude Code quando e' impostata `HTTPS_PROXY`; `rm -rf` non riconosciuto come pericoloso su alcune varianti Windows del percorso home; comandi in background non piu' fermati 5 secondi dopo il risultato finale nelle run one-shot `claude -p`. |
| 7 ott 2026 | **v2.1.293** | **Claude Haiku 5.5** (`claude-haiku-5-5`) diventa il nuovo modello Haiku di default sulla Claude API — 1M context, $0,10/$0,50 per MTok (oltre i 100K prompt $0,50/$2,50), circa il 75% piu' economico in esercizio di Haiku 4.5; prima Haiku con effort regolabile, pensata per sub-agent, riassunti, classificazione e compaction affiancata a Opus 5.5/Sonnet 5.5 — vedi [05.12](./05-fast-mode-1m-context.md#512-claude-haiku-55-da-v21293). Nuovo `agentType` nel payload `subagentStatusLine`; `isDeferred` per `$.tool.register` nei mod. Fix: azioni pre-compaction trattate come completate dopo la compaction stessa; memory leak sulle connessioni MCP HTTP; messaggio in coda perso quando `←` mette la sessione in background. Revert del cambio al messaggio di diniego auto mode di 2.1.281. |
| 8 ott 2026 | v2.1.294 | Fix: hook `prompt`/`agent` scritti come istruzioni (es. "Blocca i comandi che...") che permettevano cio' che avrebbero dovuto bloccare; valutazione degli hook `prompt` su Stop/SubagentStop migliorata per ridurre gli arresti anticipati di Claude. |
| 8 ott 2026 | **v2.1.295** | **`onFailure: "block"`** per gli hook `command`/`http` (vedi [7.5](./07-hooks.md)): un hook che non parte, va in timeout o esce con un codice inatteso blocca ora l'azione invece di lasciarla passare come "non-blocking" di default. Program Status Protocol (OSC 7501) per i terminali che lo supportano. Release enorme (120+ fix): cache MCP remoto che restava disconnessa dopo un'interruzione, `claude -p` che perdeva risposte precedenti quando un lavoro in background apriva un altro turn, tool search cap alzato a 16.384 caratteri (da 2.048), subagent limitati a 32 skill precaricate dal campo `skills`. |
| 9 ott 2026 | v2.1.296 | `autoCompactWindow` in frontmatter dei subagent/`--agents` per far auto-compattare un subagent prima della conversazione principale. `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` per forzare un singolo modello su tutti gli agenti di un workflow. `CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS` per allungare il backoff massimo sugli errori 529. Opzione `allow_large` sul Read tool per leggere file di testo grandi in una sola chiamata. Limite description tool MCP alzato a 4.096 caratteri (da 2.048); cache read di Sonnet 5.5 scesa a $0,10/MTok (da $0,20). Release enorme di fix: hook `PreToolUse` managed con `"continue": false` che terminava l'intero turno, subagent ripresi informati di un rifiuto dell'utente mai avvenuto, prompt dei permessi PowerShell oltre 1 KB (soglia alzata a 32 KB), falle nella redazione dei secret in transcript/debug log. |
| 14 ott 2026 | v2.1.299 | Idle compaction nel terminale: conversazioni oltre 200K token ferme per circa 54 minuti vengono compattate prima che la cache di un'ora scada (soglia regolabile con `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`, disattivabile con `"idleCompaction": false`). `CLAUDE_CODE_DISABLE_FILE_MENTIONS` per ricevere solo i path degli @-mention invece dei contenuti. `/effort` e `/fast` in agent view impostano i default delle nuove sessioni; `/model`, `/effort`, `/fast` senza argomenti apre un picker. Nuovi warning su `/usage` per max effort, workflow, context sempre-attivo e risultati di tool grandi. Release da 131 fix su mod/hook, MCP, sandboxing, worktree, Remote Control, sessioni cloud, Windows, VS Code e Claude Tag. |
| 14 ott 2026 | v2.1.300 | Solo API per i mod (`virtualText` per decorazioni del prompt, hook `prompt.change`, `$.ui.view({ agentId })` per mostrare la transcript di un agente), attributi OpenTelemetry GenAI sugli span di trace, `/advisor` (feature gia' esistente da v2.1.98) estesa a Claude Platform su AWS. Force-kill dei comandi in background 1,5s dopo una richiesta di stop; rimossi `--sandbox`/`--no-sandbox` da `claude remote-control` (ora errore, usare `sandbox.enabled` nei settings). 59 fix su autocompact, hook SessionEnd, stato PR in `claude agents`, worktree e VS Code. |
| 15 ott 2026 | v2.1.301 | `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS` per il retry mode non presidiato. Motion `%` in vim mode. Nuovi attributi OpenTelemetry (`classifier_verdict`, `permission_mode`, `classifier_category`) sugli eventi `tool_decision`. |
| 16 ott 2026 | v2.1.302 | `CLAUDE_CODE_AUTO_MODE_MODEL` per scegliere il modello del classificatore auto mode lato client. Riga "Idle compaction" in `/config`. Fork subagent (gia' default in terminale) default anche su `claude -p`, Agent SDK, desktop app e VS Code (disattivabile con `CLAUDE_CODE_FORK_SUBAGENT=0`); i subagent in desktop app/VS Code girano sempre in background come nel terminale, mentre gli Agent call di un subagent girano ora in foreground di default. Notice su `/design-sync`/`/design-login` per la chiusura di Claude Design standalone (14 dic 2026). 43 fix, incluso un limite di 128 MB sulle immagini caricate dal Read tool. |
| 18 ott 2026 | v2.1.303 | Solo bug fix e miglioramenti di affidabilita', senza dettaglio ulteriore nelle note di rilascio. |
| 19 ott 2026 | v2.1.304 | `/auto-mode-setup` guida la configurazione di auto mode, disponibile anche su Bedrock/Vertex/Foundry e sessioni con telemetria disattivata; `/claude-api managed-agents-secure` confronta in sola lettura le impostazioni di un Managed Agent con la guida di sicurezza Anthropic. Avviso per utenti Pro/Max quando riprendere una conversazione inattiva consumerebbe una quota rilevante del limite delle 5 ore. Hook `settings.read` dei mod possono riscrivere i settings uniti, utile per un ceiling organizzativo imposto da un mod managed. Subagent in background su VS Code mostrati con una singola status line. 43 fix, tra cui `rm -r` su drive montati con lo stesso prompt di sicurezza di `rm -rf /Applications` e un `--worktree` che in uscita non elimina piu' silenziosamente worktree/branch con commit non pushati. |
| 20 ott 2026 | v2.1.305 | Setting `sandbox.allowNestedUserNamespaces` per far creare user namespace a comandi Linux sandboxed (richiesto da Chromium e rootless podman; nota: aggira anche le protezioni sui file della sandbox). `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS` per il retry mode non presidiato. Fix: tool search rifiutata da gateway/endpoint che rompeva ogni richiesta su Vertex/Bedrock (regressione 2.1.304); worktree in repository bare che partivano da HEAD locale invece del branch di default; `/effort`/`/autocompact` ignorati con nomi modello che differiscono solo per maiuscole o tag `[1m]`. Release enorme di fix su MCP, Remote Control, screen reader, self-hosted runner, Claude Tag e Code Review. |
| 21 ott 2026 | v2.1.306 | Fix: `claude -p` nelle sessioni cloud che segnalava "Not logged in" se avviato senza le variabili d'ambiente della sessione; errore API mascherato da falso "prompt is too long" con compaction superflua nelle sessioni con molti tool MCP. |
| 21 ott 2026 | v2.1.307 | Evento OpenTelemetry `claude_code.safety_event` per ogni tool call bloccata, confermata o rimandata da permessi, auto mode, hook o sandbox. Retry automatico (fino a due tentativi) sui tool call non parsabili prima di terminare il turno con errore. Timeout di 30 minuti di default per gli hook di checkout sui self-hosted runner (`--checkout-hook-timeout-min`). Code Review: `@claude review stop` (oltre a `off`/`pause`) per terminare un abbonamento `@claude review always`. Comando `/claude-api api-version`. Notice VS Code quando la dictation si interrompe da sola. Fix: subagent forkati informati di quale lancio e' il proprio, per evitare che si rifacciano a vicenda il lavoro. |
| 22 ott 2026 | v2.1.308 | Solo bug fix e miglioramenti di affidabilita', senza dettaglio ulteriore nelle note di rilascio. |
| 22 ott 2026 | v2.1.309 | Fix di sandbox su macOS/Linux: script di shell startup che girava fuori dalla sandbox, protezione dei file di config MCP. Cambi: `rm`/`rmdir` in bypass-permissions mode su desktop app/VS Code negati subito con un suggerimento di riscrittura invece di eseguire; `claude ultrareview` richiede ora workspace trust (`--trust-workspace` per gli script); `sed -i` passa dal prompt dedicato al prompt Bash standard. Fix vari su VS Code e sessioni cloud. |
| 23 ott 2026 | v2.1.310 | **Monitor tool** e i monitor dei plugin estesi anche a Bedrock, Vertex, Foundry e ai setup con telemetria/traffico non essenziale disattivati (bloccando anche li' gli sleep in foreground troppo lunghi — vedi [14 Loop & Monitor](./14-loop-monitor.md)). Permessi Enterprise per ruoli custom su Cloud sessions e Remote Control. Pulsante per caricare da file lo script di setup di un cloud environment. Una quarantina di fix. |
| 26 ott 2026 | v2.1.311 | `--hold-idle-file` e `--max-hold-min` per `self-hosted-runner` (mantiene una sessione idle mentre l'host segnala processi lasciati in esecuzione). `ultrathink` passa a effort `xhigh` su Opus 5.5, Sonnet 5.5, Haiku 5.5 e Fable 5.1 via Claude API. `DISABLE_COMPACT` nei settings file ora puo' solo disattivare la compaction. Fix: stalli di Write/Edit su modifiche grandi; subagent incapaci di usare tool MCP da server connessi in ritardo; hook `SubagentStop` che scattavano circa due volte al minuto invece che una sola a fine lavoro. |
| 27 ott 2026 | v2.1.312 | `oidc.user_id_claim` sul gateway Claude apps per identificare gli utenti tramite un claim diverso da `sub` (es. `oid` di Microsoft Entra ID). Click-to-send sul prompt accodato in fullscreen. Effort level nel model picker delle routine cloud. Editor Bash con syntax highlighting per lo script di setup degli ambienti cloud. Rimosso l'evento OpenTelemetry `claude_code.safety_event` (introdotto in v2.1.307). Messaggi di usage limit che dicono ora "5-hour limit". Lunga serie di fix (CLAUDE.md/rules file molto grandi letti solo in parte, skill per-directory non trovate dopo un `cd` Bash in un repo git, prima risposta mancante al resume di una sessione terminale, comando con nome non valido che bloccava il caricamento di tutti gli altri, Read che falliva su pagine PDF durante il cleanup). |
| 30 ott 2026 | v2.1.314 | `permissions.blockWritesOutsideWorkingDirectories`: Write, Edit e NotebookEdit rifiutano path fuori dalle working directory in ogni modalita' di permesso. Idle compaction anche in VS Code e nel tab Code della desktop app (estensione della feature in terminale da v2.1.299). Lista `groups` sugli upstream del gateway Claude apps per limitarli a determinati gruppi IdP. `guardrail_trace` per upstream Bedrock del gateway. 81 fix, tra cui `claude -p` che usciva con codice 0 senza output in caso di errore di avvio (ora stampa l'errore ed esce con 1) e un bug TLS (`UNABLE_TO_GET_ISSUER_CERT`) con certificati radice rinnovati cross-signed. |
| 31 ott 2026 | v2.1.316 | `CLAUDE_CODE_DISABLE_ULTRATHINK` per disattivare la keyword `ultrathink`; `CLAUDE_CODE_SUBAGENT_EFFORT` per impostare l'effort level dei subagent. Gateway Claude apps: budget di gruppo aggregati (`pooled_budget`) e `managed.policy_mode: "layered"` (applica tutte le policy che matchano, ognuna fusa sopra quelle sottostanti). **Deprecato il fast mode per Opus 4.8** dal 30 ottobre 2026 (rimosso il 30 novembre 2026; dopo quella data le richieste tornano errore invece del fallback — da migrare a Opus 5.5). Impostazioni server-managed per i login Team/Enterprise applicate senza prompt di approvazione. Fix: comandi shell lasciati in esecuzione su macOS/Linux dopo l'uscita di Claude Code; alias `sonnet`/`opus`/`haiku` su Vertex/Bedrock che andavano in errore a meta' sessione invece di passare a un modello piu' vecchio. |
| 3 nov 2026 | v2.1.317 | Avviso in `/schedule` quando una nuova attivita' cloud usa connettori MCP non richiesti in precedenza. Controllo di conferma prima che un tool web o shell invii l'email dell'account. `onFailure: "block"` per gli hook dell'Agent SDK. Nuove metriche OpenTelemetry e un report dei costi nell'API admin del gateway Claude apps. `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID`. Fix: `claude -p` esce ora con errore invece di proseguire silenziosamente a disco pieno. |
| 4 nov 2026 | v2.1.318 | L'estensione IDE non si installa/aggiorna piu' quando Claude Code parte da un terminale IDE (usare `/ide` da un terminale esterno). Subagent in background spostano i comandi shell in background dopo 3 minuti su tutti i provider per non far scadere la prompt cache. `assume_role` sugli upstream `mantle` del gateway Claude apps (ruolo in un altro account AWS, cost attribution per sviluppatore). Avviso su `claude auth status`/`claude -p` quando un login claude.ai salvato sta per scadere. 47 fix, tra cui `--continue` che perdeva la conversazione precedente dopo retry su tool call malformate (regressione 2.1.314), stalli macOS con molti comandi Bash in esecuzione e `~/.claude.json` non valido che veniva sovrascritto invece di bloccare l'avvio. |
| 6 nov 2026 | v2.1.319 | **Task MCP in background**: una tool call MCP eseguita come task passa in background, il risultato arriva a Claude a fine esecuzione invece di bloccare il turno ([10.3b](./10-mcp.md#103b-task-mcp-in-background-da-v21319)). Nuovo comando `/claude-api latency-optimize` ([03](./03-slash-commands.md)). `permissions.denyInsteadOfPrompting` nega invece di attendere un prompt di permesso (terminale, subagent, teammate). `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` ferma il fetch dei feature flag usando i default built-in. `/tasks` aggiunge una riga "Earlier in this session" con i subagent conclusi, riapribili per messaggiarli. **Comportamento cambiato**: un loop self-paced ora termina da solo a fine turno se non richiama `ScheduleWakeup` (`CLAUDE_CODE_LOOP_KEEPALIVE=1` per il vecchio comportamento); il watch WebSocket di Monitor segue sempre la regola Bash sottostante, anche in bypass/auto mode ([14](./14-loop-monitor.md)); con telemetria o feature flag disattivati, auto mode chiede conferma o nega le chiamate che il server non puo' verificare, senza fallback al classificatore locale (`CLAUDE_CODE_AUTO_MODE_SERVER=0` per il vecchio comportamento); rimossi `shortcuts_list`/`shortcuts_execute` da Claude in Chrome. ~90 fix, tra cui `claude -p` che ora esce con 1 (non 0) in auto mode quando un'azione e' rifiutata per mancanza di un safety check, un 401 persistente che non forza piu' il refresh del login a ogni retry, e le regole Bash allow/deny che ora riconoscono anche i comandi con parole tra virgolette. |
| 9 nov 2026 | v2.1.321 | **Claude Fable 5.2** (`claude-fable-5-2`) diventa il nuovo modello Fable di default — vedi [5.7](./05-fast-mode-1m-context.md#fable-52--nuovo-modello-fable-di-default-da-v21321). `--settings <file>` per `claude remote-control` (si applica a ogni sessione lanciata; un cambio al file non vale per le sessioni gia' avviate). Avviso in VS Code quando sono impostati sia un auth token che una API key, come gia' in terminale. Fix sicurezza: MCP OAuth non invia piu' secret (es. refresh token) a un host diverso in caso di redirect; un comando Bash read-only non gira piu' fuori sandbox senza prompt; le regole deny e i prompt sui file protetti si applicano ora anche al target di `cp`/`mv`. 15 miglioramenti e 74 fix, tra cui problemi di retry sul fast mode e di Edit/NotebookEdit su path UNC/WSL/di rete. |
| 10 nov 2026 | v2.1.322 | Fast mode disponibile su Vertex AI (regioni global, us, eu); torna a velocita' standard se Vertex lo rifiuta. |
| 12 nov 2026 | v2.1.323 | **Code Mode (sperimentale)**: Claude scrive JavaScript che fa piu' tool call in un colpo solo invece di chiamarli uno a uno — vedi [4.3b](./04-modalita-permessi.md#code-mode). `engines["claude-code"]` in `plugin.json` (i plugin fuori range non si installano/aggiornano/caricano). `CLAUDE_CODE_RESUME_HINT_COMMAND`. Heartbeat ogni 30s per hook lunghi in `claude -p`/SDK. `.docx` negli upload dell'Artifact tool. Type checking del modulo hook TypeScript dei plugin in `claude plugin validate`. |
| 13-14 nov 2026 | v2.1.325 | Bash sandboxed segue il flusso di permessi normale di default (`sandbox.autoAllowBashIfSandboxed: true` per il vecchio comportamento). Comandi git read-only chiedono conferma in repo non tue/non trusted. Scheduled task e `/loop` chiedono conferma prima di lanciare una skill con `allowed-tools`/hook. `/login` chiede permesso prima di cambiare i settings privacy. VS Code: prompt suggestions (Tab per accettare) e Console sign-in senza API key. `claude remote-control` esce con status 4 (stop autonomo) o 69 (registrazione falita) per i service manager. |
| 15-16 nov 2026 | v2.1.326 | Code Mode usabile con gli agent teams attivi. Avviso startup per regole `--allowedTools`/`--disallowedTools`/`--tools` malformate. `OTEL_RESOURCE_INCLUDE_HOST`. `Ctrl+O` mostra gli avvisi di startup nascosti. Auto mode ignora piu' allow rule sui package manager e ferma piu' comandi shell. Un hook `"decision": "block"` blocca ora in piu' casi. Approvazione piano del subagent con due sole opzioni. `/update-config` passa da ~93.000 a ~13.000 token di context. |
| 17 nov 2026 | v2.1.327 | Conferma prima che `/install-github-app` modifichi un repo. `claude mcp add-json <name> -` legge il JSON del server da stdin (token fuori dalla command line). `/status` elenca ora agent/skill/comandi/output style rotti, keybinding con errori, sandbox non disponibile, permission settings ignorati e matcher hook che non scattano mai. `/tui classic` come nome del renderer non-fullscreen. VS Code: "Add to Chat" nel menu tasto destro dell'Explorer. |
| 19 nov 2026 | v2.1.328 | Auto mode per Opus 4.6/Sonnet 4.6 su Bedrock, Agent Platform, Foundry, gateway Claude apps. `"onFailure": "block"` per gli hook `mcp_tool`. **`/code-review` ora riporta solo bug di correttezza e violazioni `CLAUDE.md`**; i suggerimenti di cleanup/semplificazione passano a **`/simplify`**, che smette di essere un semplice alias — vedi [03](./03-slash-commands.md). `/bug` chiede conferma si'/no prima di inviare. |
| 19 nov 2026 | v2.1.329 | Avviso nel trust dialog su dove sono dichiarati gli hook di una cartella. **`/tasks` elenca ora anche scheduled task cloud, wakeup di `/loop` e fork** — vedi [14.1](./14-loop-monitor.md#141-loop-bundled-skill). Riga "Server message" in `/mcp`. Gli hook `PreToolUse` di Code Mode non bloccano piu' la call a meno di `"onFailure": "block"`; Code Mode rifiuta letture oltre 256 MiB. |
| 20 nov 2026 | v2.1.330 | Sign-in alle organizzazioni gestite dall'Enterprise Admin Console. Mod "easel chart". `--start-dir` per i self-hosted runner. `/fork` e `/workflows` in VS Code. **Scheduled task ricorrenti e `/loop` girano ora fino a 30 giorni** (prima 7) — vedi [14.1](./14-loop-monitor.md#141-loop-bundled-skill). Piu' comandi `rm` diretti su root/home/cartelle top-level richiedono approvazione. |
| 23 nov 2026 | v2.1.331 | **Code Mode esteso ai provider cloud** (Bedrock, Agent Platform, Foundry, Claude Platform su AWS) — vedi [4.3b](./04-modalita-permessi.md#code-mode). `optionalDependencies` nei manifest dei plugin. Controllo di connettivita' API in `claude doctor`. `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION`. |
| 25 nov 2026 | v2.1.332 | **Skill da server MCP (beta)**, mostrate come `server:skill` nel menu `/` — vedi [9.2c](./09-skills.md#92c-skill-da-server-mcp-beta-da-v21332). Hook `PreSkillShellCommand` per rifiutare un comando shell inline di una skill. Evento OpenTelemetry `assistant_response`. **"Routine" rinominata "cloud scheduled task"** nell'interfaccia e nei doc ufficiali — vedi [13](./13-routines-cloud.md). Sonnet 5/5.5 diventa il default/alias su piu' provider. |
| 27 nov–1 dic 2026 (date approssimate) | v2.1.333–334 | `/code-review` supporta ora un file **`REVIEW.md`** (istruzioni di review aggiuntive accanto a CLAUDE.md) — vedi [03](./03-slash-commands.md). Ricerca testuale nel menu `/model` per liste lunghe di modelli. Riga "Auto-compact window" in `/config`. Molte aggiunte alla mod API dei plugin. Fix su memoria/CPU e sulla nuova UI VS Code. |
| 2-3 dic 2026 | v2.1.335–336 | `claude mcp add --web` per i connettori claude.ai — vedi [10](./10-mcp.md). Tab completion su `/model`, `/effort`, `/mcp` e altri comandi. Nuovo hook event `Interrupt`. Comando `/access`. Linux riceve `/desktop` e `claude --desktop`. **Hook e status line ora gestibili da Enterprise Admin Console** — vedi [18](./18-settings-auth.md). `/help` con ricerca. Auto mode controlla piu' comandi Bash/PowerShell. |
| 4 dic 2026 | v2.1.337 | **`/plugin install <url-git>`** da terminale — vedi [11](./11-plugins-marketplace.md). **"Run in background"** per l'esecuzione delle skill — vedi [09](./09-skills.md). Mod "picture card". `claude -p`/SDK escono con status 1 se auto mode non riesce a verificare un'azione. |
| 7 dic 2026 | v2.1.339 | **Claude Haiku 5.5** disponibile su Bedrock, Vertex, Foundry via `/model` — vedi [05](./05-fast-mode-1m-context.md). Code Mode guadagna Remote Control, `/background` e `/fork` — vedi [4.3b](./04-modalita-permessi.md#code-mode). Binari precompilati in anticipo (avvio piu' rapido). Prompt di conferma prima di continuare una conversazione sotto un altro account. |
| 8 dic 2026 | v2.1.340 | `lockedEffortLevel` nei managed settings (l'admin impone l'effort level). Sign-in Google per organizzazioni Vertex AI. **Accept-edits mode chiede conferma prima di ogni `mv`**. Breaking: i self-hosted runner usano ora le impostazioni cloud provider di `managed-settings.json`. |
| 9 dic 2026 | v2.1.341 | `customHeadersHelper` per header HTTP custom sulle richieste al modello. **Breaking: i comandi sandboxed non leggono piu' di default i login SSH/cloud salvati** — vedi [18 § Sandbox](./18-settings-auth.md#sandbox). `claude -p` rifiuta di continuare la sessione di un altro account/API key senza `--allow-account-switch`. |
| 10 dic 2026 | v2.1.345 | **`/workflows` puo' riprendere (`p`) un run fallito o fermato** — vedi [24](./24-workflows.md). Selezione testo con Shift-click in fullscreen. Sign-in Workforce Identity (Vertex) e Microsoft Entra ID (Foundry). **`/release-notes` rinominato `/changelog`** (il vecchio nome resta valido) — vedi [03](./03-slash-commands.md). |
| 11 dic 2026 | v2.1.346 | `sandbox.allowNewRepositories` (macOS): i comandi sandboxed possono clonare/creare repo git nel progetto — vedi [18 § Sandbox](./18-settings-auth.md#sandbox). `OTEL_LOG_SYSTEM_PROMPTS` per includere i system prompt nelle trace OpenTelemetry (off di default). **Breaking: la sandbox Linux usa ora sempre `bwrap`/`socat` di sistema**, anche se altre versioni vengono prima nel `PATH`. |

<sub>Aggiornato 2026-12-13 via daily what's new. Fonte: [GitHub Releases v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333) · [v2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334) · [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) · [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) · [v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) · [v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339) · [v2.1.340](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) · [v2.1.341](https://github.com/anthropics/claude-code/releases/tag/v2.1.341) · [v2.1.345](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) · [v2.1.346](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) · [CHANGELOG.md](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md). Finestra di 15 giorni (28 nov - 13 dic, routine non girata tra il 29 novembre e il 12 dicembre 2026, gap operativo). Versioni v2.1.338 e v2.1.342-344 non risultano pubblicate (numerazione non continua, come gia' successo in passato). Date di v2.1.333-334 approssimate: il changelog ufficiale/GitHub non riportava timestamp leggibili nelle pagine consultate, ricostruite per ordine relativo rispetto a v2.1.332 (25 nov) e v2.1.335 (2-3 dic). Due annunci Anthropic rilevanti l'8 dicembre su un dominio blog (claude.dev) non raggiungibile dalla rete di sessione: **"Unhobbling agent harnesses"** (filosofia di harness-design, system prompt di Claude Code tagliato oltre l'80% senza perdita su eval di coding — vedi [00b § 00b.3](./00b-context-engineering.md), ripreso solo via fonte secondaria/InfoQ) e **"Our PRs doubled every 45 days"** (adozione interna di Code Review, una PR su tre mergiata senza revisione umana — vedi [22](./22-compound-engineering.md), ripreso solo via fonte secondaria/aggregatori). Nessun post team verificabile con data certa su X nella finestra (ricerche web su bcherny/catwu/noahzweben/trq212/claudeai/ClaudeDevs/alistaiir/ClaudeCodeLog senza risultati datati e affidabili). Digest settimanale ufficiale non consultato in questa sessione.</sub>

<sub>Aggiornato 2026-11-27 via daily what's new. Fonte: [code.claude.com/docs/en/code-mode](https://code.claude.com/docs/en/code-mode) · [GitHub Releases v2.1.323](https://github.com/anthropics/claude-code/releases/tag/v2.1.323) · [v2.1.325](https://github.com/anthropics/claude-code/releases/tag/v2.1.325) · [v2.1.326](https://github.com/anthropics/claude-code/releases/tag/v2.1.326) · [v2.1.327](https://github.com/anthropics/claude-code/releases/tag/v2.1.327) · [v2.1.328](https://github.com/anthropics/claude-code/releases/tag/v2.1.328) · [v2.1.329](https://github.com/anthropics/claude-code/releases/tag/v2.1.329) · [v2.1.330](https://github.com/anthropics/claude-code/releases/tag/v2.1.330) · [v2.1.331](https://github.com/anthropics/claude-code/releases/tag/v2.1.331) · [v2.1.332](https://github.com/anthropics/claude-code/releases/tag/v2.1.332) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Quattro voci editoriali sulla finestra 12-25 novembre (15 giorni, nessun aggiornamento quotidiano nel mezzo): **Code Mode** (sperimentale, Claude scrive JavaScript per piu' tool call in un colpo, v2.1.323, esteso ai cloud provider in v2.1.331); **skill da server MCP** (beta, `server:skill` nel menu `/`, v2.1.332); **`/code-review`/`/simplify` split** (il primo riporta solo bug e violazioni CLAUDE.md, il secondo diventa comando distinto per cleanup, v2.1.328); **automazione**: scheduled task ricorrenti e `/loop` passano da 7 a 30 giorni di durata, `/tasks` elenca anche scheduled task/loop wakeup/fork, e "routine" viene rinominata "cloud scheduled task" nell'interfaccia (v2.1.329-330, v2.1.332). Il resto delle 10 release nella finestra (settings auto mode/sandbox/hook, `/tui classic`, sign-in Enterprise Admin Console, mod "easel chart", VS Code `/fork`+`/workflows`, centinaia di fix) resta sotto la soglia editoriale. Nessun annuncio Anthropic blog dedicato su Claude Code nella finestra; nessun post team rilevante individuato (x.com non raggiungibile via WebFetch, ricerche web sostitutive su bcherny/catwu/noahzweben/trq212/claudeai/ClaudeDevs/alistaiir/ClaudeCodeLog senza risultati datati e pertinenti). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Non e' stato possibile recuperare il contenuto della voce v2.1.324 (changelog ufficiale troncato per lunghezza su piu' tentativi di fetch); se contiene novita' editoriali verranno coperte in un aggiornamento successivo. Digest settimanale ufficiale non consultato in questa sessione.</sub>

<sub>Aggiornato 2026-11-10 via daily what's new. Fonte: [GitHub Releases v2.1.321](https://github.com/anthropics/claude-code/releases/tag/v2.1.321) · [v2.1.322](https://github.com/anthropics/claude-code/releases/tag/v2.1.322). Unica voce editoriale: Claude Fable 5.2 come nuovo modello Fable di default (stesso pattern delle transizioni Fable 5 → 5.1). Il resto di v2.1.321 (`--settings` per remote-control, fix di sicurezza MCP OAuth/sandbox/`cp`-`mv`) e l'unica novita' di v2.1.322 (fast mode su Vertex) restano sotto la soglia editoriale — nessun nuovo slash command o tool primitivo. Nessun annuncio Anthropic blog dedicato su Claude Code nella finestra (il post del 9 novembre su Fable 5.2/Mythos 5.2 riguarda i modelli in generale, non la CLI). Nessun post team rilevante individuato via web search (bcherny, catwu, noahzweben, trq212, claudeai, ClaudeDevs, alistaiir, ClaudeCodeLog; x.com irraggiungibile dalla rete della sessione, DNS). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-11-07 via daily what's new. Fonte: [GitHub Releases v2.1.319](https://github.com/anthropics/claude-code/releases/tag/v2.1.319) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Tre voci editoriali su v2.1.319 (confermata oggi dal changelog ufficiale, ieri era pubblicata su npm ma non ancora sincronizzata): task MCP spostati in background (feature di sistema MCP), nuovo comando `/claude-api latency-optimize`, cambio di comportamento default su `/loop` (termina da solo senza `ScheduleWakeup`) e sul watch WebSocket di Monitor (segue sempre la regola Bash). Il resto della release (settings di permessi/feature-flag, riga `/tasks`, cambio auto mode con telemetria disattivata, rimozione shortcut Chrome, ~90 fix) resta sotto la soglia editoriale. Nessun annuncio Anthropic blog dedicato su Claude Code nella finestra (nessun post nuovo tra il 5 e il 7 novembre sulla pagina news). Nessun post team rilevante individuato via web search (bcherny, catwu, noahzweben, trq212, claudeai, ClaudeDevs, alistaiir, ClaudeCodeLog). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-11-04 via daily what's new. Fonte: [GitHub Releases v2.1.318](https://github.com/anthropics/claude-code/releases/tag/v2.1.318) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Nessuna voce editoriale: v2.1.318 resta sotto la soglia (solo settings/fix/affidabilita' — nessun nuovo slash command, tool primitivo o feature di sistema). Articolo Anthropic del 4 novembre su nuovi partner nel Claude Marketplace (sicurezza, dev infra, marketing, produttivita') non riguarda Claude Code CLI, sotto soglia. Nessun post team rilevante individuato (x.com irraggiungibile dalla rete della sessione, DNS; ricerche web sostitutive senza risultati pertinenti). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-11-03 via daily what's new. Fonte: [GitHub Releases v2.1.317](https://github.com/anthropics/claude-code/releases/tag/v2.1.317) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Nessuna voce editoriale: v2.1.317 resta sotto la soglia (avviso di sicurezza su `/schedule` e sull'invio email, opzione `onFailure` per hook SDK, metriche/costi gateway per admin — nessun nuovo slash command, tool primitivo o feature di sistema). Nessun annuncio Anthropic blog dedicato su Claude Code nella finestra (gli ultimi post, 26-28 ottobre, riguardano AI for Science, sviluppo farmaci e la partnership GSA). Nessun post team rilevante individuato via web search (bcherny, catwu, noahzweben, trq212, claudeai, ClaudeDevs, alistaiir, ClaudeCodeLog). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-31 via daily what's new. Fonte: [GitHub Releases v2.1.314](https://github.com/anthropics/claude-code/releases/tag/v2.1.314) · [v2.1.316](https://github.com/anthropics/claude-code/releases/tag/v2.1.316) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Nessuna voce editoriale: entrambe le release restano sotto la soglia (nuovi setting di permessi/gateway ed estensione di idle compaction a VS Code/desktop in v2.1.314; nuove env var, budget di gruppo e deprecazione del fast mode Opus 4.8 in v2.1.316 — nessun nuovo primitivo, comando o feature di sistema). Aggiunte anche le righe di tabella per v2.1.310, v2.1.311 e v2.1.312 (23, 26, 27 ottobre), non ancora riportate nei giorni scorsi; nessuna di queste supera la soglia editoriale (il Monitor tool estende una feature gia' coperta, il resto sono settings/fix). Nessun annuncio Anthropic blog dedicato su Claude Code nelle ultime 24-48 ore (i post del 27-31 ottobre riguardano AI for Science, sviluppo farmaci, la partnership GSA, il deposito S-1 per l'IPO — nessuno introduce feature tecniche per la CLI). Nessun post team rilevante individuato via web search (bcherny, catwu, noahzweben, trq212, claudeai, ClaudeDevs, alistaiir, ClaudeCodeLog). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-23 via daily what's new. Fonte: [Anthropic](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) · [GitHub Releases v2.1.309](https://github.com/anthropics/claude-code/releases/tag/v2.1.309). Unica voce editoriale: **Agent Skills donato alla Agentic AI Foundation** (governance multi-vendor sotto Linux Foundation, stesso percorso di MCP — vedi [09 Skills § 9.0b](./09-skills.md#90b-governance-agent-skills-donato-alla-agentic-ai-foundation-ott-2026)). La release v2.1.309 resta sotto la soglia editoriale (fix sandbox e cambi di comportamento su feature esistenti, nessun nuovo primitivo). Nessun post team rilevante individuato via web search (bcherny, catwu, noahzweben, trq212, claudeai, ClaudeDevs, alistaiir, ClaudeCodeLog). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-22 via daily what's new. Fonte: [GitHub Releases v2.1.307](https://github.com/anthropics/claude-code/releases/tag/v2.1.307) · [v2.1.308](https://github.com/anthropics/claude-code/releases/tag/v2.1.308). Nessuna voce editoriale: entrambe le release restano sotto la soglia (v2.1.307 estende feature di sistema gia' esistenti — observability OpenTelemetry, Code Review, retry — senza un nuovo primitivo o comando di sistema; v2.1.308 e' solo fix). Nessun annuncio Anthropic blog dedicato su Claude Code nelle ultime 24-48 ore (l'unico post del 21 ottobre, sull'ingresso del fisico Christopher Stubbs nel Long-Term Benefit Trust, non riguarda Claude Code). Nessun post team rilevante individuato via web search (bcherny, catwu, noahzweben, trq212, claudeai, ClaudeDevs, alistaiir, ClaudeCodeLog). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-21 via daily what's new. Fonte: [GitHub Releases v2.1.305](https://github.com/anthropics/claude-code/releases/tag/v2.1.305) · [v2.1.306](https://github.com/anthropics/claude-code/releases/tag/v2.1.306). Nessuna voce editoriale: entrambe le release restano sotto la soglia (v2.1.305 e' quasi tutta fix piu' un setting sandbox per casi avanzati Chromium/podman che allenta le protezioni sui file, non una feature di sistema nuova; v2.1.306 e' solo due fix). Nessun annuncio Anthropic blog dedicato su Claude Code nelle ultime 24-48 ore (l'unico post recente, il 18 ottobre sul fondo per il beneficio pubblico, non riguarda Claude Code). Nessun post team rilevante individuato via web search (bcherny, catwu, noahzweben, trq212, claudeai, ClaudeDevs, alistaiir, ClaudeCodeLog). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-20 via daily what's new. Fonte: [GitHub Releases v2.1.304](https://github.com/anthropics/claude-code/releases/tag/v2.1.304). Nessuna voce editoriale: l'unica release nella finestra resta sotto la soglia (`/auto-mode-setup` e' un wizard di configurazione per una feature di sistema gia' esistente, non un nuovo primitivo; il resto e' avviso di utilizzo, estensioni API mod e fix). Nessun annuncio Anthropic blog dedicato su Claude Code nelle ultime 24-48 ore (l'unico post del 18 ottobre, sul fondo per il beneficio pubblico, non riguarda Claude Code). Nessun post team rilevante individuato via web search (bcherny, catwu, noahzweben, trq212, claudeai, ClaudeDevs, alistaiir, ClaudeCodeLog). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-19 via daily what's new. Fonte: [GitHub Releases v2.1.303](https://github.com/anthropics/claude-code/releases/tag/v2.1.303). Nessuna voce editoriale: l'unica release nella finestra e' solo bug fix e affidabilita', senza dettaglio ulteriore nelle note. Nessun annuncio Anthropic blog dedicato su Claude Code nelle ultime 24-48 ore (l'unico post del 18 ottobre, sul fondo per il beneficio pubblico, non riguarda Claude Code). Nessun post team rilevante individuato via web search (bcherny, catwu, noahzweben, trq212, claudeai, ClaudeDevs, alistaiir, ClaudeCodeLog). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-17 via daily what's new. Fonte: [GitHub Releases v2.1.301](https://github.com/anthropics/claude-code/releases/tag/v2.1.301) · [v2.1.302](https://github.com/anthropics/claude-code/releases/tag/v2.1.302). Nessuna voce editoriale: entrambe le release restano sotto la soglia (estensioni env var/telemetria/vim motion in v2.1.301; default fork subagent estesi fuori terminale, riga `/config` e notice Design Sync in v2.1.302; il resto e' fix). Nessun annuncio Anthropic blog dedicato su Claude Code nelle ultime 24-48 ore (i post del 14-15 ottobre — ufficio di Singapore, midterm USA, aggiornamento sui valutatori indipendenti — non riguardano Claude Code). Nessun post team rilevante individuato via web search (bcherny, catwu, noahzweben, trq212, claudeai, ClaudeCodeLog). Nessun articolo tecnico con tutorial riproducibile rilevante trovato. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-15 via daily what's new. Fonte: [GitHub Releases v2.1.299](https://github.com/anthropics/claude-code/releases/tag/v2.1.299) · [v2.1.300](https://github.com/anthropics/claude-code/releases/tag/v2.1.300). Nessuna voce editoriale: nessuna release pubblica tra il 10 e il 13 ottobre (v2.1.297/298 non esistono), le due del 14 ottobre restano sotto la soglia (idle compaction e default `/effort`/`/fast` sono estensioni di sistema esistente, non nuovi comandi o primitivi; il resto e' API mod/telemetria/fix). Nessun annuncio Anthropic blog dedicato su Claude Code nelle ultime 24-48 ore (i due post del 14 ott — ufficio di Singapore, preparazione midterm USA — non riguardano Claude Code). X irraggiungibile (DNS), nessun post team rilevante individuato via web search. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-10 via daily what's new. Fonte: [GitHub Releases v2.1.296](https://github.com/anthropics/claude-code/releases/tag/v2.1.296). Nessuna voce editoriale: la release resta sotto la soglia (estensioni di env var/frontmatter, cap MCP description, pricing cache read, un centinaio di fix) — nessun nuovo slash command, tool primitivo o feature di sistema. Nessun annuncio Anthropic blog dedicato su Claude Code nelle ultime 24-48 ore (l'ultimo, Claude Haiku 5.5, e' del 7 ottobre e gia' coperto; i post del 6-8 ott — Cyber Verification Program, Usage Policy, scientific discovery, Cyber Mission — non riguardano Claude Code). X irraggiungibile (DNS), nessun post team rilevante individuato via web search. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-08 via daily what's new. Fonte: [Anthropic](https://www.anthropic.com/claude-haiku-5-5) · [GitHub Releases v2.1.292](https://github.com/anthropics/claude-code/releases/tag/v2.1.292) · [v2.1.293](https://github.com/anthropics/claude-code/releases/tag/v2.1.293) · [v2.1.294](https://github.com/anthropics/claude-code/releases/tag/v2.1.294). Unica voce editoriale: **Claude Haiku 5.5**, nuovo modello Haiku di default (annuncio Anthropic + release v2.1.293). Il resto di v2.1.292 (flag plugin, parametro `effort` sull'Agent tool, fix di sicurezza su letture UNC) e v2.1.294 (solo fix su hook) resta sotto la soglia editoriale. Nessun nuovo slash command, tool primitivo o post team rilevante nelle ultime 24-48 ore. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-06 via daily what's new. Fonte: [GitHub Releases v2.1.290](https://github.com/anthropics/claude-code/releases/tag/v2.1.290) · [v2.1.291](https://github.com/anthropics/claude-code/releases/tag/v2.1.291) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Nessuna voce editoriale: entrambe le release restano sotto la soglia (estensioni API mod, matching parziale del nome sessione per `attach`/`logs`, 120+ fix; v2.1.291 e' solo fix di regressioni). L'annuncio Anthropic del 5 ott su memoria persistente per Claude Managed Agents riguarda la piattaforma Claude API/Console (`ant` CLI), non la CLI Claude Code; l'annuncio Barclays del 6 ott e' marketing senza dettaglio tecnico. Nessun nuovo slash command, tool primitivo o post team rilevante nelle ultime 24-48 ore. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-05 via daily what's new. Fonte: [GitHub Releases v2.1.289](https://github.com/anthropics/claude-code/releases/tag/v2.1.289) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Nessuna voce editoriale: la release resta sotto la soglia (estensioni API mod per gli agenti teammate, oltre una ventina di fix su plugin/mod, sandbox auto-allow e artifact). Nessun annuncio Anthropic blog dedicato su Claude Code, nessun nuovo slash command, tool primitivo o post team rilevante nelle ultime 24-48 ore. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-03 via daily what's new. Fonte: [GitHub Releases v2.1.288](https://github.com/anthropics/claude-code/releases/tag/v2.1.288) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Nessuna voce editoriale: la release resta sotto la soglia (estensioni dell'API mod `$.ui.selection()`, `gh api` nelle sessioni cloud, filtro Ctrl+F in Agent View, flag `--max-findings` per `/code-review`, oltre una dozzina di fix su resume/compacting, Mantle/gateway e MCP). Nessun nuovo slash command, tool primitivo, feature di sistema o annuncio Anthropic blog dedicato su Claude Code (l'unico post Anthropic del 2 ott riguarda un investimento sulla formazione di ingegneri, non Claude Code); nessun post team rilevante nelle ultime 24-48 ore. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-10-02 via daily what's new. Fonte: [GitHub Releases v2.1.287](https://github.com/anthropics/claude-code/releases/tag/v2.1.287) · [code.claude.com/docs/en/plugins/mods/create](https://code.claude.com/docs/en/plugins/mods/create) · [@bcherny](https://x.com/bcherny/status/2105756563302723721) · [@ClaudeDevs](https://x.com/ClaudeDevs/status/2105721434807083061). Unica voce editoriale: Claude Mods, nuovo layer di estensibilita' per i plugin (hook a funzione JS/TS, oltre il JSON dichiarativo). Il resto della release (filtro Agent View, URL prompt MCP, oltre una dozzina di fix su Remote Control/fast mode/hook/Bedrock) resta sotto la soglia editoriale.</sub>

<sub>Aggiornato 2026-10-01 via daily what's new. Fonte: [GitHub Releases v2.1.286](https://github.com/anthropics/claude-code/releases/tag/v2.1.286) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Nessuna voce editoriale: la release resta sotto la soglia (contatore permission prompt, mouse support liste, bookmark/question tracking in VS Code, oltre un centinaio di fix). Nessun nuovo slash command, tool primitivo, feature di sistema o annuncio Anthropic blog dedicato su Claude Code; nessun post team rilevante (solo contenuti gia' coperti nei giorni precedenti) nelle ultime 24-48 ore. Digest settimanale ufficiale ancora fermo alla Week 37 (7-11 set).</sub>

<sub>Aggiornato 2026-09-30 via daily what's new. Fonte: [GitHub Releases v2.1.285](https://github.com/anthropics/claude-code/releases/tag/v2.1.285). Nessuna voce editoriale: la release resta sotto la soglia (comandi/setting CLI minori, oltre un centinaio di fix). Nessun annuncio Anthropic blog dedicato su Claude Code (l'unico post del 29 set, "Built-in memory for Claude Managed Agents", riguarda i Managed Agents via API, non Claude Code), nessun nuovo slash command, tool primitivo o post team rilevante nelle ultime 24-48 ore.</sub>

<sub>Aggiornato 2026-09-27 via daily what's new. Fonte: [@ClaudeDevs](https://x.com/ClaudeDevs/status/2103561342057943314) · [GitHub Releases v2.1.283](https://github.com/anthropics/claude-code/releases/tag/v2.1.283). Unica voce editoriale: il graceful wrap-up al limite delle 5 ore (nuova feature di sistema sui limiti di utilizzo). Il resto della release v2.1.283 (`/doctor prompt-audit`, settings su modelli/gateway, oltre 90 fix) resta sotto la soglia editoriale. Nessun annuncio Anthropic blog dedicato su Claude Code, nessun nuovo slash command o tool primitivo nelle ultime 48 ore.</sub>

<sub>Aggiornato 2026-09-25 via daily what's new. Fonte: [GitHub Releases v2.1.281](https://github.com/anthropics/claude-code/releases/tag/v2.1.281) · [v2.1.282](https://github.com/anthropics/claude-code/releases/tag/v2.1.282). Nessuna voce editoriale: entrambe le release restano sotto la soglia (settings enterprise/gateway, `maxProseWidth`, fix su sessioni/resume/vim mode/prompt cache). I due post del blog Anthropic del 22 e 24 settembre su Opus 5.5 (costo per task, ottimizzazione per sessioni di coding lunghe) approfondiscono un modello gia' coperto il 23 settembre, senza annunciare feature nuove. Nessun nuovo slash command, tool primitivo o annuncio di sistema nelle ultime 24-48 ore.</sub>

<sub>Aggiornato 2026-09-23 via daily what's new. Fonte: [Anthropic](https://www.anthropic.com/claude-opus-5-5) · [GitHub Releases v2.1.280](https://github.com/anthropics/claude-code/releases/tag/v2.1.280). Unica voce editoriale: Claude Opus 5.5 come nuovo modello Opus di default in Claude Code, con Pro e Team Standard che passano da Sonnet a Opus. Il resto della release v2.1.280 (mouse support, `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH`, oltre un centinaio di fix) resta sotto la soglia editoriale. Nessun altro annuncio Anthropic blog dedicato a Claude Code ne' post team rilevante oltre l'hype di lancio Opus 5.5 nelle ultime 24-48 ore.</sub>

<sub>Aggiornato 2026-09-20 via daily what's new. Fonte: [GitHub Releases v2.1.277](https://github.com/anthropics/claude-code/releases/tag/v2.1.277) · [v2.1.276](https://github.com/anthropics/claude-code/releases/tag/v2.1.276) · [v2.1.278](https://github.com/anthropics/claude-code/releases/tag/v2.1.278). Unica voce editoriale: supporto nativo ad AGENTS.md (v2.1.277), che rende obsoleto il vecchio workaround documentato in [docs/06-claude-md-memory.md](./06-claude-md-memory.md). Il resto (fix regressione gateway in v2.1.276, classificatore auto mode lato server in v2.1.278) resta sotto la soglia editoriale. Nessun annuncio Anthropic blog dedicato su Claude Code nelle ultime 24-48 ore.</sub>

<sub>Aggiornato 2026-09-18 via daily what's new. Fonte: [Anthropic blog](https://claude.com/blog/projects-redesigned) · changelog mirror community [marckrenn/claude-code-changelog](https://github.com/marckrenn/claude-code-changelog/releases) per i dettagli v2.1.270-275. Due voci editoriali: **Projects redesign** (annuncio Anthropic blog, nuova feature di sistema — coordinatore + thread paralleli con memoria condivisa) e **sync skill/plugin claude.ai → terminale** (v2.1.275, feature di sistema cross-surface). Il resto delle release v2.1.270-274 (fast mode su Remote, `allowed_domains` per-comando, fork Remote Control → locale, diagnostica MCP, avviso memoria critica, fix vari) resta sotto la soglia editoriale. Nota fonti: `code.claude.com/docs/en/changelog` e `github.com/anthropics/claude-code/releases` hanno risposto 503 per l'intera finestra di ricerca odierna; i dettagli versione per versione sono incrociati su piu' aggregatori indipendenti in assenza dell'accesso diretto, l'annuncio Projects e' invece confermato direttamente dal blog Anthropic e da piu' testate tech indipendenti (VentureBeat, MarkTechPost, XenoSpectrum).</sub>

<sub>Aggiornato 2026-09-12 via daily what's new. Fonte: [GitHub Releases v2.1.265](https://github.com/anthropics/claude-code/releases/tag/v2.1.265) · [v2.1.266](https://github.com/anthropics/claude-code/releases/tag/v2.1.266) · [v2.1.267](https://github.com/anthropics/claude-code/releases/tag/v2.1.267) · [v2.1.268](https://github.com/anthropics/claude-code/releases/tag/v2.1.268) · [v2.1.269](https://github.com/anthropics/claude-code/releases/tag/v2.1.269) · [@ClaudeDevs](https://x.com/ClaudeDevs/status/2093742321473065266). Due voci editoriali: `claude plugin eval` (nuovo tool/comando) e il cambio dei limiti settimanali dal 14 set (+25% permanente che sostituisce il +50% temporaneo, netto -17% per chi ha il bonus). Il resto (gateway pricing, `maxEffortLevel`, `/output-style`, agent map VS Code, fix vari) resta sotto la soglia editoriale. Nessun annuncio Anthropic blog dedicato nelle ultime 24 ore; digest ufficiale settimanale fermo alla Week 34 (17-21 ago).</sub>

<sub>Aggiornato 2026-09-05 via daily what's new. Fonte: [@claudeai](https://x.com/claudeai/status/2095226833293685100) · [GitHub Releases v2.1.259](https://github.com/anthropics/claude-code/releases/tag/v2.1.259) · [v2.1.260](https://github.com/anthropics/claude-code/releases/tag/v2.1.260) · [v2.1.261](https://github.com/anthropics/claude-code/releases/tag/v2.1.261) · [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog). Due voci editoriali: computer use in background (Cowork + Code, feature di sistema) e `/skill-doctor` (nuovo comando). Il resto (managedMcpServers, diff panel fullscreen, settings di output, fix minori) resta sotto soglia. Nessun annuncio Anthropic blog dedicato nelle ultime 24 ore.</sub>

<sub>Aggiornato 2026-08-29 via daily what's new. Fonte: [GitHub Releases v2.1.251](https://github.com/anthropics/claude-code/releases/tag/v2.1.251). Unica voce editoriale del giorno: i nuovi hook di model switch (feature di sistema, hook system). Il resto della release (streaming Remote Control, spend limit bar, metriche prompt-cache, fix di sicurezza) resta sotto soglia. Nessun annuncio Anthropic o post team dedicato nelle ultime 24 ore.</sub>

<sub>Aggiornato 2026-08-28 via daily what's new. Fonte: [GitHub Releases v2.1.247](https://github.com/anthropics/claude-code/releases/tag/v2.1.247) · [v2.1.248](https://github.com/anthropics/claude-code/releases/tag/v2.1.248) · [v2.1.250](https://github.com/anthropics/claude-code/releases/tag/v2.1.250) · [CHANGELOG.md](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md). Nessuna voce editoriale: `--restricted` e le altre novita' restano feature/flag opt-in sotto soglia, nessun annuncio Anthropic dedicato.</sub>

<sub>Aggiornato 2026-08-26 via daily what's new. Fonte: [GitHub Releases v2.1.243](https://github.com/anthropics/claude-code/releases/tag/v2.1.243) · [v2.1.245](https://github.com/anthropics/claude-code/releases/tag/v2.1.245) · [v2.1.246](https://github.com/anthropics/claude-code/releases/tag/v2.1.246) · [CHANGELOG.md](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) · [whats-new Week 34](https://code.claude.com/docs/en/whats-new). Nessuna voce editoriale: solo settings minori e fix, sotto soglia. Digest ufficiale settimanale fermo alla Week 34 (17-21 ago), gia' coperta.</sub>

<sub>Aggiornato 2026-08-24 via daily what's new. Fonte: [GitHub Releases v2.1.235](https://github.com/anthropics/claude-code/releases/tag/v2.1.235) · [v2.1.236](https://github.com/anthropics/claude-code/releases/tag/v2.1.236) · [v2.1.237](https://github.com/anthropics/claude-code/releases/tag/v2.1.237) · [v2.1.238](https://github.com/anthropics/claude-code/releases/tag/v2.1.238) · [v2.1.239](https://github.com/anthropics/claude-code/releases/tag/v2.1.239) · [v2.1.240](https://github.com/anthropics/claude-code/releases/tag/v2.1.240) · [v2.1.241](https://github.com/anthropics/claude-code/releases/tag/v2.1.241) · [CHANGELOG.md](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md). Nessuna voce editoriale: solo settings minori, output style e fix, sotto soglia.</sub>
<sub>Aggiornato 2026-08-18 via daily what's new. Fonte: [GitHub Releases v2.1.233](https://github.com/anthropics/claude-code/releases/tag/v2.1.233) · [v2.1.234](https://github.com/anthropics/claude-code/releases/tag/v2.1.234). Nessuna voce editoriale: solo fix e feature minori, sotto soglia.</sub>
<sub>Aggiornato 2026-08-14 via daily what's new. Fonte: [GitHub Releases v2.1.228](https://github.com/anthropics/claude-code/releases/tag/v2.1.228) · [v2.1.229](https://github.com/anthropics/claude-code/releases/tag/v2.1.229) · [v2.1.231](https://github.com/anthropics/claude-code/releases/tag/v2.1.231) · [v2.1.232](https://github.com/anthropics/claude-code/releases/tag/v2.1.232).</sub>
<sub>Aggiornato 2026-08-11 via daily what's new. Fonte: [GitHub Releases v2.1.227](https://github.com/anthropics/claude-code/releases/tag/v2.1.227). Nessuna voce editoriale: solo bug fix/UI, sotto soglia. Nota: fetch di anthropic.com/news bloccato dal proxy di rete, ricerca completata via WebSearch/changelog/GitHub releases/whats-new digest sulle altre fonti.</sub>
<sub>Aggiornato 2026-08-10 via daily what's new. Fonte: [Anthropic blog](https://claude.com/blog/auto-mode-default-in-claude-code) · [@ClaudeDevs](https://x.com/ClaudeDevs/status/2085794862608318627) · [code.claude.com/docs/en/auto-mode-config](https://code.claude.com/docs/en/auto-mode-config).</sub>
<sub>Aggiornato 2026-08-08 via daily what's new. Fonte: [GitHub Releases v2.1.224](https://github.com/anthropics/claude-code/releases/tag/v2.1.224) · [v2.1.225](https://github.com/anthropics/claude-code/releases/tag/v2.1.225) · [v2.1.226](https://github.com/anthropics/claude-code/releases/tag/v2.1.226) · [Anthropic blog](https://claude.com/blog/run-claude-code-sessions-on-your-own-compute).</sub>
<sub>Aggiornato 2026-08-06 via daily what's new. Fonte: [GitHub Releases v2.1.221](https://github.com/anthropics/claude-code/releases/tag/v2.1.221) · [v2.1.222](https://github.com/anthropics/claude-code/releases/tag/v2.1.222) · [v2.1.223](https://github.com/anthropics/claude-code/releases/tag/v2.1.223).</sub>
<sub>Aggiornato 2026-07-29 via daily what's new. Fonte: [Anthropic blog](https://claude.com/blog/bringing-mcp-2026-07-28-to-claude).</sub>
<sub>Aggiornato 2026-07-12 via daily what's new. Fonte: [GitHub Releases v2.1.205](https://github.com/anthropics/claude-code/releases/tag/v2.1.205) · [v2.1.206](https://github.com/anthropics/claude-code/releases/tag/v2.1.206) · [v2.1.207](https://github.com/anthropics/claude-code/releases/tag/v2.1.207) · [@ClaudeDevs](https://x.com/ClaudeDevs/status/2075635283211772279).</sub>
<sub>Aggiornato 2026-07-18 via daily what's new. Fonte: [GitHub Releases v2.1.210](https://github.com/anthropics/claude-code/releases/tag/v2.1.210) · [v2.1.211](https://github.com/anthropics/claude-code/releases/tag/v2.1.211) · [v2.1.212](https://github.com/anthropics/claude-code/releases/tag/v2.1.212) · [v2.1.214](https://github.com/anthropics/claude-code/releases/tag/v2.1.214).</sub>
<sub>Aggiornato 2026-07-19 via daily what's new. Fonte: [GitHub Releases v2.1.215](https://github.com/anthropics/claude-code/releases/tag/v2.1.215).</sub>
<sub>Aggiornato 2026-07-26 via daily what's new. Fonte: [GitHub Releases v2.1.216](https://github.com/anthropics/claude-code/releases/tag/v2.1.216) · [v2.1.217](https://github.com/anthropics/claude-code/releases/tag/v2.1.217) · [v2.1.218](https://github.com/anthropics/claude-code/releases/tag/v2.1.218) · [v2.1.219](https://github.com/anthropics/claude-code/releases/tag/v2.1.219) · [v2.1.220](https://github.com/anthropics/claude-code/releases/tag/v2.1.220) · [Anthropic news](https://www.anthropic.com/news/claude-opus-5).</sub>

---

## 19.10 Note metodologiche

- Le date precise di patch minori sono ricostruite incrociando GitHub releases, claudelog.com, developertoolkit.ai
- Tra v0.2.125 e v1.0.0 ci sono salti di build interni non pubblici
- Numerazioni "v2.0.4x" sono range approssimativi (release notes non sempre allineate al GitHub mirror)
- Quando una feature compare in piu' versioni (es. Plan mode evoluzione), e' citata sotto la prima release stabile
- Range di patch (es. v2.1.41–43) sono accorpati quando le feature sono incrementali

---

## 19.11 Risorse

- Index completo docs: https://code.claude.com/docs/llms.txt (117 documenti)
- Changelog versione per versione: https://code.claude.com/docs/en/changelog
- What's new weekly: https://code.claude.com/docs/en/whats-new/index
- GitHub mirror changelog: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- Demo plugins marketplace: https://github.com/anthropics/claude-code/tree/main/plugins
- Sandbox runtime open source: https://github.com/anthropic-experimental/sandbox-runtime
- Agent SDK demos: https://github.com/anthropics/claude-agent-sdk-demos
- Help Center release notes: https://support.claude.com/en/articles/12138966-release-notes

---

← [18 Settings & Auth](./18-settings-auth.md) · Successivo → [20 Tips & best practices](./20-tips-best-practices.md)
