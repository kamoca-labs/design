---
name: mockup
description: Creates an inspectable UI proposal with all applicable screen states and responsive variants before implementation. Use when a new screen or a UI change needs a mockup, a prototype or user approval. Implementation waits for explicit approval of the current proposal.
argument-hint: "[screen or idea]"
---

# Mock up, iterate, approve

**Rule:** build a reviewable proposal before changing the product implementation. Only the user's explicit approval of that proposal opens implementation for its approved scope.

Read [the shared workflow](../design/references/flow/workflow.md) and [visual/responsive.md](../design/references/visual/responsive.md) with the Read tool. Load `design:states` with the Skill tool. Use bundled shape/new-work playbooks for ideation and existing project context for fidelity. Do not run their product implementation steps before approval.

## Two rounds

- **Round 1, the idea, with the user.** This session draws it and changes it in conversation: every applicable state, only at the main desktop width, in the light theme. Never give this round to an agent, because an agent cannot hear the user. When the current session holds other work, do the round in a session of its own, with this skill.
- **Round 2, the variants.** Only after the user approved round 1: the same states at the other widths and in the other themes. The rules are now known, so an agent draws it: `design:figcraft-designer`, or `design:figma-designer` for a Figma file. One agent at a time per document. Give it the approved frames, the state contract and what the user decided. Look at the captures, correct them and show them to the user. A small local artifact stays in this session.

The approval of the idea opens round 2. The approval of the whole mockup, after round 2, opens the implementation.

## Steps

1. Establish the idea, target screen/flow, user goal and existing design system. Enumerate every applicable state in the state contract, including control states, recovery and content extremes. Record non-applicable categories with reasons and unresolved product rules as open decisions.
2. Choose the available review medium: a Figma/FigCraft draft when connected and desired. Otherwise, use a self-contained local HTML artifact or another inspectable mockup. When relevant, use `design:connect` and the provider guidance in [tools/figma.md](../design/references/tools/figma.md) or [tools/figcraft.md](../design/references/tools/figcraft.md). A plain written description does not substitute for a visual proposal.
3. Keep local proposal files under `docs/design/mockups/<screen>/` or the project's established prototype directory, separate from production source/routes. Do not install a new app framework or change the running product merely to create a mockup. Use controlled fictional data without invented factual marketing claims.
4. Render the main state and every applicable alternate state. Use linked frames, component variants or an interactive state switcher so the user can inspect them. Include navigation between relevant screens and show recovery, focus/feedback and motion intent where it affects understanding. Label simulated actions and data clearly.
5. At the end of round 2, show responsive compositions at every width of the project's breakpoint scale, plus a base width below the first breakpoint, in every supported theme. For a local interactive artifact, support resizing, theme switching and explicit state selection. For fixed frames, lay out a full board: every applicable state in every width row and theme block, in the same order (see the state board in [tools/figcraft.md](../design/references/tools/figcraft.md), which applies to any canvas tool). Check contrast, typography and surface pairings in the proposal.
6. In each round, present the artifact path or design links, state/viewport coverage, outstanding decisions and a concise description of the proposed changes. Ask for approval of the current artifact. Stop before product implementation while the answer is pending; silence, elapsed time, approval of the idea alone or a previous artifact is not approval of this version.
7. Iterate in the artifact on feedback. Keep the state contract current. Once the user approves, record the approved artifact/version, scope, decisions and pending implementation verification in `docs/design/mockups/<screen>/APPROVAL.md` or the existing project equivalent. Record actual approval only; do not prefill it as granted.
8. Implement only the approved scope through the project's behavior/test workflow. New substantial visual, interaction or state changes return the affected proposal to review. Routine faithful implementation choices do not require another approval.

Prototype coverage is design evidence, not proof that the real application handles those states. Implementation still needs scoped behavior checks and rendered verification against the approved proposal.
