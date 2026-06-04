---
name: up:uexecute
description: Use to implement an approved plan. When the plan declares `### Interface graph`, derives waves by topo-sort over `[blocks]` IF edges only — non-blocking IF edges (the default) put producer and consumer in the same wave, since the IF declaration is sufficient context. Edits inline when only one implementer would fire (single phase or serial fallback). Runs plan-diff check and consistency sweep after each commit. Forbids silent fallbacks and mutation of external spec/design docs. Dispatches the planner skill when deviations invalidate the plan.
---

# Execute

Implement the approved `## Plan` from `docs/tasks/<slug>.md`. You are the dispatcher — each phase is handed to a fresh implementer subagent (`up:implementer` by default; `up:implementer-sonnet` for trivial phases — see "Choosing the implementer agent" below). After each phase returns, you run the plan-diff check and consistency pass before moving on. The goal is a working change that honors Design and Plan.

> **qwen-code note (read first):** This skill is written for a host with parallel/background subagent dispatch, per-subagent model selection, and a built-in todo tool. qwen-code may lack some of these. Where it does, the degradations are spelled out inline under "qwen-code note" callouts. The short version: if you cannot dispatch wave phases concurrently, run them **serially in ascending PH order** — the Interface graph still defines the full contract (Owns boundaries, produced/consumed IFs, `[blocks]` ordering), and the per-phase plan-diff + consistency steps are unchanged; only the concurrency is lost. The spec-driven flow stays fully usable.

## Before starting

<required>
1. Read the full task file — Design, Invariants (IV), Principles (PC), Assumptions (AS), Unknowns (UK), Plan. Plan is not optional reading.
2. Scan the plan for ambiguity, missing dependencies, or contradictory steps. Raise now, not after writing half the code.
3. Verify branch + worktree. Check `git rev-parse --show-toplevel` and `git branch --show-current` match the task file's `**Branch:**` and `**Worktree:**` headers. If mismatched: stop and ask.
4. Build the checklist — one todo per plan phase (or per task if phases are coarse). Use TodoWrite.
</required>

> **qwen-code note:** Step 4 — if your qwen-code build exposes a todo / task-list tool, use it. If it does not, keep the per-phase checklist inline in your working notes (a short markdown list you update as phases move `pending → in_progress → completed`). The checklist is a tracking aid, not a contract artifact; the requirement is that one item exists per plan phase and its state is kept current, not that a specific tool is used.

## Brevity

<required>
Before writing anything into the task file (deviations, hands-off decisions, known risks), read `skills/_brevity.md`. Apply its five principles. Specifically:
- `### Deviations from plan` — create the subsection only when a deviation happens. Do not add an empty "no deviations" line.
- `### Hands-off decisions` — when every stage auto-approved with no interventions, collapse to a single entry `- all stages auto-approved, no interventions`. When a stage did intervene (reviewer fix, deferral, etc.), keep its own entry.
- `### Deferred (needs user input)` — one line per deferral, with the concrete artifact the user needs (file path / command / question).
The Exception clause still holds: deviations, deferrals, and known risks always carry evidence and "why".
</required>

## Branch / worktree correctness

<system-reminder>
Editing the wrong repository is one of the most common bugs. Before any write, confirm:

- `pwd` matches the task file's `**Worktree:**` (or the main repo if `none`)
- `git branch --show-current` matches `**Branch:**`

When you dispatch a subagent (`up:explorer`, `up:researcher`), pass the intended working directory explicitly in the prompt. Subagents do not inherit your `cwd` reliably across harnesses.
</system-reminder>

## Per-wave loop

If the plan contains a `### Interface graph` subsection (declared by `up:uplan`), derive execution waves via topo-sort over `[blocks]` edges only:

- An IF declared with `[blocks]` in `### Interfaces` is a blocking dependency — its consumer must wait for the producer's actual output (e.g. a generated file, an applied migration), or the planner has marked the producer as large/critical enough that downstream work should not start until it lands.
- An IF without `[blocks]` is non-blocking — the IF declaration is sufficient context for the consumer to be implemented in parallel with the producer.
- Wave 1: phases with no blocking Consumes. Wave N+1: phases whose every blocking Consumes IF is produced by phases in waves 1..N. Non-blocking IF edges are ignored when computing waves.

Mismatches between an implementer's actual output and the IF declaration surface in the wiring check (post-wave) and are reconciled there. Otherwise fall back to the serial one-phase-at-a-time loop (IV6).

