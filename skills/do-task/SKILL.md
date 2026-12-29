---
name: do-task
description: Use this skill when presented with a task.
user-invocable: false
license: MIT OR Apache-2.0
---

## Scope

The task is the user's prompt. When the caller gives a scope, it is in this block. An empty block means that the scope is the user's prompt alone.

```
$ARGUMENTS
```

{% if graphql.kanban.enabled %}
## Kanban

Load the `kanban` skill now, before you do other work. It tells you how to work with the kanban board.

Use the kanban board in each step of this skill.

{% endif %}
## Which kind of task

Decide this first. Look at the result that the task asks for, not at the tools that the work needs.

- **Coding task**: the result is a change to the source code of a project, for example a feature, a bug fix, or a refactor. Use the steps in "Coding".
- **Operations task**: the result is a state of a machine, a file, or an answer. Examples: run shell commands, install or configure a program, start a server, repair a git repository, convert or analyze data. A script or a config file that you write to get there does not make it a coding task. Use the steps in "Operations".

## Operations

Give the task, as it is, to ONE `general-purpose` subagent. Order it to do the full task, and then to check the result on the machine against each requirement of the task. Do not start a `planner`, a `double-check`, a `coder`, or a `tester`.

If its report shows a requirement that is not met, give that requirement to a new `general-purpose` subagent. Else report the result.

## Coding

For a coding task, follow these steps.

{% include "references/code.md" %}
