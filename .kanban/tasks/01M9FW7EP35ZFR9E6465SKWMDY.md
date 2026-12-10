---
assignees:
- claude-code
comments:
- actor: claude-code
  id: 01m9g5yztv7r0gz6c3mnv96ww1
  text: |-
    Picked up for the ask text only (caller's scope: branch `ask-tool-text` from skills main ea4169d, guard `tools.ask.enabled`, which ACPAgent adds with s5ars3s; ToolCatalog.swift:1391 on watcher/one 89e2f231).
    Research, Multitool 984ead5b (read with git show):
    - Op names come from ModelOperationName.of (Extras OperationEvents/ModelOperationName.swift): `choose many` / `chooseMany`. Ops in AskTool.operations: TextAsk, NumberAsk, ConfirmAsk, ChooseAsk, ChooseManyAsk, FormAsk.
    - `action` = `response.action.rawValue` (Multitool AskQuestion.swift:55, renderAnswer). The type is ElicitationResponse.Action in Extras Sources/FoundationModelsExtras/OperationEvents/Elicitation.swift:759-768: `accept`, `decline`, `cancel`. Doc: Multitool AskTool.swift:36-40. `content` is null unless accept (AskQuestion.swift:56); `reason` is null on accept.
    - Do not confuse with Extras ElicitationAction (Elicitations/ElicitationAnswer.swift:7), the GraphQL enum ACCEPT/DECLINE/CANCEL/SELECT; the ask tool does not use it.
    - Stencil missing variable: false, no error. Extras TemplateEngine.swift:304-313 builds `Environment(loader:)` with no strict option; Stencil 0.15.1 (exact pin, Extras Package.swift:49) Variable.resolve returns nil on a missing bit (Sources/Stencil/Variable.swift:79-80), and VariableExpression.evaluate gives false for nil (Sources/Stencil/Expression.swift:57-75).
    - Found: AGENT.md's list "Your own tool calls are only: ..." would forbid the lead to call `ask`; the edit adds it there under the same guard.
  timestamp: 2026-12-10T14:33:20.987488+00:00
- actor: claude-code
  id: 01m9g616bew5czsd3wb4nagvw8
  text: |-
    Landed on branch `ask-tool-text` (from main ea4169d) as commit 9662642. Not merged, not pushed.
    - _partials/house-rules.md: new section "### Asking the user" under `{% if tools.ask.enabled %}`. It says when to ask, gives one direct example `ask({ op: "confirm", message: "Delete the branch fix-login?" })`, the script form `tools.ask.confirm` / `.text` / `.number` / `.choose` / `.chooseMany` / `.form`, and what to do with `accept` / `decline` / `cancel`.
    - agents/default/AGENT.md: a guarded Tools line (ask for a decision only the user can make, do not give it to an agent), and `, ask the user` added under the same guard to the list "Your own tool calls are only".
    - Check: I rendered AGENT.md (with the house-rules include) through Stencil 0.15.1 using the `tools` map with ask true, ask false, and no ask key. The output with no key is byte-for-byte the same as with false, and gives no error. So the branch can merge before ACPAgent adds the key (s5ars3s).
    - The card's other parts (monitor items, template flags, branch tool-surface) are out of scope for this pass. The caller limited it to the ask text.

    ### implement — changed
    - evidence: 2 files — _partials/house-rules.md, agents/default/AGENT.md; commit 9662642
    - next: /review
  timestamp: 2026-12-10T14:34:33.198556+00:00
- actor: claude-code
  id: 01m9g61taysq4wf7s2ammntk22
  text: The ask text is pushed to skills main 9662642, guarded by `tools.ask.enabled`. A missing key renders as false (Stencil 0.15.1 Expression.swift:57-75; render test with no key, false and true), so it appears once ACPAgent s5ars3s adds the key. The monitor part is superseded by `monitor-schedules-graphql`. The template-flag rename is not built (ACPAgent v49kqhc), and the map stays `tools.<name>.enabled`. Nothing is left for the draft branch tool-surface from the corrections file.
  timestamp: 2026-12-10T14:34:53.662375+00:00
position_column: done
position_ordinal: '8880'
title: Apply SKILLS-tool-surface-corrections.md to the branch tool-surface
---
Source: /tmp/sah-shared/SKILLS-tool-surface-corrections.md (2026-12-08 10:11; the only copy, confirmed by foundationmodelsskills-5d). Target: branch `tool-surface` (0c1f7ac, a draft, not for main until the surface is built).
- MONITOR part (corrections items 1-8): superseded by branch `monitor-schedules-graphql` c8c936e (Agents d960c04). Do not apply it on tool-surface.
- TEMPLATE FLAGS: `graphql.<group>.enabled` is NOT built (ACPAgent v49kqhc, blocked on step 5). Today the template map is `tools.<name>.enabled` with the keys files, shell, skills, agents, codeContext, web, git, environment, kanban and mcp (ACPAgent watcher/one ToolCatalog.swift ~1451-1457). Keep `tools.kanban.enabled`.
- ASK: on Multitool main 984ead5b. Direct form: `ask({ op: "text" | "number" | "confirm" | "choose" | "choose many" | "form", … })`. Snippet form: `tools.ask.text/.number/.confirm/.choose/.chooseMany/.form`. Arguments: text{message, format?, pattern?}; number{message, min?, max?, integer?}; confirm{message}; choose{message, options}; choose many{message, options, min?, max?}; form{message, requestedSchema? (an object or JSON text), sensitive?}. The result is `{ action, content, reason }`. There is no `elicit` global and no `url`. OPEN: ACPAgent's tools map has no `ask` key, so there is no guard key for the text yet (asked ACPAgent 2026-12-10).