**Serial fallback (no `### Interface graph`):** execute phases in order, one at a time, inline — never dispatch a single implementer (see "When to skip dispatch and do it inline").

> **qwen-code note:** If your build cannot run a wave's phases concurrently, treat *every* multi-phase wave as if it were the serial fallback: run the wave's phases one at a time in ascending PH order, respecting `[blocks]` ordering across waves. You still compute the waves (to honor `[blocks]` dependencies and to run the disjointness check), you just execute them sequentially instead of in parallel. The per-phase steps below (plan-diff, consistency, commit) are identical. Parallelism is a throughput optimization; its absence costs wall-clock time, not correctness.

**Wave preparation:**

<required>
Before dispatching a wave:
1. Collect the `@` paths declared by every phase in the wave.
2. Verify pairwise disjointness: no path may appear in more than one phase of the same wave. On overlap, stop execution and log under `### Deferred (needs user input)` with the conflicting paths and phase names. Do not dispatch the wave (PC4, IV2).
3. If the wave contains only one phase, skip dispatch and edit inline.
</required>

For each phase (serial fallback) or wave (parallel):

<required>
1. Mark the phase(s) `in_progress` in TodoWrite.
2. Dispatch implementers (multi-phase wave only — see "Wave dispatch" below). Otherwise edit inline yourself.
3. On implementer return, handle status:
   - `DONE` → continue to step 4.
   - `DONE_WITH_CONCERNS` → read the concerns. Resolve or record them, then continue.
   - `NEEDS_CONTEXT` → supply missing context, re-dispatch.
   - `BLOCKED` → diagnose. If the plan is wrong, invoke `up:uplan`. If context-only, re-dispatch. Do not retry identically.
4. **Plan-diff check.** Read the phase's commit (`git show <sha>`). For every plan bullet in this phase: is it reflected in the diff? For every change in the diff: is it covered by a bullet, or by a deviation the implementer reported? Any unreported structural gap → record as a deviation, or re-dispatch with correction.
5. **Consistency pass.** If the implementer tightened a rule, renamed a symbol, or changed a pattern in one spot, grep the diff and the wider repo for the same pattern. Apply the same change everywhere. If the implementer already did this (their self-review requires it), confirm and move on. If they missed siblings, either re-dispatch or fix inline and amend.
6. Mark the phase `completed`.
</required>

Parallelism comes only from the Plan's `### Interface graph` via the wave scheduler; the scheduler ignores non-blocking IF edges and respects `[blocks]` ones; never infer ordering at runtime (IV4, PC5).

## Dispatch per phase

Applies only when two or more phases fire concurrently in a wave. Each phase runs in a fresh implementer subagent. You (the dispatcher, on Opus) coordinate. For single-implementer cases (single-phase plan, serial fallback, or a wave that reduced to one phase), do the work inline — see "When to skip dispatch and do it inline" below.

> **qwen-code note:** If your build cannot fire two or more implementers concurrently, there is no "multi-implementer wave" to dispatch — collapse the wave to serial inline execution: implement each phase yourself in ascending PH order, running the plan-diff and consistency steps and committing after each. The dispatch-prompt fields below still matter as a *scoping discipline* even when you implement inline: before each phase, re-read just that phase's plan text, its IV/PC/AS, and its `@`/`Implements`/`Consumes` from the graph, and hold yourself to that boundary (do not edit paths outside the phase's `@` set). Alternatively, if your build can spawn one subagent at a time (just not concurrently), dispatch the phases one after another in PH order with `commit: defer` and commit between them — that preserves implementer isolation at the cost of parallelism.

### Choosing the implementer agent

<required>
Two implementer agents are available:

- `up:implementer` (Opus) — default. Use for any phase requiring judgment: multi-file changes, new logic, TDD, introducing or changing an interface, anything where reading multiple files informs the implementation.
- `up:implementer-sonnet` (Sonnet) — trivial phases only. Use when the phase is unambiguously mechanical and well-localized: single-file typo or copy fix, mechanical rename, import/lint cleanup, version/changelog bump, doc edit with no behavioral claims.

Default to `up:implementer`. Pick `up:implementer-sonnet` only when every criterion is met. If unsure, pick `up:implementer`.

If `up:implementer-sonnet` returns `NEEDS_CONTEXT` with `escalate: up:implementer`, re-dispatch the same phase to `up:implementer` — its scope check correctly bounced a non-trivial phase.
</required>

