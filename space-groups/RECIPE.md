# Space Groups

A Spaces sidebar for the Herdr app that sorts your spaces into named, colored groups by the folder they work in. Each space gets a stable emoji icon from its group's pool, and each git worktree sits under its repo's space, so parallel work on one repo (an agent per branch) reads as one family. Under each name you see what its agent is doing or its branch, and on the right how long the agent has been working or waiting. Click an icon to pick another one, ask Claude for emoji that fit a description, or move the space to another group by hand.

![Space Groups](preview.png)

## What you see

Top to bottom, inside the sidebar block it replaces (the shipped `spaces` block in `main`), on the theme's `chrome` background at 13px:

- **Header**, 31px: "Spaces" in `dim` at 11.5px, then a sort button (a 12px sort icon, the current order's name, a 10px chevron, 22px tall, `hover` background) and a 26px `+` button.
- **Group header** per group, 26px, 6px above every header but the first: a 7px dot in the group's `color` (`dim` for the catch-all group), the name in capitals at 11px in `muted`, the member count in `dim`, an 11px chevron. Groups come in the order the props list them, the catch-all group ("Other") last. Empty groups are not drawn.
- **Space rows**, rounded 8px, 8px side padding, `selected` background on the shown space, `hover` on the others:
  - An 18px avatar, rounded 5px. With an icon: the emoji at 11px on a `raised` tile with a 1px border in the space's color. Without one: its initial, bold white at 10.5px, on the space's color. Space colors are balanced across `#22a99a`, `#e3814f`, `#5b8def`, `#8b7cf6`, `#3fae6a`, `#d9649a`, so no color repeats until all six are used.
  - The name in `foreground`, never narrower than 48px.
  - The status tail at 11px: `◐` while working, `●` when blocked or done, in the theme's `working`, `blocked` or `done` color, followed by the time in that state in `dim` (`now`, `4m`, `12h`, `3d`). Idle shows nothing.
  - A second line, 27px in, at 11.5px in `dim`: the agent's terminal title (status glyphs stripped) when there is one, else `repo · branch` with `↑2` in `ansi2` and `↓1` in `ansi1`. The repo is left out when the name already says it; `main` and `master` are left out.
  - Heights: 30px for one line, 42px for two, 28px for a worktree row.
- **Worktree rows** under their repo's main checkout, 22px in, with a 13px branch icon in place of the avatar, showing branch and ahead/behind. A space is a worktree when its folder is a linked `git worktree` of a repo another space has checked out; Herdr's own New worktree (space menu or `+` menu) makes exactly these, under `worktrees.directory`.
- **Stale line**: spaces whose name starts with `stale · ` drop that prefix, draw at 55% opacity and fold under a 22px "Stale · N" line (35px in) at the end of their group.
- **Other machines**: once another machine is known (`hc machine ls`), rows are grouped by machine instead of by folder: a 26px header per machine with a monitor or server icon, a green or `dim` connection dot, a `+` for a new space there and a fold chevron.
- **Narrow rail**: when the layout node `sidebar` is under 160px wide, each space is a 32px cell with its number and a `●` (blocked or done) or `·` in its status color.

## How it behaves

- **Agent status**: working shows `◐` and the time since the turn started. Blocked and done show `●` and the time since the status changed. Idle shows nothing. Ages tick every 30 seconds.
- **Click** a row to show that space. **Right-click** opens the shipped space menu. **Drag** a row onto another row of the same machine to move it there; a 2px `accent` line shows where it will land.
- **Group headers** fold and unfold on click; the stale line opens and closes on click. Both are remembered per mod in `localStorage`.
- **Sort button** opens a 190×140 popup: Manual (made or dragged order), A–Z, Recent (latest agent activity first). It orders each group, or each machine's spaces when there are no groups; a worktree space stays under its repo's space. The choice is shared by every copy (`shared("spaces.sort")`).
- **Avatar click** opens the icon picker, a 300×520 popup:
  - A text field. Type a description and press Enter: it asks Claude (`claude -p --model haiku`) for 12 emoji and shows them under "Generated".
  - 🎲 Random picks from every pool; Auto removes the chosen icon.
  - Group chips: "By folder" plus every group. Picking one pins the space to that group and keeps the popup open.
  - Every group's icon pool, one grid each. Clicking an icon sets it and closes the popup. Esc closes it.
- **Grouping**: a space joins the group picked for it in the icon picker, else the first group listing its exact name in `spaces`, else the first group whose `match` substring appears in the space's current folder, the folder it was made in, or its name. Otherwise it joins the catch-all group.
- **Current folder**: a terminal labeled `work.folder=<path>` (`hc label t3 work.folder=~/src/app--alt`) puts its space there, for agents that start in one checkout and work in another. Otherwise it is the first terminal's live folder.
- **Icons**: a picked icon wins, then a leading emoji in the space's name, then one from the group's pool, chosen by a hash of the space id and skipping icons another space in the group already shows. An empty `icons` pool shows initials.
- **Git**: looked up when a space appears or moves folder, when a command or agent turn ends in that repo, when a machine reconnects, on any change in a local repo's git folder, and every 60 seconds for repos in view while the window is in front.
- **Worktree order**: the mod moves worktree spaces right after their main checkout with `space.move`, so the order is kept in Herdr's own layout too.

## Built from

- Two mods: `mods/space-groups` (the sidebar, `main.js` plus `groups.js` and `sort.svg`) and `mods/space-icon` (the picker popup). Both have `"place": "none"`, so nothing appears until a layout uses them.
- `space-groups` is a copy of Herdr's shipped `spaces` mod (0.1.18) with grouping, icons, notes, ages, stale folding and sorting added. Worktree nesting comes from the shipped mod. The sort popup is the same mod opened with `props: { sortMenu: true }`.
- Use it in a copy of `main` (`layout.clone`), replacing the `spaces` block's content:

  ```sh
  herdr-app do layout.clone '{"name":"main","as":"my-main"}'
  ```

  Then in `layouts/my-main.json`:

  ```json
  { "id": "spaces", "type": "block", "content": { "mod": "space-groups", "props": {
      "groups": [
        { "name": "Work", "match": ["/src/acme"], "color": "#fcd34d", "icons": ["⚡", "🚀", "🧪"] },
        { "name": "Personal", "match": ["/.config/", "/dotfiles"], "spaces": ["Notes"], "color": "#a78bfa" }
      ],
      "other": "Other",
      "stale_prefix": "stale · "
  } } }
  ```

  Every prop is optional. `icons` at the top level is the pool for the catch-all group and for groups without their own (`[]` shows initials).
- Herdr functions: `spaces`, `machines`, `panes`, `terminals`, `run`, `openOverlay`, `closeOverlay`, `exec`, `hc`, `theme`, `shared`, `setShared`, `watchFolder`, `window`, `layout`, `props`.
- Commands: `space.select`, `space.move`, `space.new`, `app.settings`.
- Shared state: `space.colors`, `space.icons`, `space.groups`, `spaces.sort`, and `space.avatars`: every space's avatar as the list draws it, `{ [space id]: { icon, initial, fill } }` (`icon` null when it shows its initial; `fill` a hex color), written only when it changes. Other mods read it to draw the same avatars; `agent-inbox` does.
- Shipped pieces it uses: the `menu` mod (right-click), the `machine-add` dialog (logout warning), and icons from `mods/workspace-chrome/` (`chevron-down`, `chevron-right`, `plus`, `check`, `branch`, `server`, `monitor`).
- Programs: `git` in every space's folder (locally or on the space's machine), `hc machine ls --json` every 15 seconds, and `/bin/sh` to run `claude` from the icon picker.

