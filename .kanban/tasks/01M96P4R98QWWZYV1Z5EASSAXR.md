---
position_column: todo
position_ordinal: '8380'
title: Texts for the tools that a session gets and no text names
---
## Why

The audit of 2026-12-06 found tools of FoundationModelsACPAgent `Tools/ToolCatalog.swift` that no skill, agent or partial names. A model then guesses. Rule of the user: the texts say what the tools really do.

## What

Before text: send the coordinator a short proposal of which tools need a skill and which need one line in an agent or partial (the design leaves discovery to `searchTools`, see `agents/default/AGENT.md:49-53`; do not write a text that repeats what `searchTools` gives).

- Not named at all: `rules`, `models`, `mcpServers`, `tools.settings`, `tools.git`, `tools.web`, `tools.environment`, `tools.snapshots`, `marketplaces` (new tool of FoundationModelsMarketplaces).
- `skills` tool: no text names the operation (`use skill`, `show skill`).
- `agents` tool: 'start ONE planner' with no operation name; `edit schedule` and `sessionId` of `list schedules` are not in `skills/monitor/SKILL.md`.
- kanban: undo and redo, the batch mutations, `rejectTask`, `Task.timeline`, `board.history(since:)`, the board and column mutations.
- code_context (`skills/code-analyzing/SKILL.md:86-123`): `startLsp`, `stopLsp`, the layers `embedding` and `all` of `rebuildIndex`, the scope `file` of `getBlastradius`, the kinds `method` and `other`, `severity` of `getDiagnostics`.
- Sandboxed mode: `_partials/house-rules.md:22`, `skills/code-commit/SKILL.md:11`, `code-test` and `code-analyzing` tell the model to use `tools.shell` and `tools.code_context`, which a sandboxed session does not have (`ToolCatalog.swift:693-699`). Use the template keys `tools.shell.enabled` and `tools.codeContext.enabled`.
- The `sessions` skill is a built-in of Multitool, outside this repository, and `agents/default/AGENT.md:4` preloads it. Say in the proposal if it must move here.

## Done when

- The proposal is accepted and the texts are written; each operation name in a text is checked against the code. #tools-reality