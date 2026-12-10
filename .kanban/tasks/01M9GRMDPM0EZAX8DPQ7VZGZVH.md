---
assignees:
- claude-code
position_column: todo
position_ordinal: '8280'
title: Guard the git commands in code-debugging
---
## Why

A sandboxed session has no shell. `skills/code-debugging/SKILL.md`, Phase 1, step 2, tells the model to read `git diff` and the recent commits, with no guard. Found during ^9yc2h43, which covers only the code context verbs.

## What

- Guard the step with `tools.shell.enabled`, as `skills/code-test/SKILL.md` does. Give the else branch a form that needs no shell.

## Done when

- A render of `code-debugging` with `tools.shell.enabled` false tells the model to run no git command. #tools-reality