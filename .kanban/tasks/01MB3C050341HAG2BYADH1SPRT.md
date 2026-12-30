---
assignees:
- cli
position_column: todo
position_ordinal: '8380'
title: Cut the container section of the house rules
---
_partials/house-rules.md has about 1,200 words, and every agent reads it at its start. The largest section is "Where a command runs", mostly Dockerfile details.

- [ ] Keep: the container is a small Linux system, install what is missing, programs of the Mac are not there, when to use `on: "mac"`
- [ ] Move the Dockerfile details to where only an agent that needs them reads them
- [ ] The other sections keep their rules