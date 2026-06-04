# Port ultrapack to qwen-code

**Status:** executing
**Branch:** qwen-code-port
**Worktree:** .worktrees/qwen-code-port
**Goal:** A qwen-code-native distribution of ultrapack exists in this repo: the plugin's commands, process skills, and subagents are expressed in qwen-code's own extension mechanisms so the same workflow is usable inside qwen-code, and the README documents how to install it for qwen-code. Full confirmation that the extension loads and the workflow runs inside qwen-code needs a real-world run in a qwen-code install (user sign-off beyond the diff).
**Mode:** hands-off

## Design

Port the ultrapack Claude Code plugin to a qwen-code-native **extension** so the same workflow (commands, process skills, subagents) runs inside qwen-code. qwen-code (a gemini-cli fork) has near-complete parity with Claude Code's plugin model: a `qwen-extension.json` manifest bundles `commands/`, `skills/`, `agents/`, and a context file. Skills are `SKILL.md` with `name`+`description` frontmatter (identical to ultrapack); subagents are `.md` with `name`/`description`/`model`/`tools` frontmatter. So the port is a faithful 1:1 mapping plus mechanical token/name translation, not a redesign.

**Scope:** all 5 commands, 11 skills, 6 agents, 2 shared partials → a new self-contained extension at `qwen-code/`. `plugins/up/` is untouched (IV1); both distributions ship from one repo.

**Chosen approach — native, hand-authored, additive (Approach A). Mapping (Claude Code → qwen-code):**
- `marketplace.json` + `plugin.json` → one `qwen-extension.json` (`name: up`, `commands`/`skills`/`agents` path keys). No marketplace analog — qwen-code installs by path/URL.
- `commands/<x>.md` (`$ARGUMENTS`) → `commands/up/<x>.md` (`{{args}}`), invoked `/up:<x>` (subdir = `:` namespace).
- `skills/<x>/SKILL.md` → same path; frontmatter `name` → `up:<x>` so `/up:<x>` and every `up:`-ref resolves (qwen skill-name regex permits `:`). Body copied; path refs to partials/sibling skills fixed.
- `agents/<x>.md` → same path; `name` → `up:<x>`; `model: opus|sonnet|haiku` → `inherit`; `tools` Claude→qwen names (`Read`→`read_file`, `Grep`→`grep_search`, `Glob`→`glob`, `Bash`→`run_shell_command`, `Edit`→`edit_file`, `Write`→`write_file`, `WebSearch`→`web_search`).
- `hooks/` (empty) → dropped. partials → `skills/_principles.md`, `skills/_brevity.md` (flat files, not skills).
- minimal `QWEN.md` added (extension context) pointing at the `/up:make` entry point — a small discovery aid so the workflow is usable.

