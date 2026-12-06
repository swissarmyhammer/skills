---
position_column: done
position_ordinal: '8580'
title: Correct the six statements that are wrong today
---
## Why

Rule of the user (2026-12-06): the texts of this repository must say what the tools really do. A read-only audit of 2026-12-06 compared about 190 statements with the code. Confirm each fact in the code before you change the text. Code paths are below /Users/wballard/github/swissarmyhammer/.

## What

1. `skills/kanban/SKILL.md:14` says 'There is no subtask API.' Wrong: `addChecklistItem`, `updateChecklistItem`, `deleteChecklistItem` exist (FoundationModelsKanban `GraphQL/Schema.swift:1394-1396`). Teach them, and remove the full-body rewrite of lines 150-165.
2. `skills/code-analyzing/SKILL.md:157-158`: the field is `sourceLayer`, with the values `liveLSP`, `lspIndex`, `treeSitter`, `none` (FoundationModelsCodeContext `Ops/LayeredContext.swift:9-22`). There is no `source_layer` and no `treesitter+lsp`.
3. `skills/code-test/SKILL.md:6`: `agent: tester` is not a frontmatter key of a skill (FoundationModelsSkills `Frontmatter/SkillFrontmatter.swift:240-266`); it only gives an UNKNOWN_KEY advisory. Remove it, and say in the text how the tester agent is started.
4. `README.md:20-22`: the host reads only `description` of `MARKETPLACE.md`; `name` is ignored and the display name is the id.
5. `skills/kanban/SKILL.md:4`: FoundationModelsACPAgent mounts the kanban tool, not Multitool.
6. `skills/kanban/SKILL.md:88,167`: `updateTask` also takes `ifVersion` (STALE_WRITE). Add it.

## Done when

- Each of the six texts agrees with the code, and the task has the code place for each one. #tools-reality