> **qwen-code note:** The two implementer agents differ in their *intended backing model* (Opus vs Sonnet). If your qwen-code build cannot pin a per-subagent model, both agents may run on whatever model the host provides — the model split then becomes advisory, not enforced. The choice still carries real meaning: it signals the phase's complexity tier and which agent definition (and its scope guardrails) to use. Keep selecting per the criteria above. The one behavior you must preserve regardless of model: the `escalate: up:implementer` bounce — if the trivial-tier agent reports a phase is non-trivial, re-run that phase under the full implementer's instructions. If your build has no subagents at all, read "When to skip dispatch and do it inline" — you implement every phase yourself, applying the same complexity judgment to decide how much care a phase needs.

<required>
**Pass in the dispatch prompt:**
- Full verbatim text of the phase from `## Plan` (e.g. PH3)
- `### Invariants` (IV), `### Principles` (PC), `### Assumptions` (AS) from `## Design`
- TDD decision (from Design — `yes` or `no (reason)`)
- Absolute working directory (subagents do not inherit `cwd` reliably across harnesses)
- Expected git branch (from task file `**Branch:**` header)
- `Commit mode: defer` — dispatch only happens in multi-phase waves; the dispatcher commits, implementers stage and report
- `Owns`, `Implements`, `Consumes` — sourced from `### Interface graph`; see "Wave dispatch" below for how they're passed

**Do not pass:**
- Session history or prior-phase chatter
- The full task file (pass only the sections above)
- Later phases (keep the implementer scoped to one phase)
- Rationale behind design decisions — the plan is the contract
</required>

