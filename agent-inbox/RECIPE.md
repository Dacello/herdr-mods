# Agent Inbox

A "Needs you" list for the Herdr app sidebar: only the agents waiting on you, blocked ones first, then the ones that finished, each group with the longest-waiting at the top. A finished agent stays until its next turn starts, even after you've looked at it, so the list works like an inbox you clear by answering, or by clearing a row by hand. Agents you pin stay at the top whatever they're doing, and an agent whose sub-agent is blocked moves into Blocked with its sub-agents drawn as a tree underneath.

![Agent Inbox](preview.png)

## What you see

Top to bottom, inside the sidebar block it replaces (the shipped `agents` block in `main`), on the theme's `chrome` background with a 1px `border` line on top, at 13px:

- **Header**, 41px: "Needs you" in `dim` at 11.5px medium on the left, the number of rows on the right at 11px.
- **Empty state**: "Nothing needs you. Finished and blocked agents show up here." at 12px in `dim`.
- **Section headers**, 30px with 8px above, 11px medium: "Pinned" in `dim`, "Blocked" in the theme's `blocked` color, "Done" in `done`, each followed by its count in `dim`.
- **Agent rows**, 30px, rounded 8px, `selected` background on the focused agent, `hover` on the others:
  - Its space's avatar, 18px and rounded 5px, the same one the [space-groups](../space-groups/) sidebar shows: the space's emoji on a `raised` tile with a 1px border in the space's color, or its initial in bold white on that color. Without space-groups running, the agent's 16px program icon from Herdr's program table instead.
  - Its space's name in `foreground`, then `· detail` in `dim`: the tab's name if someone named it, else the agent's own title with its status glyph or spinner stripped. The name is cut at 120px when a detail follows.
  - The machine name at 10px when the agent runs on another machine.
  - A fold chevron when it has sub-agents; folded, it shows their count in the color of the most urgent one.
  - How long it has been in its state, 11px in `dim`: `<1m`, `5m`, `2h`, `3d`.
  - Its status: a 12px spinning ring in `working` (one turn per 900ms), a 14px `!` badge in `blocked` on a 15% `blocked` fill, or a 7px dot in `done`. A pinned blocked agent shows a "Needs you" pill instead of the `!`.
- **Sub-agent rows**, 26px, 39px in, under their parent: 1.5px tree lines in `input`, a 14px icon, the sub-agent's name (or template, program, address) in `muted`, and its status.
- **Narrow rail**: when the layout node `sidebar` is under 160px wide, the header goes and each row is its number plus status, with a `»` button at the bottom that widens the sidebar again.

## How it behaves

- **Which agents show**: blocked agents, done agents, agents whose sub-agent is blocked (or reports `error`), and pinned agents. Working and idle agents don't show unless pinned. A sub-agent's own `done` doesn't count: it reports to its parent.
- **Done stays done**: Herdr turns `done` into `idle` once someone looks at the agent. This list reads herdr-core's status instead, which keeps `done` until the agent starts its next turn.
- **Clear by hand**: a done row's hover shows a check button that clears it without answering. Cleared agents are kept in the mod's `localStorage` (`cleared`) and drop out of it as soon as herdr-core leaves `done`, so the agent's next finish shows again. A terminal missing from `terminals()` only drops its clear when its machine is `ready` in `machines()`: a machine that's loading or offline lists no terminals, and its clears are kept until it's back.
- **Order**: Pinned first, then Blocked, then Done; inside each, the agent that has waited longest comes first.
- **Ages** count from when this mod saw the agent change state (done and idle count as one state) and are kept in the mod's `localStorage` for 30 days. They tick every 30 seconds.
- **Click** a row to focus that agent's pane. Click a sub-agent to focus its pane, or peek at it (`terminal.peek`) when it has none.
- **Hover** a row: the age turns into a pin button, with a clear (check) button before it on done rows. Pinning (`terminal.pin`) stores `herdr.pinned` on the terminal, so every Herdr client shows it, and it goes when the terminal ends.
- **Fold**: click a section header to fold it; click the chevron or the program icon on a parent row to fold its sub-agents. Folds last until the mod restarts.
- **Keyboard**: the list publishes its order with `setAgentOrder`, so `agent.next`, `agent.prev` and `agent.select {index}` walk only the agents that need you, top to bottom.

## Built from

- One mod, `mods/agent-inbox`, with `"place": "none"`. It is a copy of Herdr's shipped `agents` mod (0.1.18), reduced to blocked and done, oldest first, with the sort menu removed.
- Use it in a copy of `main` (`layout.clone`), replacing the `agents` block's content:

  ```sh
  herdr-app do layout.clone '{"name":"main","as":"my-main"}'
  ```

  Then in `layouts/my-main.json`:

  ```json
  { "id": "agents", "type": "block", "content": { "mod": "agent-inbox" } }
  ```

  It takes no props.
- Herdr functions: `agents`, `terminals`, `panes`, `focused`, `spaces`, `machines`, `run`, `theme`, `shared`, `setShared`, `setAgentOrder`, `props`, `window`, `layout`.
- Commands: `pane.focus`, `terminal.peek`, `terminal.pin`, `layout.resize`.
- Shared state: `sidebar.width` and `sidebar.collapsed`, which the `»` button writes like the shipped sidebar mods do. It reads `space.avatars` (`{ [space id]: { icon, initial, fill } }`), which space-groups publishes; when a space has no entry, the row falls back to the program icon.
- Shipped pieces it uses: icons from `mods/workspace-chrome/` (`spinner`, `chevron-down`, `chevron-right`, `pin`, `pin-off`, `check`).
- It runs no programs and makes no network requests.

## Watch out

- Ages start when the mod first sees an agent's state, so right after installing every row reads `<1m`.
- An agent whose sub-agent is blocked lists under Blocked but shows its own status (often the working spinner); the `!` is on the sub-agent row.
- The rail reads the width of the layout node with id `sidebar`. A layout without that id never shows the rail.
- Sub-agents only appear for terminals started with a parent (`hc run` from inside the agent, or `--parent`). Kept sub-agents with their own pane get their own row only when pinned.
- `main.js` still holds the shipped mod's sort-menu code (used only when opened with `props: { sortMenu: true }`) and a one-time move of pins kept in `localStorage` by older versions to terminal labels. Neither runs in normal use.

## Done when

- `herdr-app check mods/agent-inbox` passes.
- An agent that asks a permission question shows under Blocked with a `!`; answering it removes the row.
- An agent that finishes shows under Done with a dot and stays there after you click it, until you send it something.
- Two blocked agents list with the one that blocked first on top.
- A sub-agent started with `hc run` from a working agent, reporting `blocked`, moves its parent into Blocked and draws under it with tree lines.
- Pinning a working agent from its hover button puts it under Pinned; unpinning removes it.
- Clearing a done agent from its hover check removes the row, it stays gone after a restart, and it comes back under Done when that agent finishes its next turn.
- A cleared agent on another machine stays cleared while that machine is offline and after it reconnects.
- `agent.next` cycles through exactly the rows shown, in order.
- With space-groups in the same layout, each row's avatar matches its space's avatar in the sidebar, and changing a space's icon there changes it here. Without it, rows show program icons.
- Narrowing the sidebar under 160px shows numbered rows with status marks and a `»` button that restores the width.

