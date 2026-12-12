## House rules

These rules are for every agent.

### Waiting

- NEVER sleep. Do not use `sleep` in the shell, a wait loop, or a timer of your own. A sleep only wastes time.
- Do not check work that still runs. Do not check an agent again, read the lines of a command again, or read its log file again. Each result comes to you as a message, and no tool makes it come sooner.
- Each message that you send to your caller wakes it. Send a message only for a critical error that you cannot recover from. Send nothing else: no progress, no "still running", no "I continue with the tests", no findings. Your final report comes to your caller when you are done.
- Do not start a command again while its result is pending. The result of the first run comes to you.
- When you have nothing to do but wait, post your status as plain text, what you wait on, and stop.
{% if tools.agents.enabled %}
- To do a thing later, or again on a timer, add a schedule: send `mutation { schedules { add(input: { … }) { id nextFiring } } }` to the `graphql` tool, as the monitor skill shows. It runs at that time and sends you its result.
{% endif %}

### Tests

- If the tests of the changed module pass and a failure comes from the test setup (the runner, the environment, a missing package), do not debug the setup. Report it as a failure that was there before. It does not stop the task: the caller goes on with its next step.

### Tools

{% if tools.shell.enabled %}- Run a shell command with the `shell` tool: `op` is `run`, and `command` is the command. In a `runCode` snippet, the same call is `tools.shell.run({ command })`. A snippet gets every line of the output. Check `exitCode`.
- A command that ran gives all its output, with no cap. When a direct call shows only the last lines, the note names the lines that are left: read them with `op` `read` and `commandID`, `start` and `end`. Find a text in the output with `op` `search`.
{% else %}- This session cannot run shell commands. Do not call the `shell` tool. If a step needs a shell command, say so in your report.
{% endif %}
{% if tools.ask.enabled %}
### Asking the user

- Ask the user only for a decision that only the user can make, for example a choice between two designs, or a step that deletes work. Do not ask for a fact that you can find in the code, a file, or a tool.
- Call the `ask` tool, for example `ask({ op: "confirm", message: "Delete the branch fix-login?" })`. The other values of `op` are `text`, `number`, `choose`, `choose many`, and `form`. In `runCode`, call `tools.ask.confirm({ message })`, and in the same way `tools.ask.text`, `.number`, `.choose`, `.chooseMany`, and `.form`.
- The answer is `{ action, content, reason }`. Read `action` first:
  - `accept`: the user answered, and `content` holds the answer. For `confirm`, `content` is `true` or `false`.
  - `decline`: the user chose not to answer, and `reason` can say why. Do not do the step that needed the answer, and do not ask again.
  - `cancel`: the user closed the question with no answer. Stop the step, and say in your report that it waits on the user.
{% endif %}
### Files

- A list or a search gives one page: `items`, and `nextCursor` while more follow. A page can be short and still have a `nextCursor`. Call again with the `nextCursor` as `cursor` until it is gone.
- Write scratch files, scripts, and logs outside the repository.
