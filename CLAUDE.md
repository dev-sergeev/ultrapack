# ultrapack

Claude Code plugin for spec-driven, git-centered development. Distributed as a GitHub-native marketplace: the repo root is a marketplace (`.claude-plugin/marketplace.json`) that contains one plugin, `up`, under `plugins/up/`.

## Repo layout

- `.claude-plugin/marketplace.json` — marketplace manifest (lists `up`)
- `plugins/up/.claude-plugin/plugin.json` — plugin manifest
- `plugins/up/{skills,commands,agents,hooks}/` — plugin contents
- `qwen-code/` — qwen-code-native port of the plugin (manifest `qwen-extension.json`; `commands/`, `skills/`, `agents/`, `QWEN.md`)
- `docs/tasks/*.md` — task files (design + plan + conclusion per task)
- `README.md`, `CLAUDE.md` — repo docs

Everything under `plugins/up/` loads into Claude Code; everything under `qwen-code/` loads into the `qwen` CLI. The rest (`docs/`, README, CLAUDE.md) is repo-only.

## Naming

Internal plugin name: `up`. Slash/skill invocations use the `up:` prefix: `/up:make`, `up:udesign`, `up:reviewer`. Process skills are `u`-prefixed (`udesign`, `uplan`, `uexecute`, `uverify`, `ureview`, `udebug`, `udocument`) to dodge collisions with Claude Code built-ins.

## qwen-code distribution

`qwen-code/` is a hand-authored mirror of `plugins/up/` as a qwen-code extension — the same `up:` workflow for the `qwen` CLI. Install: see README → "Install for qwen-code". Origin and rules: `docs/tasks/qwen-code-port.md`.

The two trees are independent copies, not generated. When you change a skill / command / agent under `plugins/up/`, mirror it under `qwen-code/` (and vice versa), applying the host translations:

- `$ARGUMENTS` / `ARGUMENTS:` → `{{args}}` (commands)
- skill & agent frontmatter `name:` → `up:<name>`; commands carry only `description:` (namespace from `commands/up/`)
- agent `tools:` Claude → qwen-code names (`Read`→`read_file`+`read_many_files`, `Bash`→`run_shell_command`, `Grep`→`grep_search`, `Glob`→`glob`, `Edit`→`edit_file`, `Write`→`write_file`, `WebSearch`→`web_search`, `WebFetch`→`web_fetch`); `model:` → `inherit`
- doc refs `plugins/up/skills/_X.md` → `skills/_X.md`; `CLAUDE.md` → `QWEN.md`
- a `> **qwen-code note:**` + working fallback wherever a Claude-Code-only mechanic is named (parallel/background dispatch, worktree isolation, `ScheduleWakeup`/`Monitor`/`PushNotification`, `/memory`, Context7)
- keep agent `description:` frontmatter strict-YAML-valid — quote or block-scalar (`>-`) any value containing `:` or `"`

## Design principles

- **Minimal** — only skills we actually use; no speculative additions
- **Doc-only** — no runtime code, no unit tests; verification is install-and-invoke

## Versioning

Plugin version lives in `plugins/up/.claude-plugin/plugin.json`. Always bump the patch digit (`x.y.Z`) when merging, finalizing, or otherwise landing changes on `main`. Default to patch; ask before bumping minor (`x.Y.z`) or major (`X.y.z`). `qwen-code/qwen-extension.json`'s `version` mirrors the plugin version — bump both together.