**Fidelity gap (IV5):** ultrapack's `uexecute` parallelism leans on Claude Code Task-tool features qwen-code subagents don't yet expose (per-dispatch `background`, worktree `isolation`, per-dispatch `model` — listed "not yet implemented" in qwen-code #2409). Ported `uexecute`/`uplan` preserve the workflow but reframe parallel-wave/worktree/background dispatch as conditional on qwen-code support and degrade to serial dispatch otherwise — never emit instructions that silently fail.

**Install (Goal):** primary = clone repo + `qwen extensions install ./qwen-code` (or `link` for dev) — works regardless of subdir-from-URL support. Alternative (labeled experimental) = qwen-code's `claude-converter` ingesting `plugins/up/` directly.

**Verification:** structural only here (valid manifest JSON, valid frontmatter, correct layout, no stale Claude-only tokens) — qwen-code isn't installed; functional confirmation is the user's qwen-code run (Goal sign-off, AS3).

**Approaches considered:**
- **A (chosen)** — native hand-authored extension. Faithful, fully works, matches the repo's doc-only/no-tooling ethos. Cost: content duplicated from `plugins/up/` (drift risk), mitigated by a CLAUDE.md maintenance note, not code.
- **B — generator script** (`plugins/up/`→`qwen-code/`). Single source of truth, no drift. Rejected: adds fragile markdown-rewriting code to a doc-only repo (against the repo's design principle); the transform is non-trivial to make robust.
- **C — converter-only** (no native files, rely on `claude-converter`). Minimal effort. Rejected as the deliverable: fidelity unknown/unverifiable and the user asked to port the logic fully. Kept as a documented alternative.

TDD: no (reason: doc-only port; no reusable runtime logic — verification is structural validation + install).

### Invariants
- IV1 — `plugins/up/` (the Claude Code plugin) is not modified; the port is additive and both distributions coexist.
- IV2 — The qwen-code extension is self-contained under `qwen-code/` with a valid `qwen-extension.json` at its root, installable via `qwen extensions install ./qwen-code`.
- IV3 — Every ported command/skill/agent keeps the `up:` invocation prefix so existing cross-references resolve unchanged: commands via the `commands/up/` subdir; skills/agents via an `up:`-prefixed frontmatter `name`.
- IV4 — No Claude-Code-only token survives that would mislead a qwen-code user: `$ARGUMENTS`/`ARGUMENTS:`→`{{args}}`; Claude tool names→qwen-code tool names in agent `tools`; `model: opus|sonnet|haiku`→a valid qwen-code `model`.
- IV5 — Where qwen-code lacks a Claude Code capability ultrapack uses (background / worktree-isolation / per-dispatch-model parallel subagents), the ported skill names the limitation and degrades to a working path; it never emits instructions that silently won't work.

### Principles
- PC1 — Faithful port over reinvention: preserve each artifact's content and intent; change only what the host requires. (Deviates from the usual "improve as you go" — this is a migration.)
- PC2 — Additive, no tooling: one new directory, hand-authored; no generator/build script in a doc-only repo. Accepts `plugins/up/` duplication, mitigated by a maintenance note.
- PC3 — qwen-code-native install documented as primary; `claude-converter` path documented as an unverified alternative, labeled as such.

### Assumptions
- AS1 — qwen-code skill/agent `name` accepts `:`, so `up:`-prefixed names invoke as `/up:<x>`. Fallback if false: drop the prefix and rewrite references (IV5-style).
- AS2 — `qwen extensions install ./qwen-code` loads a manifest whose `commands`/`skills`/`agents` keys point at subdirs, making the workflow usable. Full confirmation needs a real qwen-code install.
- AS3 — Local verification is structural only (qwen-code not installed here); functional confirmation is the user's qwen-code run (Goal sign-off).
- AS4 — The qwen-code feature set found in research (skills, subagents, commands, `contextFileName`, hooks) is current; qwen-code is fast-moving and specifics may shift.

### Unknowns
- UK1 — Whether `qwen extensions install <github-url>` can target a repo subdirectory (our root is a Claude marketplace). Resolution: lead with clone + local-path install; note git-URL if supported.
- UK2 — Exact qwen-code tool name for Claude's `WebFetch` (and confirm `web_search`) for the `researcher` agent's `tools`. Resolve in execute via docs.
- UK3 — Whether qwen-code's `claude-converter` ingests this repo's marketplace+plugin layout. Resolve: document as experimental/unverified.

## Plan

Approach: Hand-author a self-contained qwen-code extension under `qwen-code/`, porting each Claude Code artifact via uniform translation rules (TR1–TR5). PH1 lands the manifest/layout contract; PH2–PH6 fill it in parallel (disjoint paths).

### Translation rules (applied by content phases)
- TR1 — Frontmatter `name:` → `up:<name>` for skills and agents (IV3, AS1). Command namespace comes from the `commands/up/` subdir, not frontmatter.
- TR2 — `$ARGUMENTS` / `ARGUMENTS:` → `{{args}}` (commands only) (IV4).
- TR3 — Agent `tools:` Claude→qwen: `Read`→`read_file`+`read_many_files`, `Grep`→`grep_search`, `Glob`→`glob`, `Bash`→`run_shell_command`, `Edit`→`edit_file`, `Write`→`write_file`, `WebSearch`→`web_search`, `WebFetch`→`web_fetch`; drop Claude-only `mcp__plugin_context7__*`. `model:` → `inherit` (IV4, UK2).
- TR4 — Path refs `plugins/up/skills/_X.md` → `skills/_X.md`; other `plugins/up/...` self-refs → extension-relative; cross skill/agent refs stay `up:<name>` (resolve unchanged, IV3).
- TR5 — Claude-only mechanics (Task-tool `run_in_background`/`isolation:worktree`/per-dispatch `model`; built-ins `/reload-plugins`, `/plugin marketplace`, `/effort`, `/fast`, `/memory`, `ScheduleWakeup`, `Monitor`) → name the qwen-code equivalent where one exists, else mark "if your qwen-code build supports it" + give a working serial fallback (IV5). Never leave an instruction that silently fails.

### PH1 — Scaffold + manifest  [contract]
- **1.1** `qwen-code/qwen-extension.json` (create) — `{name:"up", version:<mirror plugins/up>, commands:"commands", skills:"skills", agents:"agents", contextFileName:"QWEN.md"}`.
- **1.2** `qwen-code/QWEN.md` (create) — short extension context: what `up:` is, `/up:make` entry, the stage skills, install pointer. ≤1 screen.
- Respects: IV2, IV3, AS2.
- Commit: `feat(qwen-port): scaffold qwen-code extension manifest + context`

### PH2 — Commands
- **2.1** `qwen-code/commands/up/{make,try,step-back,summary,reflect}.md` (create) — port `plugins/up/commands/*.md`; TR2, TR4, TR5. `make.md` (orchestrator) is largest: references stage skills by `up:` name (unchanged) and has install/`/plugin` mentions (TR5).
- Respects: IV3, IV4, IV5.
- Commit: `feat(qwen-port): port commands (/up:make, try, step-back, summary, reflect)`

### PH3 — Process skills
- **3.1** `qwen-code/skills/{udesign,uplan,uexecute,uverify,ureview,udebug,udocument}/SKILL.md` (create) — port; TR1, TR4, TR5. `uexecute` (+`uplan`,`uverify`) carry the heaviest TR5: parallel-wave/worktree/background dispatch reframed for qwen-code subagents (lack per-dispatch background/isolation/model, #2409) → degrade to serial dispatch, limitation named (IV5).
- Respects: IV3, IV4, IV5.
- Commit: `feat(qwen-port): port process skills (udesign…udocument)`

### PH4 — Discipline skills + partials
- **4.1** `qwen-code/skills/{test-driven-development,git-worktrees,job-guardian,handsoff}/SKILL.md` (create) — port; TR1, TR4, TR5. `job-guardian` uses `ScheduleWakeup`/`Monitor` → TR5.
- **4.2** `qwen-code/skills/_principles.md`, `qwen-code/skills/_brevity.md` (create) — near-verbatim; TR4 path fixes only.
- Respects: IV3, IV4, IV5.
- Commit: `feat(qwen-port): port discipline skills + shared partials`

### PH5 — Agents
- **5.1** `qwen-code/agents/{explorer,implementer,implementer-sonnet,researcher,reviewer,summarizer}.md` (create) — port `plugins/up/agents/*.md`; TR1, TR3, TR5. `researcher`: drop context7 MCP tools (UK2); `implementer*` body references commit:defer/parallel-wave dispatch → TR5 note.
- Respects: IV3, IV4, IV5.
- Commit: `feat(qwen-port): port agents (explorer, implementer(-sonnet), researcher, reviewer, summarizer)`

### PH6 — Install docs
- **6.1** `README.md` (modify) — add "Install for qwen-code": clone + `qwen extensions install ./qwen-code` (+ `link` for dev); `claude-converter` noted as experimental (PC3, UK1, UK3). Additive; Claude Code section untouched (IV1).
- **6.2** `qwen-code/README.md` (create) — brief: what the dir is, install, parity + fidelity caveat (IV5).
- Respects: IV1, PC3, UK1, UK3.
- Commit: `docs(qwen-port): README install instructions for qwen-code`

### Test strategy
Doc-only (TDD: no). Structural checks in `up:uverify`: manifest parses as JSON with required keys; every ported skill/agent has valid frontmatter with `up:`-prefixed `name`; no `$ARGUMENTS`/`ARGUMENTS:` survives under `commands/`; no Claude tool name (`Glob|Grep|Read|Edit|Write|Bash|WebSearch|WebFetch`) survives in agent `tools:`; no `model: opus|sonnet|haiku` survives; layout matches manifest path keys; every `up:<name>` cross-ref resolves to a ported file.

### Order & dependencies
PH1 `[blocks]` PH2–PH6 (manifest/layout is the load-bearing contract — land + eyeball before filling). PH2–PH6 touch disjoint paths → one parallel wave after PH1.

### Risks / rollback
- RK1 — `:` in skill/agent `name` may be rejected by qwen-code (AS1). Mitigation: structural check + documented fallback (drop prefix, rewrite refs). Rollback: `rm -rf qwen-code/` + revert README (additive, IV1).
- RK2 — qwen tool names (`grep_search`, `web_fetch`) unverified for the user's qwen-code version (UK2). A wrong name degrades one agent's tool allowlist, not a crash; confirm in execute.
- RK3 — TR5 reframing could drift from intent. Mitigation: preserve original text, add clearly-marked qwen-code notes rather than rewrite wholesale.

### Interfaces
- IF1 [blocks] — the `qwen-code/` layout + manifest path keys + `up:` naming + TR1–TR5 conventions; every content phase writes to this contract. `[blocks]`: the manifest is load-bearing — land and eyeball it before building on it.

### Interface graph
- PH1            -> IF1   @ qwen-code/qwen-extension.json, qwen-code/QWEN.md
- PH2  IF1 ->            @ qwen-code/commands/
- PH3  IF1 ->            @ qwen-code/skills/udesign, qwen-code/skills/uplan, qwen-code/skills/uexecute, qwen-code/skills/uverify, qwen-code/skills/ureview, qwen-code/skills/udebug, qwen-code/skills/udocument
- PH4  IF1 ->            @ qwen-code/skills/test-driven-development, qwen-code/skills/git-worktrees, qwen-code/skills/job-guardian, qwen-code/skills/handsoff, qwen-code/skills/_principles.md, qwen-code/skills/_brevity.md
- PH5  IF1 ->            @ qwen-code/agents/
- PH6  IF1 ->            @ README.md, qwen-code/README.md

## Verify
<empty — filled by up:uverify>

## Code smells
<empty — file:line + one-line smell passed while exploring and left unfixed (out of scope, non-trivial); deleted if none>

## Conclusion
<empty — filled by up:ureview>

### Hands-off decisions
- size: Medium/Large (full flow) — porting an entire plugin (5 commands, 11 skills, 6 agents, 2 manifests) to a different host platform; far beyond a one-liner, so Design is preserved and the full workflow runs.
- udesign: structure — additive new `qwen-code/` dir, `plugins/up/` untouched — user said "adapt", not "replace"; most reversible.
- udesign: maintenance — hand-authored copy over generator script — repo is doc-only/no-tooling; copy is reversible, a generator adds fragile code.
- udesign: agent model — map all `opus|sonnet|haiku`→`inherit` — no assumption about the user's configured Qwen models; `fast` noted as an option for lightweight agents (explorer/implementer-sonnet/summarizer).
- udesign: skill/agent naming — `up:`-prefixed `name` to preserve cross-references; fallback to unprefixed + reference rewrite if qwen-code rejects `:`.
- udesign: added a minimal `QWEN.md` (not in source) — small discovery aid so the `up:` workflow is usable in qwen-code; additive/reversible.
- udesign: extension version mirrors `plugins/up` version at port time; `plugins/up/.claude-plugin/plugin.json` patch-bumps per repo rule at finish.
- make: branch+worktree — created branch `qwen-code-port` + worktree `.worktrees/qwen-code-port` (hands-off mandates isolation; `.worktrees/` already gitignored). Baseline tests skipped — doc-only repo, no test command.
- uplan: plan auto-approved (hands-off).

### Deferred (needs user input)
<empty — populated only when Mode is hands-off and a choice had no conservative default>
