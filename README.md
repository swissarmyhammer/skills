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

`MARKETPLACE.md` at the root is the one optional manifest file. Its YAML
front matter has `name:` and `description:`, in the style of `SKILL.md` and
`AGENT.md`. The host reads only the `description`. It does not read the
`name`: the name that the host shows is the id of the marketplace. The host
shows the description for the marketplace (for example,
as the tooltip of the marketplace row in the Skills view of Testudo). The
manifest does not list the skills or the agents. The host still scans the
folders to find them.
