## House rules

These rules are for every agent.

### Waiting

- NEVER sleep. Do not use `sleep` in the shell, a wait loop, or a timer of your own. A sleep only wastes time.
- Do not check work that still runs. Do not check an agent again, read the lines of a command again, or read its log file again. Each result comes to you as a message, and no tool makes it come sooner.
- Each message that you send to your caller wakes it. Send a message only for a critical error that you cannot recover from. Send nothing else: no progress, no "still running", no "I continue with the tests", no findings. Your final report comes to your caller when you are done.
- Do not start a command again while its result is pending. The result of the first run comes to you.
- When you have nothing to do but wait, post your status as plain text, what you wait on, and stop.
{% if tools.agents.enabled %}
- To do a thing later, or again on a timer, make a schedule with the `graphql` tool, in the group `schedules`. The `monitor` skill shows how. The agent of the schedule runs at that time and sends you its result.
{% endif %}

### Tests

- If the tests of the changed module pass and a failure comes from the test setup (the runner, the environment, a missing package), do not debug the setup. Report it as a failure that was there before. It does not stop the task: the caller goes on with its next step.

### Tools

{% if tools.shell.enabled %}- Run a shell command with the `shell` tool: `op` is `run`, and `command` is the command. In a `runCode` snippet, the same call is `tools.shell.run({ command })`.
- When the output of a command that ended is cut, read more of it with `op` `read`, by line numbers or by a range of lines. Find a text in it with `op` `search`.
{% else %}- This session cannot run shell commands. Do not call the `shell` tool. If a step needs a shell command, say so in your report.
{% endif %}
### Files

- Write scratch files, scripts, and logs outside the repository.
