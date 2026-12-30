## House rules

These rules are for every agent.

### Waiting

- NEVER sleep. Do not use `sleep` in the shell, a wait loop, or a timer of your own. A sleep only wastes time.
- Do not check work that still runs. Do not check an agent again, read the lines of a command again, or read its log file again. Each result comes to you as a message, and no tool makes it come sooner.
- Each message that you send to your caller wakes it. Send a message only for a critical error that you cannot recover from. Send nothing else: no progress, no "still running", no "I continue with the tests", no findings. Your final report comes to your caller when you are done.
- Do not start a command again while its result is pending. The result of the first run comes to you.
- Give a time limit to a throwaway test script that you wrote. Your report does not reach your caller while a call of yours still runs. So before you report, stop each call that you do not need: `await cancel("<completion token>")` in `runCode`.
- When you have nothing to do but wait, post your status as plain text, what you wait on, and stop.
{% if tools.agents.enabled %}
- To do a thing later, or again on a timer, add a schedule: send `mutation { schedules { add(input: { … }) { id nextFiring } } }` to the `graphql` tool, as the monitor skill shows. It runs at that time and sends you its result.
{% endif %}

### Tests

- If the tests of the changed module pass and a failure comes from the test setup (the runner, the environment, a missing package), do not debug the setup. Report it as a failure that was there before. It does not stop the task: the caller goes on with its next step.
{% if tools.shell.enabled %}- In a container, a program or a package that is not installed is not such a failure. Install it, then run the tests. "Where a command runs" tells how.
{% endif %}
{% if tools.shell.enabled %}
### Where a command runs

The description of the shell tool (`tools.shell.run`) tells where a command runs: on the Mac, or in a container. When it tells of a container:

- It is a small system (Linux, arm64). It can have no `git`, no `python3` and no compiler. You are `root` there, and what you install stays there for the next commands and sessions of this project.
- When a command gives `not found`, install the program with the package manager, then run the command again. On Ubuntu: `apt-get update && apt-get install -y git python3 python3-venv`. Do not search the disk for the program, and do not go on without it.
- A Dockerfile defines an other environment. Give its path as `dockerfile`, for example `tools.shell.run({ command, dockerfile: "env/Dockerfile" })`. Each Dockerfile has its own disk: a program that you installed in one environment is not in an other one, so give the same `dockerfile` for each command of that work.
- Use a Dockerfile only when the project has one for development or for tests, or when the user asks for one. A Dockerfile that only builds the release often has no test tools: then use the default environment. For a program that is only missing, install it as above. Do not add a Dockerfile to the project for that: it is a file that the user did not ask for.
- When you write or change a Dockerfile, put each program that must stay in it. A changed Dockerfile builds again at the next command. When the build gives a new result, the environment starts with a fresh disk: what you installed by hand is gone. When the build fails, the answer tells why, and names the line when it is known. Correct the Dockerfile and run the command again. Only a change of the text of the Dockerfile builds it again, not a change of a file that it copies: change a comment in it to get a new build.
- The programs of the Mac are not there: no Homebrew, no `/Users/<name>/.local`, no Xcode. A program or an environment in the project folder that was built on the Mac (`.venv`, `node_modules` with native parts, `.build`, `target`) does not run there. Do not delete it or build it again in its place: the user needs it on the Mac. Make your own outside the project folder, for example in `/root`. That is also faster.
- When the description shows `on`, use `on: "mac"` only for work that needs the Mac, for example `xcodebuild` or `swift` with the Apple SDKs. A program that is only not installed in the container is no reason to use the Mac.
{% endif %}
### Tools

{% if tools.shell.enabled %}- Run a shell command with the `shell` tool: `op` is `run`, and `command` is the command. In a `runCode` snippet, the same call is `tools.shell.run({ command })`. A snippet gets every line of the output. Check `exitCode`.
- A command that ran gives all its output, with no cap. Read some lines of it with `op` `read` and `commandID`, `start` and `end`. Find a text in it with `op` `search`.
{% else %}- This session cannot run shell commands. Do not call the `shell` tool. If a step needs a shell command, say so in your report.
{% endif %}
{% if tools.files.enabled %}- A tool result that is too large for the context goes whole to a file. The answer then gives the path of the file, with only the first and the last lines. Read more of the file with the `files` tool: `read` with a line range, or `search` for a text.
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
