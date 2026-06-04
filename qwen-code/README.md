# ultrapack (`up:`) — qwen-code extension

The qwen-code-native distribution of ultrapack: the same spec-driven, git-centered `up:` workflow, packaged as a qwen-code extension.

## Install

Needs the `qwen` CLI (`npm install -g @qwen-code/qwen-code@latest`, Node ≥ 22). From the cloned repo root:

```
qwen extensions install ./qwen-code
```

For development with live-reload, symlink instead of copy: `qwen extensions link ./qwen-code`.

Verify: `qwen extensions list` shows `up`; try `/up:make`. Manage with `qwen extensions update up`, `qwen extensions disable up`, `qwen extensions uninstall up`.

## Fidelity note

Some stages describe parallel / background subagent dispatch and per-agent worktree isolation. Those depend on host capabilities qwen-code may not yet expose; where unavailable, the workflow degrades to serial dispatch in a single worktree. The spec-driven, task-file-per-task flow is unchanged.

## More

- Workflow overview and the Claude Code install: [root README](../README.md).
- Loaded context and skill index: [QWEN.md](QWEN.md).
