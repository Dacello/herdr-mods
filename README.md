# herdr-mods

Mods for the [Herdr app](https://herdr.dev). Each folder is one mod, laid out like `~/.config/herdr-app`, with a `RECIPE.md` that describes how to build and use it.

- [space-groups](space-groups/): a Spaces sidebar that groups spaces by folder, with generated emoji icons, git worktrees nested under their repo, and agent status ages.
- [agent-inbox](agent-inbox/): a "Needs you" list of only the blocked and finished agents, longest waiting first, with pinned agents and sub-agent trees.

To add one, ask the agent working in your Herdr setup to install `herdr.dev/mods/Dacello/<name>`, or copy its `mods/` folders into `~/.config/herdr-app/mods/` and follow the recipe's "Built from" section.

