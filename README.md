# skills

This repository is the `swissarmyhammer-skills` marketplace. It holds the
swissarmyhammer agent skills, agents and default model profiles.

- `skills/` holds the skills as Stencil templates that
  [FoundationModelsSkills](https://github.com/swissarmyhammer/FoundationModelsSkills)
  reads. Each skill is a direct child of `skills/`, which is one layer root.
  The shared Stencil partials are in `_partials/` at the root.
  A skill that only the model uses has the line `user-invocable: false` in its
  front matter: it is not in the `/` menu of the host, and the model still finds
  it and uses it. These are `charting`, each `code-` skill, `do-task`, `dockerfile`, `monitor`
  and `ste`. A skill that a person starts has no such line: `kanban`.
  `skills/kanban` is a copy: FoundationModelsKanban owns its text and tests it.
  Change it there, and run its `Scripts/publish-skill.sh`.
- `agents/` holds the agents.
- `profiles/` holds the model profiles that FoundationModelsACPAgent reads,
  from the largest to the smallest: `large.yaml` (Qwen4 35B-A3B at 8 bits),
  `medium.yaml` (the same model at 4 bits), and `small.yaml` (Neutrino-2).
  Each profile has the key `requires:`, the lowest FoundationModelsACPAgent
  version that can load it. The agent does not list a profile that it cannot
  load. A profile's `description` says what the profile is: the model, its
  precision and its draft head. It gives no memory figure: the agent computes
  what the profile needs and whether it fits this Mac.
  The key `licence:` is the address of the licence of the models of a profile.
  The agent downloads such models only after a person accepted that address:
  Testudo asks beside the description, and `acp-agent profiles accept small`
  does the same on the command line.

The marketplace is only this folder. It has no catalog file: the host scans
`skills/`, `agents/` and `profiles/` to find the skills, the agents and the
profiles.

`MARKETPLACE.md` at the root is the one optional manifest file. Its YAML
front matter has `name:`, `description:` and `defaultProfiles:`, in the
style of `SKILL.md` and `AGENT.md`. The host reads the `description` and
`defaultProfiles`. It does not read the `name`: the name that the host shows is the id of the marketplace. The host
shows the description for the marketplace (for example,
as the tooltip of the marketplace row in the Skills view of Testudo). The
manifest does not list the skills or the agents. The host still scans the
folders to find them.

The key `defaultProfiles:` in the front matter lists the ids of the
marketplace's default profiles (each id is a file name in `profiles/` without
`.yaml`), largest first: `[large, medium, small]`. The agent
picks the first default profile that fits this Mac with a context window of
64,000 tokens or more, and the last one is the smallest. When none fits, the
agent has no default profile: it starts no local model, and it does not run
the smallest one. A marketplace without the key has no default profiles. An
id that names no file is an error for that marketplace.

## Requirements

- A Mac with 24 GB of memory or more. `small` is the default profile of a
  24 GB Mac.
