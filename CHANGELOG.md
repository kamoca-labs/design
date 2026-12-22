# Changelog

## 5.0.0 (2026-12-22)

All the kamoca plugins move to 5.0.0 together, so they share one number again. There is no 4.x. Nothing else changes from 3.0.0.

## 3.0.0 (2026-12-22)

All the kamoca plugins move to 3.0.0 together. There is no 1.x or 2.x.

### Added

- Agents `design:figcraft-designer` (the default) and `design:figma-designer`. They draw the other widths and themes of a screen after the user approved its desktop version. The session chooses their model at each start.

### Changed

- `/design:mockup` has two rounds. The session draws the desktop version of every state together with the user. After the approval of the idea, a designer agent draws the variants.
- The names of the behavior workflow are the ones of the plugin `code`, not `craft:atdd`.
- The references of `design` are grouped by domain in `flow/`, `visual/` and `tools/`, with the same file names. `scripts/verify.py` checks the layout and the references that the skills and agents cite.

## 0.3.1 (2026-12-11)

### Bug fixes

- `references/figcraft.md` matches FigCraft 0.20. Plain `figcraft-cli mcp` is no longer called headless: it reaches the open window only through the ArtCraft Launcher's agent switch, and otherwise it fails without the automation roots. The open window is reached with `--control` and `--attach`, and `--timeout` works only with `--attach`.
- On Linux the AppImage runs the CLI as `<AppImage> cli`. The MCP configuration uses the absolute path, because a command found only through the shell PATH can fail when the Claude app starts the server.
- The reference registers the server in local scope and verifies its tools in a new session. `claude mcp get` alone can report Connected while the session failed.
- New cautions: keep the app running in a persistent terminal, and do not drive the MCP from ad hoc scripts. A `save_file` inside a joined collaboration session renames the shared document. Moving frames to another page keeps their coordinates.
- `assets/figcraft.mcp.example.json` uses an absolute AppImage path with `cli mcp --attach 7979`.

## 0.3.0 (2026-11-20)

### Changed

- `mockup` asks for every applicable state at every width of the breakpoint scale, plus a base width, in every theme. Before, it asked only for the narrow, medium and wide variants.
- `states` records coverage per width, including states that exist only at some widths, and runs the content extremes at every width. Representative sampling stays for implementation verification.

### Improvements

- `references/figcraft.md` documents the state board (theme blocks, one row per width, numbered states in the same order, frame naming, overlays, stress test), the editing steps that build it and an offline coverage audit of the `.figcraft` zip.
- `references/responsive.md` asks for a per-width table in DESIGN.md and lists typical width-driven switches. `references/figma.md` points to the same board.

## 0.2.1 (2026-11-13)

### Improvements

- The descriptions of `review` and `states` say when to use the skill and when not to: `review` is not for building or redesigning a screen, and `states` is not for visual styling.

## 0.2.0 (2026-11-05)

### Changed

- The plugin uses progressive disclosure. Only the eight entry skills are visible to Claude: `design`, `style`, `review`, `mockup`, `setup`, `system`, `connect` and `states`. The skill listing drops from 16 skills and 2,549 description characters to 8 skills and 1,900 characters.
- Eight skills are now reference files. Claude reads them with the Read tool only when a case needs them. The old skill names stop working:

| Old skill | New path |
|---|---|
| `design:colors` | `skills/design/references/colors.md` |
| `design:contrast` | `skills/design/references/contrast.md` |
| `design:motion` | `skills/design/references/motion.md` |
| `design:patterns` | `skills/design/references/patterns.md` |
| `design:responsive` | `skills/design/references/responsive.md` |
| `design:typography` | `skills/design/references/typography.md` |
| `design:figma` | `skills/design/references/figma.md` |
| `design:figcraft` | `skills/design/references/figcraft.md` |

- The assets of the moved skills are in `skills/design/assets/`: `theme.css`, `figma.mcp.example.json` and `figcraft.mcp.example.json`.
- Each entry-skill description has 300 characters or less. It starts with the main use, then "Use when".
- `scripts/verify.py` guards the structure. Only the entry skills are visible, each description has 300 characters or less, each reference is linked from a SKILL.md and links no other reference, a long reference starts with a table of contents, and no file names a moved skill.
- `scripts/skill-budget.ts` prints the skills visible to Claude and their description characters.

## 0.1.0 (2026-11-02)

Initial version. Repository history begins with this system; no earlier bug-fix release is recorded.

### New features

- Eight public workflows: design, setup, style, mockup, states, system, connect and review.
- Project setup with an evidence-based DESIGN.md template and links to existing tokens and components.
- Reviewable local artifacts or Figma/FigCraft drafts before product implementation, with explicit approval of the current proposal and scope.
- State contracts for main, empty, loading, success, error, offline, access and other applicable variants, including recovery and preserved input.
- Responsive guidance using shared project breakpoints, intermediate widths, content extremes, zoom and relevant alternate states.
- Two alternating neutral backgrounds (`bg-1 → bg-2 → bg-1`) with paired foregrounds and separate semantic action/status/control colors.
- Focused guidance for contrast, typography, interface patterns and purposeful reduced-motion-aware animation.
- Optional Figma and standalone FigCraft MCP guidance and configuration examples.
- Bundled Impeccable 4.8.0 pinned to an exact commit, with intact licenses/notices and an update procedure.
- Static verification for packaging, links, 60 upstream Git blobs and 56 opaque sample contrast pairs.

### Compatibility and limits

- Use craft 0.16.0 or later when its component edit gate is enabled. Visual-only work now uses `/design:style`.
- Functional tests verify behavior and semantics rather than decorative appearance. Dedicated visual-regression testing requires an explicit request.
- Mockup approval is enforced by workflow instructions, not a new mechanical hook. Optional connectors and the native engine require separate runtime access; static verification does not establish their end-to-end behavior.
- Existing tokens, libraries and identities are preserved by default. The palette is an example, not an automatic theme replacement.

### Documentation

- Match the sibling plugins' README structure: contents, installation, overview, command arguments, sub-skills, rules, artifacts and files.
- Add a usage guide for setup, mockup iteration, states, background alternation, review and connections before creating the version tag.

Evidence: [initial implementation](https://github.com/kamoca-labs/design/commit/48ec336), [installation documentation](https://github.com/kamoca-labs/design/commit/6663eaf). The README alignment and these release notes are added before the first tag.
