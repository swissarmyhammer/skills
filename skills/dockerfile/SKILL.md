---
name: dockerfile
description: Use when the project has a Dockerfile for development or for tests, or when the user asks for a container environment. Tells how to run commands in it and how to change it.
user-invocable: false
license: MIT OR Apache-2.0
compatibility: Requires the `shell` tool of a host such as FoundationModelsMultitool.
---

# Run commands in the environment of a Dockerfile

{% if tools.shell.enabled %}
Give the path of the Dockerfile as `dockerfile`: `tools.shell.run({ command, dockerfile: "env/Dockerfile" })`.

- Each Dockerfile has its own disk. A program that you installed in one environment is not in an other one, so give the same `dockerfile` for each command of that work.
- A Dockerfile that only builds the release often has no test tools. Then use the default environment.
- Do not add a Dockerfile to the project only to install a missing program: it is a file that the user did not ask for. Install the program in the default environment.

## Change a Dockerfile

- Put each program that must stay in the Dockerfile. When a build gives a new result, the environment starts with a fresh disk, and what you installed by hand is gone.
- A changed Dockerfile builds again at the next command. Only a change of its text does this, not a change of a file that it copies. To get a new build then, change a comment in it.
- When the build fails, the answer tells why, and names the line when it is known. Correct the Dockerfile and run the command again.
{% else %}
This session cannot run shell commands. Do not call the `shell` tool. Say so in your report.
{% endif %}
