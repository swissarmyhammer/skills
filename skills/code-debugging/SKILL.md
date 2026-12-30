---
name: code-debugging
description: Use when a test fails, a build fails, or the code does not do what it must do. Find the root cause before you change code.
user-invocable: false
license: MIT OR Apache-2.0
---

# Debugging

**Find the root cause before you change code. A change to a symptom is a failure.**

Use this skill for each technical problem: a test failure, a bug, behavior that you did not expect, a performance problem, a build failure, or an integration problem. Use it also when the problem looks simple, when a fix looks obvious, and when a fix did not work.

Do the four phases in sequence. Complete each phase before you start the next phase.

## Phase 1: Find the cause

1. **Read the error.** Read all of the error message, the warnings, and the stack trace. Write down the file, the line, and the error code.
2. **Examine the recent changes.** {% if tools.shell.enabled %}Read `git diff` and the recent commits. Look for new dependencies, configuration changes, and differences in the environment.{% else %}This session has no shell. Run no git command. Use `tools.files.read` to read the files that the error names, and look in them for new dependencies and configuration changes. You cannot read the diff or the recent commits. Say in your report that you did not read them.{% endif %}
3. **Trace the bad value back to its source.** Use the `code-analyzing` skill:
{% if tools.code.enabled %}
   - `symbol(name:)` in the group `code` of the `graphql` tool gives the source of the function that fails, with its `source`.
   - `callers` of that symbol gives its callers. The `callers` of a position asks the language server.
   - `references` of a position gives each use of the value.
{% else %}
   - `tools.files.search({ pattern: "<name of the function that fails>" })` gives where it is. `tools.files.read` gives its source.
   - A search for the name of the function gives its callers.
   - A search for the name of the value gives each use of the value.
{% endif %}

   Go back through the callers until you find where the bad value starts. The fix goes there, not where the error shows.
4. **In a system with many components, find the component that fails.** Examples are CI → build → signing, and API → service → database. {% if tools.shell.enabled %}At each boundary, log the data that goes in, the data that comes out, and the configuration. Run one time. Then examine only the component where the data becomes bad.{% else %}At each boundary, use `tools.files.read` to read the code that handles the data that goes in, the data that comes out, and the configuration. This session has no shell, so you cannot run the system. Say in your report that you did not run it. Then examine only the component where the data becomes bad.{% endif %}

## Phase 2: Compare with code that works

1. Find code in the same repository that is similar and that works. {% if tools.code.enabled %}Use the `search symbols` operation of the `code` tool, and `grep` in the group `code`.{% else %}Search by text with `tools.files.search({ pattern })`, and by name with `tools.files.search({ glob })`.{% endif %}
2. If you use a pattern, read all of the reference code. Do not read only a part of it.
3. List each difference between the code that works and the code that fails. Do not ignore a small difference.
4. Find what the code needs: other components, settings, configuration, and the environment.

## Phase 3: Make hypotheses

1. Write one to three hypotheses. Write each one as: "X is the root cause, because Y". Make each one specific.
2. For each hypothesis, look for code that shows that it is false: a caller, a branch, or a test that disagrees. Keep the hypotheses that survive.
3. If no hypothesis survives, go back to Phase 1. If you do not understand a part, say "I do not understand X". Do not guess.

## Phase 4: Test the hypotheses

1. Write a test that fails because of the root cause. Follow the `code-tdd` skill.{% if not tools.shell.enabled %} This session has no shell, so you cannot run the test. Say in your report that you did not run it.{% endif %}
2. Make one change at the root cause. Do not make more than one change at a time.

## Tests that fail only sometimes

### Tests pass one at a time but fail in parallel ("address in use", missing files)

The tests share a state that changes, for example the current directory, an environment variable, a fixed port, or a shared temporary file. Give each test its own temporary directory, and bind port `0`. If tests must not run at the same time, use the isolation method of the language on only those tests. The reference file of the language in the `code-analyzing` skill tells how. Do not stop parallel runs for all of the tests, for example with `--test-threads=1`. It hides the bug.

### A test is flaky (it fails one time and passes a different time)

The cause is something that is not deterministic, for example timing, an iteration with no order, the clock, or an external state. Do not run the test in a loop to find the cause. Read the test and the code under test. Find the cause in the code:

- An iteration over a `HashMap`, `HashSet`, `dict`, or `Set` with no sort
- A `sleep`, a timeout, or a wait for a background task
- The system clock, or a random number generator with no seed
- A shared port, current directory, environment variable, or temporary file

Remove the cause. Sort the iteration, inject a clock, give a seed to the random number generator, or wait for a signal and not for a timer. Do not add retries. Then run the test one time.
