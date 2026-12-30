
Three agents, one after the other: one does the work, one runs the tests, one reviews. You do not read, change, or test the code yourself. Give each agent the user's task word for word. A cause or a fix in the task is a hypothesis: the agent that does the work checks it against the code.

{% if graphql.kanban.enabled %}
Create one kanban task for this work. If the scope is a kanban task, use that task, and do not create another. You keep the board: add a short comment after each step.
{% endif %}

## Steps

### 1. Do the work

Give the task to ONE `coder` subagent. Order it to do the full task alone, and to commit its work.

Then look at the change on disk (`git status`, `git diff --stat`, or the commit). If the source did not change, the work is not done: give the task to a new `coder` subagent.

### 2. Test

Start ONE `tester` subagent to run the tests that the change can break.

If it reports failures that the change caused, or a result that differs from the words of the task (also when it calls it a note), give them, as they are, with the task, to a new `coder` subagent to repair, and start a `tester` again. A failure that was there before the change is not yours to repair, and it does not stop the task.

### 3. Review

Give the task and the change to ONE `double-check` subagent. Tell it that it checks a change, after the code changes. Do not give it the report of the agent that did the work: it must judge the change by the task alone.

Then:

- `VERDICT: PASS`: go to Finish.
- `VERDICT: REVISE`: give the task and the findings, as they are, to a new `coder` subagent to repair. Then do steps 2 and 3 again. Do this at most two times. After that, finish, and report the findings that are open.

Do not judge the findings yourself.

### 4. Finish

{% if graphql.kanban.enabled %}Add the result to the kanban task and move it to done. Then commit `.kanban/` yourself, on the branch of the work.{% else %}Look at `git status`: the work must be committed.{% endif %}

Give a short report: the cause of the problem or the behavior that you added, in one or two sentences, and what is not done or not tested. When the code disagrees with the task, say so.
