---
assignees:
- claude-code
position_column: todo
position_ordinal: '80'
title: Guard the code context verbs in code-map and code-debugging
---
## Why

A sandboxed session has no `tools.code_context` (FoundationModelsACPAgent ff2295dd, `ConfiguredTemplateGroups` in `Tools/ToolCatalog.swift`). Card ^eassaxr added the guard to code-commit, code-test and code-analyzing. Two more skills name the verbs with no guard.

## What

- `skills/code-map/SKILL.md`: each step calls a `tools.code_context` verb.
- `skills/code-debugging/SKILL.md`: phases 1 and 2 name `getSymbol`, `getCallgraph`, `getInboundCalls`, `getReferences`, `searchSymbol` and `grepCode`.

Use the template key `tools.codeContext.enabled`, with the `tools.files` verbs in the else branch, as `skills/code-analyzing/SKILL.md` does.

## Done when

- A render of each of the two skills with `tools.codeContext.enabled` false names no code context verb. #tools-reality