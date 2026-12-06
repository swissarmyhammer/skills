---
position_column: done
position_ordinal: '8680'
title: Remove the five contradictions between the agent and skill texts
---
## Why

Two texts that contradict each other cannot both say what happens. From the audit of 2026-12-06. Decide each one from what the agents really do today; where the correct behavior is a decision of the user, ask the coordinator, one question at a time.

## What

1. `agents/tester/AGENT.md:13-15` (do not correct failing tests) against `skills/code-test/SKILL.md:59,61,74-82` (correct each failure); the tester loads that skill.
2. `skills/code-test/SKILL.md:131` (all failures are related) against `agents/tester/AGENT.md:20,24`, `_partials/house-rules.md:18`, `skills/do-task/references/code.md:56` (a failure that was there before is a separate class).
3. `agents/tester/AGENT.md:19` (the full suite one time) against `skills/code-test/SKILL.md:30-33` (only the scope).
4. `agents/default/AGENT.md:28,40` (the lead reads no source and runs no test; a coder does the test step) against `skills/do-task/references/code.md:44` (look at the diff) and `skills/code-tdd/SKILL.md:39` (the tester agent runs the tests).
5. `skills/code-tdd/SKILL.md:81` says three things and lists two.
Also: the typo 'make a code changes' in `agents/coder/AGENT.md`.

## Done when

- No two texts of the repository give different instructions for the same step. #tools-reality