**Dispatch prompt skeleton** (guidance — fill the fields, skip sections that don't apply):

```
Phase: <verbatim PHN text from ## Plan>
Invariants: <IV1, IV2, ...>
Principles: <PC1, PC2, ...>
Assumptions: <AS1, AS2, ...>
TDD: <yes | no (reason)>
Working directory: <absolute path>
Branch: <expected branch from task file header>
Commit mode: defer
Owns: <comma-separated paths from the graph's @>
Implements: <IF<n>, ...>                                    (if this phase produces any)
Consumes: <IF<n>, ...>                                      (if this phase consumes any)
```

**When to skip dispatch and do it inline:**
- Only one implementer would fire — single-phase plan, serial-fallback step, or a wave that reduced to one phase. Implementer subagents exist to enable parallelism; with one implementer there is no parallelism to enable, so the dispatcher does the work directly. Plan-diff and consistency steps still run.
- Phase needs mid-work interactive user input
- A phase-N-and-N+1 fix follows from review findings, small enough to just edit

> **qwen-code note:** On a build without parallel dispatch, this "do it inline" path is your default for *all* execution, not just the single-phase case. Implement each phase yourself, in PH order, and run the plan-diff + consistency + commit cycle after each. Everything below under "Wave dispatch" then degrades to that serial inline loop — read it for the contract (graph parsing, disjointness, boundary check, serialized commit order), but execute it sequentially.

## Wave dispatch

Used when the Plan declares `### Interface graph` (written by `up:uplan`) and a wave contains two or more phases. Waves are derived by topo-sort over `[blocks]` edges only — never hand-declared (PC5). If a wave reduces to one phase, do it inline instead.

**Reading the graph:**
Parse each line of the form `PH<N>  <consumes-CSV> -> <produces-CSV>   @ <paths-CSV>`. Empty left of `->` = source (no consumed IFs). Empty right = sink. Collect Owns (`@`), Consumes (left), Produces (right) per phase. For each IF in Consumes, look up its kind in `### Interfaces`: `[blocks]` = blocking edge (creates wave boundary), bare = non-blocking (ignored by topo-sort).

**Wave derivation:**
- Wave 1: phases with no blocking Consumes (their consumed IFs are all non-blocking, or they consume nothing).
- Wave N+1: phases whose every blocking Consumes IF is produced by phases in waves 1..N.
- Repeat until all phases are assigned.

**Disjointness check:**
Before dispatching a wave, verify the `@` sets of all phases in that wave are pairwise disjoint. On overlap: halt, log the conflicting paths under `### Deferred (needs user input)`, do not dispatch.

**Dispatching the wave:**

<system-reminder>
All implementer dispatches for the wave MUST occur in a single assistant response containing multiple concurrent `Agent` tool calls (AS1). Set `run_in_background: true` on each Agent call so they fire concurrently and you receive notifications as each completes.

Do NOT dispatch one implementer, wait for its result, then dispatch the next — that is sequential, not parallel, regardless of how the preamble reads. If you announce "Wave: PH2 + PH3 in parallel" and your next message contains exactly one Agent call, you have lied to the user. Stop and re-dispatch all wave phases together.
</system-reminder>

> **qwen-code note:** The system-reminder above is the *Claude-Code* contract for true parallel dispatch (`run_in_background: true`, multiple concurrent subagent calls in one response). qwen-code subagent tooling may not expose background or concurrent dispatch. If it does not:
> - **Do not pretend.** Don't announce "PH2 + PH3 in parallel" if you cannot actually run them concurrently — that is the exact lie the reminder forbids. Announce serial execution honestly: "PH2, then PH3 (serial — this build has no parallel dispatch)."
> - **Run the wave serially in ascending PH order.** Either implement each phase inline yourself, or, if one-at-a-time subagents are available, dispatch them sequentially with `commit: defer` and commit between them.
> - **The contract is unchanged.** Owns boundaries, the disjointness check, `[blocks]` ordering, the serialized-commit protocol, and the wiring check all still apply exactly as written. Only the "single response, concurrent calls" mechanic is dropped.
> Use whichever of qwen-code's actual dispatch primitives exists; never invent a `run_in_background` flag the host doesn't support.

Choose `up:implementer` or `up:implementer-sonnet` per phase using "Choosing the implementer agent" above. Pass `commit: defer` to each (AS3 — only the dispatcher touches git in defer mode). Include `Owns`, `Implements`, `Consumes` from the graph line (IF3). A consumer is dispatched in parallel with its producer; the IF declaration in `### Interfaces` is the consumer's ground truth for signatures it depends on.

**Serialized commit protocol:**
After all `Agent` calls in the response return, process successful implementers in ascending PH order:

<required>
For each phase whose implementer returned `DONE` or `DONE_WITH_CONCERNS`:
1. `git add <paths staged by the implementer>`.
2. `git commit -m "<proposed message from implementer report>"`.
3. **Boundary check (IF5):** run `git show <sha> --name-only`. Every changed path must be a member of the phase's declared `@` set. On trespass: halt the wave, log under `### Deferred (needs user input)` with the trespassed path and phase, then either re-dispatch with tightened scope or escalate to `up:uplan`.
4. Plan-diff check: every plan bullet reflected in the diff? every diff change covered?
5. Consistency pass: grep for sibling patterns; apply missing changes if any.
</required>

Only after all successful phases are committed, handle failures.

> **qwen-code note:** Under serial execution the "serialized commit protocol" is even simpler: you finish one phase (inline or via a single sequential subagent), commit it, run its boundary + plan-diff + consistency checks, then start the next phase in PH order. There is no batch of returns to order after the fact — each phase is already committed before the next begins. Keep the ascending-PH order and all four post-commit checks.

**Failure handling:**
- On `BLOCKED` or `NEEDS_CONTEXT` from one phase: do not abort sibling phases mid-work. Wait for all siblings to return, commit their successful results per the protocol above, then diagnose the failure — re-dispatch with corrected context, invoke `up:uplan` if the plan is wrong, or stop and log under `### Deferred (needs user input)` (PC4).
- A failure in one phase never rolls back a sibling's already-committed work.

> **qwen-code note:** Serially, "do not abort siblings mid-work" is moot — there are no concurrent siblings. If a phase comes back `BLOCKED` / `NEEDS_CONTEXT`, the phases already committed before it stay committed (never roll them back); diagnose the blocked phase before starting any later phase — re-dispatch with corrected context, invoke `up:uplan` if the plan is wrong, or stop and log under `### Deferred (needs user input)`.

## Wiring check

Runs once, after the final wave's phases commit (IF6). For non-blocking IFs, consumers were dispatched in parallel against the IF declaration rather than against the producer's actual output — this check is the reconciliation step, catching every place a producer drifted from the declared signature.

<required>
For each `IF<n>` declared in the Plan's `### Interfaces`:
1. Identify the IF's named symbol or anchor (the identifier named in the IF's signature bullet).
2. Grep the repo for callers or references of that symbol.
3. For code IFs: verify each call site matches the declared signature.
4. For doc IFs (non-code IFs where the "signature" is a section anchor or declared public contract of a SKILL.md): grep for the declared anchor or reference and verify it resolves.
5. On mismatch: log under `## Conclusion → ### Deviations from plan` with `IF<n>: <mismatch description>`. Decide whether to re-dispatch the offending phase (implementation error), invoke `up:uplan` (plan declared the wrong signature), or continue with a recorded deviation.
</required>