## Watch out

- It runs programs: `git` for every space, `hc` for machines, and `claude -p` when you ask the picker for emoji. The picker sends your description to Anthropic through your own Claude Code login. Without `claude` on the machine, only Generate fails; everything else works.
- Herdr's PATH often misses version managers, so the picker looks for `claude` in `/usr/local/bin`, `/opt/homebrew/bin`, `~/.asdf/installs/nodejs/*/bin` and `~/.local/bin`. Add your own location to `FIND_CLAUDE` in `mods/space-icon/main.js` if it lives elsewhere.
- Folder groups only show while every space is on this computer. Once another machine is known, the list groups by machine, as the shipped mod does.
- The rail reads the width of the layout node with id `sidebar`. A layout without that id never shows the rail.
- `match` is a plain substring test, not a glob. `"/src/acme"` also matches `/src/acme-docs`.
- Git lookups run at most 6 places at once; a few hundred spaces otherwise run out of open files when Herdr starts from the Dock.
- `herdr-app check` passes but warns that the mod called `hc` and that timers were stranded on reload. Both are expected.

## Done when

- `herdr-app check mods/space-groups` and `herdr-app check mods/space-icon` both pass.
- With two groups in props, spaces whose folders match each `match` show under the right colored header, and the rest under "Other".
- Each space keeps the same icon after a restart and after a rename.
- A space made with New worktree shows under its repo's row with a branch icon, its branch and ahead/behind are right, and a second worktree of the same repo lines up under it with `├─` / `└─` order.
- An agent that is working shows `◐` with a growing age; one that finishes while you look elsewhere shows `●` in the `done` color.
- Renaming a space to `stale · Something` dims it and folds it under "Stale · 1".
- The sort popup reorders rows within each group (or within each machine without groups), worktree rows move with their repo's space, and the choice survives a restart.
- Clicking an avatar opens the picker; picking an icon changes it; picking a group chip moves the space.
- Narrowing the sidebar under 160px shows numbered rail cells.
- `shared("space.avatars")` has an entry for every space, and picking a new icon in the picker updates it.

