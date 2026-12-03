# Felt

A Herdr app layout that looks like a lit card table: green felt fills the window and shows faintly through every terminal, panes float on it as rounded cards with soft shadows, and a navy sidebar runs down the left. The sidebar holds the [space-groups](../space-groups/) spaces list, with worktrees under their repo and an emoji per space, and the [agent-inbox](../agent-inbox/) "Needs you" list below it, using the same emoji. Text is set in Overpass and Overpass Mono, with an emerald accent.

![Felt](preview.png)

## What you see

Left to right, with no system title bar (macOS window buttons sit at 12, 16 inside the sidebar):

- **Sidebar**, 268px wide (drag it from 44 to 480px), a vertical gradient from `#111c30` at the top to `#020617` at the bottom:
  - The shipped brand bar, 46px: Herdr's mark, search and the sidebar toggle. Dragging it moves the window.
  - The **space-groups** list, three quarters of the remaining height (at least 90px): spaces with their avatars, worktrees nested under their repo with branch and ahead/behind, agent status with its age, optional colored groups.
  - The **agent-inbox** list, the last quarter (at least 90px): Pinned, Blocked and Done agents with their space's avatar, sub-agents as a tree.
  - The shipped footer, 69px: Settings and Add machine.
- **Work area**, the rest of the window:
  - The shipped tab bar, 42px, on `#020617` at 80%; dragging empty space in it moves the window.
  - The tab's panes on the felt, 18px in from every edge with 14px between them. Each pane is a card: 14px corners, a 1px `#ffffff1f` border, a large shadow, a 30px header on top (the shipped `pane` mod: program, folder, status), and a transparent body. The focused pane gets a 2px emerald border; the others fade by 30%. A tab's only pane is framed too.
  - The Files and Changes panel on the right, 368px wide (280 to 900px), hidden until opened from the tab bar: a card on `#0a1222` at 70% with 14px corners, a `#ffffff14` border and a large shadow.
  - The shipped status bar, 28px, on `#020617` at 80%.
- **Felt**: `backgrounds/felt.png`, 2400×1500, covering the window. A radial gradient from `#2f9158` (centered a third of the way down) through `#1e7242` and `#155c33` to `#0f4626` at the edges, with a faint grain. Terminals draw at 40% opacity over it, on `#0a1222` at 70%, so the felt shows behind the text.
- **Theme** `felt`: terminal background `#0a1222`, text `#d4d4d4`, cursor and accent `#34d399`, selection `#123b3a`; chrome `#0d1729`, raised and hover `#1a263d`, selected `#0f3b33`, border `#1e293b`, dim `#64748b`; working `#fcd34d`, blocked `#fb7185`, done `#34d399`. ANSI colors follow Tailwind's slate, red, emerald, amber, blue, violet and teal.
- **Type**: Overpass Mono 14px in terminals with 14px vertical and 12px horizontal padding; Overpass for the panels.

## How it behaves

- **Agent status** shows in three places: the spaces list (`◐` working, `●` blocked or done, each with its age), the "Needs you" list (spinner, `!`, dot), and each pane header.
- **Spaces**: click to show, right-click for the space menu, drag to reorder, click an avatar to pick an emoji or a group. New worktree (space menu or `+` menu) makes a space that nests under its repo.
- **Needs you**: click to focus the agent, hover to pin it to the top or clear a finished one; blocked agents come first, then finished ones, longest waiting first.
- **Panes**: click to focus (the emerald border moves), drag by the grip at the top center to rearrange, split and zoom from the header.
- **Panel**: Files and Changes from the tab bar open the right card; the choice is remembered per space.
- **Sidebar**: `ctrl-shift-b` hides it; narrower than 160px, both lists switch to a numbered rail.

## Built from

- `layouts/felt.json`, a copy of Herdr's `main` layout (0.1.18) with the look changed and two blocks swapped:

  ```
  root row (felt background, no title bar, theme felt, Overpass fonts, terminal opacity 0.4)
  ├─ sidebar column 268px (gradient, not resizable inside)
  │  ├─ brand block 46px         workspace-chrome (window_drag)
  │  ├─ sidebar-lists column
  │  │  ├─ spaces block weight 3   space-groups, props {}
  │  │  └─ agents block weight 1   agent-inbox
  │  └─ sidebar-footer block 69px  workspace-chrome {footer: true}
  └─ work column
     ├─ tabs block 42px          tabs (window_drag)
     ├─ work-body row            padding 18, gap 14
     │  ├─ main block            { tab: "active" } with card pane frames and pane headers
     │  └─ panel column 368px    hidden; stack of files / changes
     └─ status block 28px        workspace-status
  ```

- `layouts/felt.svg`: the picture Settings shows for the layout.
- `themes/felt.json`: the theme above. A theme named like its layout is offered only with that layout.
- `backgrounds/felt.png`: the felt.
- `fonts/Overpass.ttf`, `fonts/OverpassMono.ttf` and `fonts/OFL.txt`: Overpass by the Overpass Project Authors under the SIL Open Font License 1.1. Herdr loads fonts from the home `fonts/` folder at start.
- `mods/space-groups`, `mods/space-icon`, `mods/agent-inbox`: the same mods as this repo's `space-groups` and `agent-inbox` folders; their recipes describe them.
- Shipped mods it uses: `workspace-chrome`, `tabs`, `pane`, `files`, `changes`, `workspace-status`, `menu`.
- To install, copy `layouts/`, `themes/`, `backgrounds/` and `fonts/` into `~/.config/herdr-app/`, copy the three folders in `mods/` into `~/.config/herdr-app/mods/`, restart Herdr (for the fonts), then `herdr-app do layout.switch --name felt`.

## Watch out

- Fonts load at start, so the first switch before a restart shows Herdr's own fonts.
- Groups are off: the spaces block has empty `props`. Add `groups` to that block's `props` to get colored group headers; the space-groups recipe lists the props.
- The space-groups icon picker can ask Claude for emoji through `claude -p`, and space-groups runs `git` in every space's folder. agent-inbox runs nothing.
- `terminal_opacity` 0.4 depends on the dark `#0a1222b3` terminal background; with a light theme picked over it, text loses contrast on the felt.
- The window has no system title bar. Drag it by the brand bar or the empty part of the tab bar.

## Done when

- `herdr-app check` passes for `mods/space-groups`, `mods/space-icon` and `mods/agent-inbox`.
- `herdr-app do layout.switch --name felt` shows the felt behind every pane, the navy sidebar and no system title bar, and `layout.error` doesn't appear.
- After a restart, terminals use Overpass Mono and the panels Overpass.
- Splitting a tab shows two cards 14px apart; the focused one has the emerald border and the other is faded.
- An agent that blocks shows in the spaces list with a red `●` and in "Needs you" under Blocked with the same emoji as its space.
- Files in the tab bar opens the right card; closing it gives the width back to the panes.