> **qwen-code note:** The wiring check is still worth running even under fully-serial execution. When a later phase consumed an earlier phase's IF, you implemented the consumer against the *declared* signature; if the producer drifted from it, this grep-and-verify pass is where you catch it. Run it once after the last phase commits, exactly as above.

## TDD

If Design recorded `TDD: yes`, invoke `up:test-driven-development` for each unit under test:

- Write the failing test, watch it fail for the right reason
- Write the minimal implementation to pass
- Refactor with tests green
- Commit

If `TDD: no`, skip the test-first loop; verification happens in `up:uverify`.

## When to dispatch `up:explorer`

- The implementer reported `NEEDS_CONTEXT` and a code map would unblock them
- You need a call graph or execution path beyond what a quick Grep gives
- You need a ranked list of essential files for a feature

Dispatch with tight scope and pass the working directory explicitly. Don't over-use — inline Grep/Read beats a subagent for one-shot lookups.

> **qwen-code note:** `up:explorer` is a single read-only lookup subagent — it does not need parallel or background dispatch. If your build has no subagents, do the exploration inline (Grep/Read/Glob) yourself; the point is the code map, not the delegation.

**Dispatch prompt skeleton:**

```
Scope: <what to trace — feature name, entry point, or specific question>
Working directory: <absolute path>
```

## When to dispatch `up:researcher`

- You need external info: library docs beyond a quick Context7 lookup, how other projects solve a problem, SOTA landscape, cross-source tradeoffs
- The question spans web + library docs + current codebase and needs synthesis

If the question is purely about the current codebase, prefer `up:explorer`. If it's a single doc lookup, inline Context7 is enough.

> **qwen-code note:** As with `up:explorer`, this is a single lookup dispatch, not a wave. Without subagents, do the research inline with whatever web / docs tools your build provides. "Context7" above is a Claude-Code-wired MCP server this extension does not bundle — for a single doc lookup use `web_search` + `web_fetch` on the library's official docs (the same fallback `up:researcher` uses), not a Context7 call.

**Dispatch prompt skeleton:**

```
Question: <the research question, in the shape you want the answer to take>
Sub-questions: <optional — pre-decomposed bullets if you already know the shape>
Working directory: <absolute path, if codebase context is relevant>
Scope hints: <optional — preferred sources, depth, time budget>
```

## Consistency pass — when changing a pattern, sweep for others

<required>
Any time you (or the implementer) change how code handles a pattern — tightening a fallback, renaming a symbol, adding a guard, flipping a default — grep the diff and the wider repo for the same pattern. Skim `git log -p` for the commit that introduced it, in case siblings were added the same way. Apply the change everywhere in the same commit.
</required>

<good-example>
Implementer made `compute_at_k_cursor_l2` raise on empty input to honor "no silent fallbacks". Before the commit lands, grep the diff for sibling metrics (`cursor_l2@L`, `click_f1@L`, `cursor_std_*`) and tighten those the same way, or flag them as deferred with justification.
</good-example>

<bad-example>
Fix one spot, commit, reviewer finds four more siblings, two rounds of fixups, noisier history, tighter-in-some-places-not-others inconsistency in the file.
</bad-example>

## Incidental code smells

Implementers and `up:explorer` report smells they pass; you also hit them while reading code to coordinate. For each: fix it in the same commit when it's in task scope or an easy, low-risk win (Boy-Scout); otherwise append it to the task file's `## Code smells` section — `file:line — one-line smell` — and leave it for review's Future-work call. Don't let out-of-scope smells balloon the change. See `_principles.md` → Incidental code smells.

## Don't modify upstream specs or external design docs

<required>
The plan is the contract. External spec files (e.g. anything under `docs/specs/`) are inputs — read-only during execute. If the implementer finds the spec is wrong, they report it and stop. You (the dispatcher) surface it to the user. The user decides whether to update the spec, revise the plan, or continue with a deviation.

Never edit the plan inline to hide a deviation. Never silently edit an external spec. Deviations live in the task file's `## Conclusion → Deviations from plan` section.
</required>

