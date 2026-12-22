# FigCraft integration

## Contents

- [Setup](#setup)
- [Find the CLI](#find-the-cli)
- [Choose the mode](#choose-the-mode)
- [Register and verify](#register-and-verify)
- [Live collaboration links](#live-collaboration-links)
- [Document work](#document-work)
- [State board](#state-board)
- [Editing mechanics](#editing-mechanics)
- [Offline coverage audit](#offline-coverage-audit)

## Setup

Follow `design:connect`. This reference targets the standalone FigCraft editor and its MCP server, documented at [FigCraft MCP for Claude](https://figcraft.net/guides/figcraft-mcp-claude). There are other projects with the same name. Inspect the supplied URL or installation and clarify only if the intended product is ambiguous. The commands below match FigCraft 0.20. Check `figcraft-cli --help` and `figcraft-cli mcp --help` on the installed version first, and follow them where they differ.

## Find the CLI

The MCP server ships with the desktop downloads; the browser editor is not an MCP server. On Linux the AppImage bundles the CLI: `<FigCraft.AppImage> cli <args>` runs it wherever a guide writes `figcraft-cli <args>`. No `figcraft-cli` is on PATH unless someone added one. Never use the `/tmp/.mount_*` path of a running AppImage: it changes on every launch.

Use the absolute path of the executable in the MCP configuration. A command found only through the shell PATH (such as `~/.local/bin`) can work in a terminal and fail when the Claude app starts the server. Do not write a machine's absolute path into tracked configuration.

## Choose the mode

- **Open window, through ArtCraft Launcher.** Plain `figcraft-cli mcp` finds the open FigCraft window while the Launcher's "Let AI agents use Craft apps" is on. In Launcher 0.15 that switch appears only when its AI-MCP feature flag is on. Do not turn on an undocumented flag without the user. Without the switch, plain `mcp` falls back to headless and exits with `headless mcp requires both --automation-read-root and --automation-write-root`.
- **Open window, through the control port.** Start the app with `figcraft --control 7979` and run `figcraft-cli mcp --attach 7979 --timeout 300`. The agent edits the open document live and shows as an agent in the presence bar. FigCraft 0.20 marks `--attach` as deprecated, but it works and the official guide still documents it. `--timeout` is accepted only with `--attach`.
- **Headless.** `figcraft-cli mcp --headless --automation-read-root DIR --automation-write-root DIR` works on files without a window, confined to those folders. Use it for renders, exports and checks of files on disk, not to edit a document someone has open.

Use an open-window mode when the user wants the running editor changed.

## Register and verify

Machine paths and ports are local facts: register the server in the local scope, for example `claude mcp add -s local figcraft -- /abs/path/FigCraft.AppImage cli mcp --attach 7979 --timeout 300`. Merge only the chosen server and preserve the others. [The MCP example](../../assets/figcraft.mcp.example.json) shows the shape; replace the placeholder path.

For the control port, the app must stay running. Start it in a terminal that persists (a terminal tab or the launcher's launch options), not in a command run from the chat or a background task of the session, which ends with it. Only one window can own the port; a second one logs `Address already in use`. Check with `ss -ltn | grep 7979`.

`claude mcp get figcraft` runs the server from the shell and can report Connected while the session's copy failed. A session loads MCP servers when it starts: after registering, verify discovery and a read (`inspect_ui`, `page.list`) in a new session. When the tools are missing, fix the registration and start a new session. Do not drive the CLI's MCP over stdio from ad hoc scripts instead.

Before closing or restarting FigCraft, have the document saved, or confirm it is on disk with `figcraft-cli info <file>`.

## Live collaboration links

A `figcraft://join` link carries a session token: never write it to a file. It joins a session another app hosts, as a guest. Prefer an open-window mode for the user's own document. If a guest session is the only way in:

- A headless server must allow the host: `--automation-allow-server ws://HOST:PORT`. Wait until `collab.peers` reports `live` and `page.list` shows the expected pages before any change.
- `save_file` inside a joined session renames the shared document to the saved file name; restore it with `file.rename`. Back up from a file on disk instead.
- The host's own undo may not reverse a guest's changes; make the backup first.

## Document work

Inspect the document structure and available commands. Reuse variables, text styles and components. Every color, radius and spacing comes from a variable; no raw values. Use auto layout and component variants for responsive and state differences when supported.

Map the tool's properties to DESIGN.md and runtime tokens. Inspect JSON and a rendered PNG after changes; confirm constraints and actual text layout. A fixed-size frame does not prove responsive behavior in the application. Verify implementation separately in the browser.

Keep edits inside the requested document. Preserve existing user work, record artifact paths and disclose unsupported imports/exports, font differences or missing prototype capabilities.

## State board

A screen proposal is a full grid: **every applicable state, at every width of the project's breakpoint scale, in every supported theme**. This is the review artifact; representative sampling belongs to implementation verification, not to the board.

- **One page per screen.** Proposals that lost the vote may stay on a separate page as history; the final screen page holds only the chosen direction.
- **Theme blocks.** The light block comes first, with a heading such as "Light mode"; the dark block repeats it below in the same order. Themes switch through the variable collection mode (for example `Colors` in `dark`), never through copied colors.
- **One row per width, ascending.** Include a base width below the first breakpoint (for example 390, then 640, 768, 1024, 1280 and 1536 for the Tailwind scale). The row label is only the width and its token (`768 px · md`), plus at most a short layout hint.
- **Every state in every row, in the same order.** Number the states and keep the numbering across rows and themes, so a column means the same state everywhere. Extra states go to the right of the main ones.
- **Frame name** `<width> / <theme> / <n> <state>`, for example `1024 / dark / 7 Offline`. Width-only states (such as wizard steps that replace an overview on narrow widths) appear only in the rows that have them and are recorded as such in the state matrix.
- **Fixed frame height per width** within a page, so rows line up. Keep heights consistent across pages unless the content needs more, and record them in DESIGN.md.
- **Shell pages** (navigation, account menu) use the same grid. Below the navigation switch: bottom bar, navigation menu open, account menu open. From the switch up: sidebar open, open with the account menu, collapsed rail, rail with the account menu. The rail shows a tooltip on hover and focus in both themes.
- **Overlays per width.** Overlay states appear at every width and in every theme, in the form the project uses at that width (for example a bottom drawer on narrow widths and a modal above). The switch width is one project rule, applied the same on every page.
- **Loose parts** (repeated cards and blocks not yet componentized) sit outside the grid, named `Part / <name>`, and never count as states.
- **Prototype flows** (`afterDelay`, smart animate) only on representative rows, for example the primary desktop and mobile widths in each theme. Write the remaining motion as a spec table in DESIGN.md.
- **Stress test** with content extremes at every width (long names, large counts, high prices). Fix what breaks; record accepted truncations as open decisions. A width that cannot fit its layout gets a different composition (for example the sidebar becomes a rail at the narrowest desktop width), recorded in DESIGN.md.
- **Coverage note in DESIGN.md**: states, widths, themes and frame count per page. Update it whenever the grid changes.

## Editing mechanics

- Save with `file.save` after each adjustment and check a screenshot. The app keeps changes in memory until saved.
- Generate a repeated set (a row of states, a theme block) in one `batch`, naming created nodes with `as` and referencing them with `$ref`.
- To move frames to other pages, check prototype interactions first. A `navigate` between frames that end on different pages needs the user's decision. `object.moveToPage` keeps page coordinates, so lay the frames out again on the new page, in the same `batch`.
- Find node ids with `edit.findReplace` using `layerNames` and `select: false`.
- Text clipped inside auto layout: set the text to `textAutoResize: widthAndHeight` and the parent frame to `sizingH: hug`. Text that must wrap uses `fill` width with `textAutoResize: height`; single-line labels that must truncate use an ellipsis.
- Parents of an element with a focus ring do not clip (`clip` off), or the ring is cut.
- Derive every new modal or sheet by duplicating the project's standard one and changing only icon, text and action color. Building one from scratch drifts in header size, close button and action layout. Compare a screenshot against the standard before calling it done.

## Offline coverage audit

When the MCP is not connected, audit the saved file. A `.figcraft` file is a zip with `document.json` (`pages`, `nodes` by id, each with `name`, `type`, `width`, `height`, `children`). Unzip it into a scratch directory, list each page's top-level frames, split the names on ` / ` and count states per width and theme. Report missing cells, height mismatches between pages and elements present in one theme but not the other. This reads the last save only; say so, and that unsaved in-app changes are not covered.
