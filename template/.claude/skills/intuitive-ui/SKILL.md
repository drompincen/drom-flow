---
name: intuitive-ui
description: "Evaluate, repair, and create intuitive user interfaces from screenshots (PNG/SVG), HTML/CSS, or JS/React code. Use for UI critiques, usability reviews, confusing flows, visual hierarchy, design-system consistency, and building or improving screens. Produces evidence-based findings and implements requested fixes with responsive and interaction checks. Use broader accessibility or performance audits when those are the sole task."
---

# Intuitive UI

Help people understand a screen, choose an action, complete their task, and recover from mistakes. Combine the supplied runbook's behavior-first approach with reusable design-system components and measurable checks. Heuristics guide judgment; they do not prove human intuitiveness. Do not attribute the runbook's numerical limits to Electronic Ink or Figma as official standards.

## Choose the operation

Infer the operation from the user's request; optional invocation arguments are ordinary task instructions.

- **Review / judge:** Inspect the supplied UI and report findings. Do not edit implementation files unless asked.
- **Repair / improve:** Diagnose, implement the requested improvements, and verify the result. A repair request authorizes relevant edits; do not stop at recommendations.
- **Create / build:** Turn the brief into a working UI in the requested stack. Define the task and states, implement, render, and inspect. A QA report alone does not complete this operation.

Examples in Claude Code:

```text
/intuitive-ui review screenshots/checkout.png
/intuitive-ui repair src/components/Checkout.tsx
/intuitive-ui create a responsive account settings page using our existing components
```

If the mode is unclear, infer it from the verb and context. If no target is available, ask for the target. Ask about users, task, or constraints only when the missing answer changes the design materially; otherwise state a reasonable assumption and proceed.

## Establish the task and evidence

1. Identify the intended user, their immediate task, the success state, and relevant device/input conditions. Distinguish a guided transaction from browsing, reading, comparison, or expert work.
2. Read applicable project instructions and inspect existing components, tokens, themes, and representative screens. Preserve the product's identity, terminology, data contracts, and requested scope.
3. Inspect supplied artifacts before judging them. Read local images with an image-capable tool. For SVG, inspect the rendered image and source when available. For code, trace the relevant components, styles, handlers, and state transitions. Use browser tools or project preview commands if available.
4. Record evidence limits: image dimensions, viewport, crop, zoom/device scale if known, route/state, and files inspected. A screenshot cannot establish keyboard access, accessible names, hover behavior, real task completion, or design-token usage. Code alone cannot prove the rendered layout or actual usability.

Prefer existing project tools; this skill requires no particular MCP server, Figma account, browser package, or paid service. If rendering is unavailable, finish the supported analysis or implementation and state which checks remain unverified.

## Apply the principles

Read [references/rules.md](references/rules.md) for the rule IDs, measurement methods, exceptions, and accessibility checks. Apply relevant rules throughout all three operations.

- **Task clarity:** Labels explain the action and outcome. Users can find the information needed to act and understand what happens next.
- **Hierarchy and grouping:** Emphasis follows task importance. Related information reads as a group. Alignment, type, and spacing establish a repeatable structure.
- **Manageable decisions:** Reduce unnecessary recall, duplicate choices, and irrelevant detail. Preserve information needed for comparison and frequent work.
- **Behavior and recovery:** Provide observable feedback and useful recovery for the states the feature can enter. Keep entered work when feasible.
- **Consistency:** Reuse the actual design system's semantic tokens and component variants. Check responsive behavior and themes, not merely matching literal values.
- **Inclusive interaction:** Support semantic controls, accessible names, keyboard operation, readable contrast, and usable layouts across relevant sizes.

Separate three kinds of rules:

1. **Standards:** Cite the actual applicable requirement and check its exceptions.
2. **Project constraints:** Enforce documented tokens, variants, and acceptance criteria. If a project constraint conflicts with accessibility or task completion, surface the conflict and propose a compatible correction.
3. **Heuristics:** Explain the task-specific reason to change something. Counts, ratios, and complexity measures are review signals unless the project explicitly adopts them as constraints.