## Forbidden: inventing fallbacks, defaults, or best-effort behavior

<system-reminder>
No silent fallbacks. No invented defaults. No "best effort" try/except that swallows the error. If you're tempted to write `.get("attr", 0)` and zero is not a genuine, intended default — don't. Crash > corrupt state.

Never add `try: ... except: pass`. Never catch a broad exception to "keep going". Never substitute a placeholder value so the code "works for now".

If the plan is silent on what to do when X is missing, the answer is: let it raise. Then tell the user this is a potential failure point and add it to the task file's `## Conclusion` as a known risk.
</system-reminder>

<bad-example>
```python
# Plan said nothing about missing config. Agent "helpfully" defaults.
timeout = config.get("timeout", 30)
user_id = payload.get("user_id", "anonymous")
```

This hides real bugs. "anonymous" user_ids leak into downstream systems. 30s timeouts mask misconfigured services.
</bad-example>

<good-example>
```python
# Rigid. If it breaks, it breaks loudly.
timeout = config["timeout"]
user_id = payload["user_id"]
```

Then append to the task file's `## Conclusion` under "Known risks":
> `- config["timeout"] will KeyError if config is partial. Plan didn't specify a default; recommend either adding one with user approval, or validating config at load time.`
</good-example>

Raise these potential failure points with the user immediately, not after execute completes.

## Deviations from plan

A deviation is any structural change from what the plan says. File moved to a different location, method signature different, phase ordering swapped, a phase cut, a phase added.

<required>
When a deviation happens:

1. Do not edit the Plan inline. The plan is the contract that was approved; it stays as-is for the review.
2. Record the deviation in the task file's `## Conclusion` under a `### Deviations from plan` subsection (create if missing). Format: `- <what changed> — <why>`. If no deviation happens, do not create the subsection at all — per `_brevity.md`, empty subsections are deleted, not written.
3. If the deviation is minor (renamed a helper, swapped two steps) — continue execution.
4. If the deviation is structural enough that later phases in the plan no longer apply — stop executing. Invoke `up:uplan` with enough context (what was done, what no longer applies, what new reality is). Let the planner skill update the plan before resuming.
</required>

<good-example>
"Phase 3 planned a new `CacheBackend` class. During phase 2 I discovered an existing `cache/backend.py` with a usable interface. Extending it is simpler.

Appended to `## Conclusion`:
> - Phase 3: used existing `cache.backend.CacheBackend` instead of creating a new one.

Continuing to phase 4 — later phases are unaffected."
</good-example>

<bad-example>
Agent edits `## Plan` inline with `<!-- deviation: ... -->` comments. Reviewer now can't tell what the plan *was*, only what it became. Plan-alignment check is compromised.
</bad-example>

## When to stop and ask

- A plan instruction is ambiguous or self-contradictory
- A dependency the plan assumes is missing
- A test fails in a way that suggests the plan is wrong (not just the implementation)
- Verify would obviously fail even after you finish
- You're about to invent a fallback / default / catch-all

Don't force through. Ask. This list applies in both interactive and hands-off modes — it defines the "genuinely impossible without user input" exception. Log each such stop under `## Conclusion → ### Deferred (needs user input)` in hands-off mode.

## Hands-off mode

See `up:handsoff` for the full contract, including the safety principles (worktree-first, no destructive git ops, no push to remote, additive-over-subtractive edits). Stage-specific delta: execute's own behavior is unchanged — the existing fail-fast rules and "when to stop and ask" list above *are* the hands-off handling. Each such stop is logged under `### Deferred (needs user input)` with enough context for the user to resume.

Never invent a default to keep moving. Conservative = fewer assumptions = stop and log.

## Never

- Start on `main`/`master` without explicit user consent if the plan specified a branch
- Skip the commit between phases
- Claim complete without running what you built
- Push to remote without explicit user consent
- Edit the Plan section to hide a deviation
- Edit an upstream spec file during execute (flag issues, don't mutate)
- Invent a silent fallback to avoid stopping
- Commit without running the plan-diff check and consistency pass
- (qwen-code) Announce parallel/background dispatch you cannot actually perform, or invent a host dispatch flag (`run_in_background`, per-agent model, worktree isolation) the build does not support — run serially and say so

## Terminal state

All phases done and committed → invoke `up:uverify`. Do not skip to review. Do not finish the branch yourself.
