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

Give the task, as it is, to ONE `general-purpose` subagent. Order it to do the full task, and then to test its work. Do not start a `planner`, a `double-check`, a `coder`, or a `tester`. Do not make a plan, a review, or a kanban task.

Give it these rules for the test:

- Test each requirement of the task by its result: run it, open it, or request it. A command that ended with no error is not a test.
- Test it the way that the user will use it: the same command, address, account, and file path. If a part of that way is not possible here, test the nearest one, and say in the report what is not tested.
- When a test fails, repair the cause, then do all the tests again.
- Remove what the tests made, then check that the result still works.
- Report each requirement with the command that tested it and its output.

If the report shows a requirement that is not met, give that requirement to a new `general-purpose` subagent. Else report the result.

## Coding

Give the task, word for word, to ONE `general-purpose` subagent. Order it to do the full task alone: read the code, make the change, write its tests, use the change as a user does, run the tests, and commit when the task asks for it. Do not start a `planner`, a `double-check`, or a `coder`. Do not make a plan, a review, or a kanban task.

Then start ONE `tester` subagent to run the tests of the project that the change can break. If it reports failures that the change caused, give them, as they are, with the task, to a new `general-purpose` subagent, and start a `tester` again. Else report the result.
