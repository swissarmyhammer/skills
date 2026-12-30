---
assignees:
- cli
position_column: done
position_ordinal: 8c80
title: Cut the code-test skill to what the tester does
---
skills/code-test/SKILL.md has 1,742 words. The `tester` agent runs steps 1 to 4 and must not correct a failure, but the skill tells how to correct failures and to delete skipped tests.

- [x] Remove the steps and the troubleshooting that correct code or tests, or move what the `coder` needs to `code-tdd` or `code-debugging`
- [x] The rules of the skill and of agents/tester/AGENT.md do not contradict each other
- [x] The rule on skipped tests is a report item, not an order to delete