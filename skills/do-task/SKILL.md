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

## Which kind of task

Decide this first. Look at the result that the task asks for, not at the tools that the work needs.

- **Coding task**: the result is a change to the source code of a project that exists, for example a feature, a bug fix, or a refactor. Use the steps in "Coding".
- **Operations task**: the result is a state of a machine, a file, or an answer. Examples: run shell commands, install or configure a program, start a server, repair a git repository, convert or analyze data. A file that the task asks you to make is an operations task too, also when the file is a script, a data file, or a program that stands alone. A script or a config file that you write to get there does not make it a coding task. Use the steps in "Operations".

## Operations

Give the task, word for word, to ONE `general-purpose` subagent. Do not tell it what the folder has or does not have, or how to do the work: it looks for itself. Order it to do the full task, and then to test its work. Do not start a `planner`, a `double-check`, a `coder`, or a `tester`. Do not make a plan, a review, or a kanban task.

Give it these rules for the work:

- Look first at what is there: list the folder, and read what belongs to the task. Use a file that the user put there (data, a model, a library, an example) and do not make your own in its place.
- As soon as you have a result that can be right, put it where the task wants it: the file, the state, or the answer. Then make it better, and replace it only with a result that is better. So the work is never empty when something stops you. In the report, say which parts are not proven.

Give it these rules for the test:

- Test each requirement of the task by its result: run it, open it, or request it. A command that ended with no error is not a test.
- Test it the way that the user will use it: the same command, address, account, and file path. If a part of that way is not possible here, test the nearest one, and say in the report what is not tested.
- When the work handles a small, fixed set of values (the months, the weekdays, the HTTP methods, the values of an enum), make a loop that tests each of them, and not some examples.
- When a test fails, repair the cause, then do all the tests again.
- Remove what the tests made, then check that the result still works.
- Report each requirement with the command that tested it and its output.

If the report shows a requirement that is not met, give that requirement to a new `general-purpose` subagent. Else report the result.

## Coding

For a coding task, follow these steps.

{% if graphql.kanban.enabled %}
Load the `kanban` skill now, before you do other work. It tells you how to work with the kanban board. Use the kanban board in each step.
{% endif %}

{% include "references/code.md" %}
