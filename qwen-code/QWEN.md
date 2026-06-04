# ultrapack (`up:`) — qwen-code extension

Spec-driven, git-centered development workflow. One task = one file at `docs/tasks/<slug>.md`, evolving Design → Plan → Verify → Conclusion. Any fresh session resumes from the task file.

## Entry point

`/up:make <task description>` orchestrates the full flow: design → plan → execute → verify → review → docs. Prefix the description with `handsoff` to minimize prompts: `/up:make handsoff <task>`.

## Stage skills (driven by `/up:make`, or invoked directly)

- `up:udesign` — turn an idea into a validated spec: invariants (IV), principles (PC), assumptions (AS), unknowns (UK).
- `up:uplan` — turn the spec into a concrete, phased implementation plan.
- `up:uexecute` — implement the plan phase by phase, committing incrementally.
- `up:uverify` — attack the change with positive / negative / invariant checks before claiming done.
- `up:ureview` — independent review against design + plan.
- `up:udebug` — four-phase root-cause investigation for any bug.
- `up:udocument` — guidance for writing and editing documentation.

## Discipline skills

`up:test-driven-development`, `up:git-worktrees`, `up:handsoff` (the `handsoff` contract), `up:job-guardian` (babysit a long-running job).

## Subagents

`up:implementer`, `up:reviewer`, `up:explorer`, `up:researcher`, `up:summarizer` — dispatched by the stage skills.

## Note for qwen-code

Some stages describe parallel / background subagent dispatch and per-agent worktree isolation. Those rely on host capabilities qwen-code may not yet expose; where unavailable, the workflow degrades to serial dispatch in a single worktree. The spec-driven, task-file-per-task flow is unchanged.