Never hide useful controls or refactor working components merely to hit arbitrary numerical limits. Distinguish aesthetic preference from a supported usability issue. Qualitative judgment is useful when its evidence and uncertainty are explicit.

## Review

Walk the main task from entry through completion or recovery. For static inputs, describe the visible sequence and mark transitions that cannot be checked. Inspect the most consequential problems first: blocked actions, lost work, unclear choices, inaccessible controls, then consistency and polish.

For each finding, identify a concrete location, observed evidence, rule, user consequence, confidence, one focused fix, and a way to verify it. Distinguish observed failures from plausible risks. Consolidate repeated instances into a systemic finding with representative locations; systemic is a scope label, not a severity.

Use [references/reporting.md](references/reporting.md) for the compact report format and optional JSON contract. Do not invent an overall intuitiveness score or declare full accessibility conformance from partial checks.

## Repair

Establish the current behavior and a comparison screenshot when possible. Implement the smallest coherent change that resolves the relevant user problem. Fix a shared component when that is the demonstrated cause, checking other affected uses. Avoid unrelated redesigns, dependency changes, or API changes.

For each material change, connect the finding to an acceptance check. Preserve working input, navigation, submission, and cancellation behavior. When the supplied artifact is only an image, deliver the requested revised design or an annotated repair specification using available tools; distinguish that artifact from a deployed or implemented UI.

After editing, render the affected screen when possible and repeat the task and the checks affected by the change. Compare like states and viewport sizes. Repair regressions introduced by the patch. Stop when the agreed acceptance checks pass; if progress depends on unavailable data, tools, or a product decision, report the remaining limitation precisely.

## Create

Before implementation, form a short design brief: user/task, essential content, main action where applicable, completion/recovery states, and layout behavior at narrow and wide widths. Infer these from the request and existing application when possible.

Use the existing component library and token vocabulary. If none exists, define a small coherent set of semantic color roles, spacing steps, type roles, and control variants appropriate to the brief. A 4/8-based spacing scale can be a starting choice, not a universal rule. Follow the user's visual direction; avoid imposing a generic dashboard or decorative card layout on unrelated content.

Build the main task with realistic labels and content lengths. Include relevant loading, empty, success, error, disabled, and validation states; do not create meaningless variants for states the feature cannot enter. Keep important instructions and comparison information visible. Use disclosure for genuinely secondary detail and label the trigger clearly.

Implement functioning interactions within the authorized scope. If the backend or data is unavailable, identify simulated behavior and keep the integration boundary clear. Deliver the actual files or design artifact the user requested.

## Verify and finish

Scale verification to the affected behavior:

- Inspect a rendered view at the intended desktop and narrow viewport, with representative content. Check clipping, overlap, wrapping, sticky elements, and reflow.
- Exercise the main action, error recovery, and changed interactions. Check keyboard navigation, visible focus, and names/labels when runtime access permits.
- Use existing lint, type, build, accessibility, or targeted behavior checks when relevant. Automated checks supplement visual and task inspection.
- Recheck changed shared components in affected contexts. Do not claim a check ran when only code was inspected.

Return the outcome first. For review, provide prioritized findings and coverage limits. For repair/create, link the delivered files, summarize meaningful changes, report checks actually run, and state remaining issues. The user's requested format takes precedence over the default report.

## Basis and compatibility

Adapted from the user's “Human-Intuitive UI QA for AI Systems” runbook. Its numerical suggestions are contextualized in the rule reference. Figma provides variables, styles, and component mechanisms; the project's own system defines its design constraints.

This folder uses Claude Code's standard [skill format and slash invocation](https://code.claude.com/docs/en/skills). It needs no Codex metadata or cross-skill dependencies. Supporting files resolve relative to this `SKILL.md`.
