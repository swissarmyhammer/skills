---
comments:
- actor: wballard
  id: 01m96pr9m27xwje2hnc66qv18f
  text: 'Coordinator, 2026-12-06. Done in this step: the shell line of _partials/house-rules.md is behind tools.shell.enabled, with an else branch for a session that cannot run shell commands. Scope decision for the rest: no new skill for each tool, because the default agent sends a model to searchTools for the exact names, and a text that repeats those names goes out of date. Still to do, after the kanban contract tasks and the search work land (the operation names change there): undo and redo, rejectTask and the batch moves in the kanban skill; edit schedule in the monitor skill; the operations that the code-analyzing skill does not list (startLsp, stopLsp, the layers embedding and all, the scope file, severity).'
  timestamp: 2026-12-06T22:14:23.106852+00:00
- actor: claude-code
  id: 01m9fw7jzyng85yn6g69xm6dj6
  text: 'Waiting (2026-12-10): the code-analyzing part waits for FoundationModelsCodeContext step 5 (^w0vzrv0, the `code` tool and the GraphQL group `code` replace the code_context verbs), and the monitor part waits for a host to mount the new `schedules` tool of FoundationModelsAgents (main has no `schedule agent`, `cancel schedule` or `pause schedule`, and Multitool and ACPAgent do not mount `SchedulesTool`); undo and redo are in the kanban skill since 8c0839f, and only `rejectTask` and `moveTasks` (both on FoundationModelsKanban main) are still to add there.'
  timestamp: 2026-12-10T11:43:16.990265+00:00
- actor: claude-code
  id: 01m9fw90xv21tfy75c8bn6zkbq
  text: 'Blocked (2026-12-10), kanban part not written, no branch made: the order "code-mode form as the other operations of skills/kanban/SKILL.md" conflicts with "names from FoundationModelsKanban main". Main (9847ed15, 84 commits after b09cb46) has no `runKanban` and no code-mode form: its own skill (Documentation/kanban/SKILL.md, checked by KanbanSkillTests "The skill has no code-mode script") sends each document to the `graphql` tool, group `kanban`, as `mutation { kanban { reject(input: ...) } }` and `moveTasks`, and the group field is `reject`, not `rejectTask`. Inputs on main: reject takes `id`, `comment`, `column`, and one of `ordinal`, `before`, `after`, and gives the task; moveTasks takes `id` (a list), `column`, and one of `ordinal`, `before`, `after`, and gives the list of tasks. A person must choose: add the two in the old code-mode form, which main no longer has, or first sync skills/kanban/SKILL.md to the graphql form of main. The code_context and monitor parts still wait, as the comment before this one says.'
  timestamp: 2026-12-10T11:44:04.027367+00:00
- actor: claude-code
  id: 01m9fwaxtjc449edpwkbdbjtvr
  text: 'The kanban part is on the branch `kanban-graphql-form` (commit 2eb0e2f, worktree .claude/worktrees/kanban-graphql-form). skills/kanban/SKILL.md is now a copy of Documentation/kanban/SKILL.md from FoundationModelsKanban main 9847ed15, in the graphql form of group `kanban`, with `reject`, `moveTasks`, `trash` and `trashTasks`. It must not merge until FoundationModelsACPAgent moves to the new main of Kanban (ACPAgent b1f2493c still pins the old Kanban with code mode). The code_context and monitor parts still wait. Not changed: the source and this skill include `_partials/sah-findings-are-requirements`, but no layer has that partial, and do-task, planner, double-check and default still use the template key `tools.kanban.enabled`, which may need a new name for the graphql group.'
  timestamp: 2026-12-10T11:45:06.386418+00:00
- actor: claude-code
  id: 01m9fwdq85h1bj37ag1b8f20yh
  text: 'The monitor part is on the branch `monitor-schedules-graphql` of skills: `skills/monitor/SKILL.md` now uses the GraphQL group `schedules` (FoundationModelsAgents d960c04, Tests/Fixtures/schedules.graphql and SchedulesGraphGroup.swift), in the group form `mutation { schedules { add(input: …) } }`. It waits for the host (ACPAgent) to mount `schedules` in the `graphql` tool of a session. Still open elsewhere: `_partials/house-rules.md` names `schedule agent`, which Agents main no longer has.'
  timestamp: 2026-12-10T11:46:37.957860+00:00
- actor: claude-code
  id: 01m9fwfhvnx2zgb6w4s69p048m
  text: 'The monitor part is on branch `monitor-schedules-graphql` c8c936e (Agents d960c04). The guard `tools.agents.enabled` in house-rules is right: ACPAgent watcher/one, ToolCatalog.swift ~1451-1457, has no `schedules` key, and `schedules` is mounted with the agents group. That branch merges with ACPAgent''s joined set. The code_context part still waits for ^w0vzrv0.'
  timestamp: 2026-12-10T11:47:37.973150+00:00
- actor: claude-code
  id: 01m9fwfzx0qs4pr3d1z9v9yppz
  text: Kanban (foundationmodelskanban-a8) will drop the `sah-findings-are-requirements` include from Documentation/kanban/SKILL.md in its next merge and send the main id. When it lands, copy `kanban-graphql-form` again from that main; the copy should then be exact, with no local fix.
  timestamp: 2026-12-10T11:47:52.352533+00:00
