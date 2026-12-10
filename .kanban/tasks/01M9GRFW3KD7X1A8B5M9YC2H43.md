---
assignees:
- claude-code
comments:
- actor: claude-code
  id: 01m9grmh0e2f9t2ahe6h26y6ej
  text: |-
    ### implement — changed
    - evidence: 2 files — skills/code-map/SKILL.md, skills/code-debugging/SKILL.md. Both follow c435acd: `{% if tools.codeContext.enabled %}` with a `tools.files` else branch. Neither skill has a references/ directory. In code-map, the step numbers, the "Index layers" report line and the call graph rule are also conditional.
    - verification: Stencil 0.15.1 render of each file in all 4 shell x codeContext combinations, no errors. With codeContext false, no code context verb is named (HEAD: 10 matching lines in code-map, 4 in code-debugging). The only remaining mentions of `tools.code_context` in code-map are the "Do not call" sentence and the `compatibility` line, the same as code-analyzing. With codeContext true, the render differs from HEAD only in blank lines and the code-map `compatibility` line. dump validators: 0 rules for .md.
    - found: code-debugging still says to read `git diff` with no shell guard; new card ^7vzgzvh.
    - next: /review. Not committed.
  timestamp: 2026-12-10T19:59:41.070922+00:00
position_column: doing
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