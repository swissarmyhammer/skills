---
assignees:
- claude-code
position_column: done
position_ordinal: '8380'
title: Add the default model profiles to the marketplace (Testudo D226)
---
Brief: /Users/wballard/github/swissarmyhammer/.briefs/profiles-in-marketplace/skills-repo.md.

- Add `profiles/small.yaml`, `profiles/medium.yaml` and `profiles/large.yaml`. Copy them from FoundationModelsACPAgent `Sources/FoundationModelsACPAgent/Resources/profiles/` at its main (02ef003).
- Add the key `requires:` to each file: the lowest FoundationModelsACPAgent version that can load the profile. Agree the value with the foundationmodelsacpagent-ee session.
- Update README.md: the marketplace holds skills, agents and profiles. The host scans `profiles/`.