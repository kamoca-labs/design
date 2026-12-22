<p align="center">
  <img src="./assets/icon.png" alt="Design plugin chameleon blueprint icon" width="180">
</p>

# Plugin `design`

## Contents

- [Installation](#installation)
- [Overview](#overview)
- [Commands](#commands)
- [Rules](#rules)
- [Project artifacts](#project-artifacts)
- [Integrations and runtime](#integrations-and-runtime)
- [Files](#files)
- [Use cases](USAGE.md)
- [Release notes](CHANGELOG.md)

## Installation

```bash
claude plugin marketplace add kamoca-labs/marketplace
claude plugin install design@kamoca
```

The commands appear in the next session. Update steps are in the [marketplace guide](https://github.com/kamoca-labs/marketplace/blob/main/USAGE.md#update-after-editing). Impeccable is bundled; a separate installation is not required.

Python 3.9+ is needed only for this repository's verification script. Optional design tools have their own runtime and authentication requirements.

## Overview

Design systems and complete interfaces, with **a reviewable mockup before product implementation**. The entry point `/design:design` reads project context, prepares applicable screen states and responsive variants, and iterates with the user. Implementation starts after explicit approval of the current proposal.

`/design:setup` records the existing system in DESIGN.md. Token files and components define runtime values; the document explains their roles. Missing documentation does not authorize replacing an established identity.

The plugin extends pinned Impeccable guidance with setup, alternating backgrounds, state coverage, responsive checks and mockup approval. Behavior follows the project's test workflow, including `/code:code` when the plugin `code` is installed. Visual-only work uses `/design:style`.

## Commands

| Command | Arguments | What it does |
|---|---|---|
| `/design:design` | `[action or request] [target]` | Main entry point. Prepares a state-complete responsive proposal before implementation approval; supports bundled actions such as typeset, animate, shape, harden and polish |
| `/design:setup` | `[project or scope]` | Inspects themes, typography, components and breakpoints; creates or merges DESIGN.md from evidence |
| `/design:style` | `<visual change>` | Iterates a visual-only mockup, implements the approved proposal and runs relevant existing functional checks |
| `/design:mockup` | `[screen or idea]` | Creates an inspectable local artifact or Figma/FigCraft draft with applicable states and responsive compositions |
| `/design:states` | `[screen or flow]` | Defines variants, triggers, recovery, preserved input and verification evidence |
| `/design:system` | `[scope]` | Consolidates tokens and patterns while preserving the stack and approved identity |
| `/design:connect` | `[figma\|figcraft\|tool]` | Discovers tools and configures the requested optional MCP integration |
| `/design:review` | `[scope]` | Reviews rendered UI, contrast, accessibility, responsiveness and state coverage; fixes only when requested |

Plugin commands carry the prefix: `/design:design`, not `/design` alone.

### Agents

You and the session draw the desktop version together, with `/design:mockup`: every state, changed in conversation until you approve the idea. An agent cannot talk to you, so it enters only after that, to draw the other widths and the dark theme. One agent at a time per document.

| Agent | Use |
|---|---|
| `design:figcraft-designer` | The default. Draws the variants of an approved screen in FigCraft |
| `design:figma-designer` | Only when the project gives a Figma file or link. Reads a design, or draws the variants |

The model of an agent is not fixed: the session chooses it at each start, a middle one for a screen with a design system and clear rules, and its own model for a complex screen.

### References

These files are not skills. They are not in the skill listing, so they cost no context until Claude reads them. The entry skills link them, and Claude reads only the file that the case needs. State and responsive assessment apply to every UI change.

All paths are under `skills/design/references/`.

#### `flow/`

| Reference | Topic |
|---|---|
| `flow/workflow.md` | Shared context, approval and verification workflow |
| `flow/patterns.md` | Navigation, forms, tables, filters, dialogs, feedback and assets |

#### `visual/`

| Reference | Topic |
|---|---|
| `visual/colors.md` | Alternating neutral backgrounds, paired foregrounds, actions, statuses and themes |
| `visual/contrast.md` | Measured text, control and focus contrast on actual backgrounds |
| `visual/typography.md` | Text roles, loading, hierarchy, reading, localization and numeric content |
| `visual/motion.md` | Purposeful animation, shared tokens, interruption and reduced motion |
| `visual/responsive.md` | Shared breakpoints, content-driven adaptation and intermediate widths |

#### `tools/`

| Reference | Topic |
|---|---|
| `tools/figma.md` | Structured context, variables, assets, component mappings and requested canvas work |
| `tools/figcraft.md` | State board (every state at every breakpoint, in every theme), frames, auto layout, components, prototypes, rendered checks and offline coverage audit |

## Rules

| Rule | How it applies |
|---|---|
| Mockup before implementation | Present applicable states and responsive variants, then wait for explicit approval. Reuse approval for the same proposal/scope; substantial changes return to review |
| Complete states | Assess main, first-use, empty, no-results, loading, submitting, success, error, offline, access, destructive and content-extreme states. Document non-applicable categories |
| Responsive at every state | Reuse project breakpoints. Check representative widths, intermediate sizes and the edges of changed breakpoints, with relevant states, long content and zoom |
| Alternating backgrounds | Nested neutral containers use `bg-1 → bg-2 → bg-1`. Count meaningful groups, not every DOM wrapper |
| Paired foregrounds | Each background has its text/icon partner. Actions, statuses, fields and overlays retain their semantic roles; measure actual contrast |
| Behavior tests | Test actions, outcomes, functional visibility and semantics. Never assert decorative colors, exact sizes, CSS classes, spacing or animation time. A separate screenshot suite requires an explicit request |
| Rendered verification | Inspect affected routes, widths, themes and states. Report evidence and checks that could not run |
| Preserve scope | Reuse existing tokens and components. Report unrelated defects rather than turning a small change into a redesign |

These are skill instructions. This version installs no design detector hook or mechanical mockup-approval gate. The `test-first` hook of the plugin `code` recognizes the loaded `design:style` flow; it does not independently validate approval records.

## Project artifacts

| Artifact | Purpose |
|---|---|
| `DESIGN.md` | System decisions, semantic roles, typography, layout and component conventions |
| Existing theme/token/component files | Authoritative runtime values and APIs |
| `docs/design/states/<screen>.md` | Applicable variants, triggers, recovery and evidence |
| `docs/design/mockups/<screen>/` | Local proposals, separate from production source, with approval records |
| Optional PRODUCT.md and `.impeccable/` files | Preserve upstream context compatibility |

Fill templates from project evidence. The starter palette is an example, not an automatic brand replacement. Map existing token names in DESIGN.md. Connector configuration belongs to the target project.

## Integrations and runtime

Figma and the standalone FigCraft editor are optional. Inspect actual capabilities, preserve other MCP settings and verify the requested connection. Configuration examples bundle no credentials; installation does not supply account access.

Impeccable 4.8.0 is under `upstream/impeccable/`, pinned by commit and Git blob hashes in `upstream.lock.json`. Local entry points read its guidance rather than registering a second skill. Its launcher may download a checksum-verified native engine on first use. Use the documented fallback when unavailable; report checks that did not run.

The root CLAUDE.md is maintainer guidance; runtime instructions live in skills. See [UPSTREAM.md](UPSTREAM.md) for updates.

## Files

| Path | Role |
|---|---|
| `.claude-plugin/plugin.json` | Metadata and version |
| `skills/<command>/SKILL.md` | Entry skills, one for each public command |
| `skills/design/references/` | Shared workflow and domain references that the entry skills link, in `flow/`, `visual/` and `tools/` |
| `skills/setup/assets/DESIGN.md` | Project-system template |
| `skills/states/assets/surface.md` | State contract template |
| `skills/design/assets/theme.css` | Paired neutral-background example |
| `skills/design/assets/{figma,figcraft}.mcp.example.json` | Optional connector configuration fragments |
| `upstream/impeccable/` and `upstream.lock.json` | Unmodified pinned distribution and inventory |
| `scripts/verify.py` | Static package, skill structure, link, upstream-integrity and sample-contrast checks |
| `scripts/skill-budget.ts` | Prints the skills visible to Claude and the sum of their description characters |
| [USAGE.md](USAGE.md) | Workflow examples |
| [CHANGELOG.md](CHANGELOG.md) | Release notes |

Run `python3 scripts/verify.py` and `claude plugin validate .`. Run `node scripts/skill-budget.ts` to see the listing cost. These do not prove live connector behavior, rendered layouts or application-wide accessibility.

## Sources and licensing

Local extensions use [MIT](LICENSE). Bundled [Impeccable](https://github.com/pbakaus/impeccable) uses Apache-2.0; its [license](upstream/impeccable/LICENSE) and [notices](upstream/impeccable/NOTICE.md) are retained. No upstream affiliation or review is implied.

Contrast guidance refers to [WCAG text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) and [non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html).
