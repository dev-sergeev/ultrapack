# Port ultrapack to qwen-code

**Status:** planning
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
<empty — filled by up:uplan>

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

### Deferred (needs user input)
<empty — populated only when Mode is hands-off and a choice had no conservative default>
