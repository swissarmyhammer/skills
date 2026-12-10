---
assignees:
- claude-code
comments:
- actor: claude-code
  id: 01m9grrbf2t8c33aj1vnc5tfmd
  text: |-
    ### implement — changed
    - evidence: skills/code-debugging/SKILL.md. Guarded three shell-dependent instructions with tools.shell.enabled: Phase 1 step 2 (git diff and recent commits), Phase 1 step 4 (run the system), Phase 4 step 1 (run the test). Else texts: run no git command, read with tools.files.read, say in the report what was not read or run. Rendered with Stencil 0.15.1 in all four shell/codeContext combinations (4 OK); shell=false renders hold no git diff text and no template tags; codeContext=false renders hold no getSymbol.
    - next: /review
  timestamp: 2026-12-10T20:01:46.466720+00:00
- actor: claude-code
  id: 01m9grvcjv912z50f3yd5jz9bt
  text: |-
    ### review — clean
    - evidence: `review sha HEAD~1..HEAD` (2f654c9). 0 findings, 0 confirmed, 0 refuted. 0 files reviewed, 5 not reviewed: no validator matches skills/code-debugging/SKILL.md; 4 .kanban/ files excluded by .reviewignore. The engine did not analyze the change.
    - next: none; task moved to done
  timestamp: 2026-12-10T20:03:25.915648+00:00
- actor: claude-code
  id: 01m9grvn3p8ek35rwjthrqcbjb
  text: |-
    ### finish iteration 1 — clean
    - implement: changed — 1 file
    - test: green — Stencil 0.15.1, 4 of 4 renders
    - commit: 2f654c9 (read by hand, pushed)
    - review: clean — 0 findings; the engine matched no validator to this .md file
  timestamp: 2026-12-10T20:03:34.646520+00:00
position_column: done
position_ordinal: 8a80
title: Guard the git commands in code-debugging
---
## Why

A sandboxed session has no shell. `skills/code-debugging/SKILL.md`, Phase 1, step 2, tells the model to read `git diff` and the recent commits, with no guard. Found during ^9yc2h43, which covers only the code context verbs.

## What

- Guard the step with `tools.shell.enabled`, as `skills/code-test/SKILL.md` does. Give the else branch a form that needs no shell.

## Done when

- A render of `code-debugging` with `tools.shell.enabled` false tells the model to run no git command. #tools-reality