- actor: claude-code
  id: 01m9grg2g9a4ayeahknwkgy04h
  text: |-
    ### implement — stuck
    - evidence: The "Sandboxed mode" item is done on skills main, not committed: `skills/code-analyzing/SKILL.md`, `skills/code-analyzing/references/rust.md`, `skills/code-commit/SKILL.md`, `skills/code-test/SKILL.md` (`_partials/house-rules.md` was done before). Checked with Stencil 0.15.1: the check failed before the edit, and after it all 12 renders (3 skills, shell on/off, codeContext on/off) pass. With both keys true, the text differs from the old text only in two `compatibility` lines and two paragraph splits.
    - blocker: the code_context operations that code-analyzing does not list (`startLsp`, `stopLsp`, the layers `embedding` and `all`, the scope `file`, the kinds `method` and `other`, `severity`) wait for step 5. FoundationModelsCodeContext origin/main 9006489 does not have it: `code-tool` 4ab88dd and `step5-old-tools` 1e311fb are not merged, and ^w0vzrv0 is in `todo` behind the gate ^8a7xmg0 ("the coordinator releases step 5"). FoundationModelsACPAgent origin/main ff2295dd still mounts the old surface (`composeCodeContext` calls `CodeContextTools.make` as group `code_context`). No branch was made for the new text: the host that will ship it does not exist yet.
    - note: `reference` files are never rendered (FoundationModelsSkills `ReadResource.swift`), thus rust.md now names no tool.
    - new card: ^9yc2h43, the same guard for code-map and code-debugging, which this card does not name.
    - seen, not changed: `agents/default/AGENT.md` and `_partials/house-rules.md` use `tools.ask.enabled`, but `ConfiguredTemplateGroups` of ACPAgent ff2295dd has no `ask` key, thus those blocks do not render on that host.
    - next: review and commit the sandbox changes. Do the rest when the coordinator releases step 5 and ACPAgent mounts the new surface.
  timestamp: 2026-12-10T19:57:15.145653+00:00
- actor: claude-code
  id: 01m9grjkwx77mep083203a4mxh
  text: |-
    ### review — clean
    - evidence: `review sha HEAD~1..HEAD` (c435acd, the sandboxed-mode item): 0 findings, 0 confirmed, 0 refuted. The engine reviewed 0 of 12 files: 8 under `.kanban/` are excluded by `.reviewignore`, and no validator matches `skills/code-analyzing/SKILL.md`, `skills/code-analyzing/references/rust.md`, `skills/code-commit/SKILL.md`, `skills/code-test/SKILL.md`. Thus `clean` means no findings, not that a validator read these texts.
    - next: the card is not done; moved back to `todo`. It has three waits:
      1. The code_context operations that code-analyzing does not list wait for FoundationModelsCodeContext step 5 (^w0vzrv0).
      2. The kanban part is on the unmerged branch `kanban-graphql-form` (tip 6c58197) and waits for a host (FoundationModelsACPAgent) release that moves to the new Kanban main.
      3. The monitor part is on the unmerged branch `monitor-schedules-graphql` (tip c8c936e) and waits for a host (FoundationModelsACPAgent) release that mounts `schedules` in the `graphql` tool.
  timestamp: 2026-12-10T19:58:38.493910+00:00
- actor: claude-code
  id: 01m9grk1dnaztpx2f7z4avs7a0
  text: |-
    ### finish iteration 1 — stuck
    - implement: changed (sandboxed-mode item, 4 files); the rest stuck
    - test: green — Stencil 0.15.1, 12 of 12 renders
    - commit: c435acd (read and pushed)
    - review: clean — 0 findings; the engine reviewed 0 files (no validator matches these .md files), so the diff was read by hand
    - stuck on: CodeContext step 5 (^w0vzrv0, not on origin/main 9006489); `kanban-graphql-form` 6c58197 and `monitor-schedules-graphql` c8c936e wait for the ACPAgent release
  timestamp: 2026-12-10T19:58:52.341530+00:00
- actor: claude-code
  id: 01m9hb5mbesjdeynm9270cryd1
  text: '2026-12-10, coordinator: hold `kanban-graphql-form` 71fb56f and `monitor-schedules-graphql` 648e7ae (both rebased on main) until TestudoApp''s main pins ACPAgent 9e021491 or later. Both forms are bound on 9e021491; the app''s pin a8047616 has neither. The coordinator sends the word at that pin; then merge and push both.'
  timestamp: 2026-12-11T01:23:35.918257+00:00
- actor: claude-code
  id: 01m9n24kj2kev653ajgracb0hm
  text: |-
    ### finish iteration 2 — stuck
    - implement: not run — every open part waits on an outside gate, so a run would be no-change
    - gates: (1) CodeContext step 5 (^w0vzrv0); (2) `kanban-graphql-form` 71fb56f and `monitor-schedules-graphql` 648e7ae held until TestudoApp main pins ACPAgent 9e021491 or later, then the coordinator sends the word (comment of 2026-12-10)
    - next: a person releases a gate; then run /finish on this card again
  timestamp: 2026-12-12T12:02:42.882530+00:00
- actor: claude-code
  id: 01m9nmxc5q1apdge0kt5vcy0qb
  text: |-
    ### finish iteration 3 — closed on the coordinator's word
    - reason: it waited on CodeContext step 5 and on the ACPAgent pin for the kanban and monitor branches; both gates are gone. The texts are on main 1dc2a1e in the final forms (code tool and group code, files without line anchors, shell run/read/search, paging on nextCursor, kanban and monitor in the graphql group form).
    - review: not run through the engine (no validator matches these .md files); a render check by the Skills engine session is pending and its findings come as new work.
  timestamp: 2026-12-12T17:30:48.887628+00:00
position_column: done
position_ordinal: 8b80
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