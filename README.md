# skills

This repository is the `swissarmyhammer-skills` marketplace. It holds the
swissarmyhammer agent skills, agents and default model profiles.

- `skills/` holds the skills as Stencil templates that
  [FoundationModelsSkills](https://github.com/swissarmyhammer/FoundationModelsSkills)
  reads. Each skill is a direct child of `skills/`, which is one layer root.
  The shared Stencil partials are in `_partials/` at the root.
- `agents/` holds the agents.
- `profiles/` holds the default model profiles (`small.yaml`, `medium.yaml`
  and `large.yaml`) that FoundationModelsACPAgent reads. Each profile has the
  key `requires:`, the lowest FoundationModelsACPAgent version that can load
  it. The agent does not list a profile that it cannot load.

The marketplace is only this folder. It has no catalog file: the host scans
`skills/`, `agents/` and `profiles/` to find the skills, the agents and the
profiles.
