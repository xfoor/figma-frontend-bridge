---
name: figma-frontend-bridge
description: "Use when a task includes Figma URLs, node IDs, or design-to-code frontend work in this environment. This skill bridges the official figma and figma-implement-design workflows into local frontend rules: fetch exact design context and screenshots first, translate into the repo's design system, then verify visual parity in a real browser before claiming completion."
---

# Figma Frontend Bridge

This is a bridge skill, not a replacement. Use it with `figma`, `figma-implement-design`, and `frontend-house-style` when a Figma design must become repo-safe frontend code in this environment.

## Required Stack

- `figma` for design context, screenshot, variables, and asset retrieval
- `figma-implement-design` for the structured implementation workflow
- `frontend-house-style` for local token, copy, and browser-verification rules

If one of those skills applies, use them together instead of approximating the design from memory.

## Workflow

1. Get the exact design target.
- Prefer a Figma URL with the exact node ID.
- If the node is ambiguous, stop and ask for the precise frame or component instead of guessing.

2. Run the official Figma flow first.
- Fetch design context before writing code.
- Fetch a screenshot before writing code.
- Download assets from the Figma payload when needed.
- Do not start implementation from the screenshot alone.

3. Translate, do not copy.
- Treat Figma MCP output as design intent, not final repository code.
- Replace raw utility output with the project's components, tokens, spacing scale, and typography system.
- If the repo has no strong system, fall back to the local frontend defaults from `frontend-house-style`.
- Do not import new icon packs when the design payload already includes assets.

4. Preserve repo conventions.
- Reuse existing buttons, inputs, shells, typography primitives, and icon wrappers.
- Respect the repo's routing, state, and data-fetch patterns.
- If a Figma layout conflicts with the current design system, prefer the system and adjust carefully toward visual parity.

5. Validate twice.
- First against the Figma screenshot for visual parity.
- Then in a real browser for desktop width, mobile width, and console cleanliness.

## Hard Rules

- No implementation without both design context and screenshot unless the user explicitly accepts approximation.
- No literal copy-paste of generated Tailwind or React when it ignores repo conventions.
- No placeholder copy if the design already supplies real labels or product language.
- No claiming 1:1 parity without checking the browser result against Figma.
- No marking complete while console errors, clipped text, overflow, or broken states remain.

## Completion Checks

- Does the implemented component or screen match the intended Figma node?
- Were the project's existing tokens and components reused where possible?
- Do the layout, typography, and spacing still hold on desktop and mobile?
- Did browser verification pass without console errors?
- If anything is approximate, was that stated explicitly?
