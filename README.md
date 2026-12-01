# herdr-mods

Mods and layouts for the [Herdr app](https://herdr.dev). Each folder is one mod or layout, laid out like `~/.config/herdr-app`, with a `RECIPE.md` that describes how to build and use it.

- [space-groups](space-groups/): a Spaces sidebar that groups spaces by folder, with generated emoji icons, git worktrees nested under their repo, and agent status ages.
- [agent-inbox](agent-inbox/): a "Needs you" list of only the blocked and finished agents, longest waiting first, with pinned agents and sub-agent trees.
- [felt](felt/) (layout): a card-table look with green felt behind translucent terminals, panes as floating cards, and both mods above in a navy sidebar.

To add one, ask the agent working in your Herdr setup to install `herdr.dev/mods/Dacello/<name>`, or copy its `mods/` folders into `~/.config/herdr-app/mods/` and follow the recipe's "Built from" section.

