# Rules and measurement

Use these IDs in findings. Start with task completion and user consequences, then choose a measurement that can test the concern. A metric without an applicable task or constraint is not a violation.

## Evidence discipline

- **Image:** Describe regions or bounding boxes as `(x, y, width, height)` relative to the original image. Mark estimated geometry and OCR text as approximate. Do not equate image pixels with CSS pixels without knowing scale. Crops do not show the whole page.
- **DOM/runtime:** Record route, state, viewport, selector, and measured property. Check actual computed styles and accessibility semantics when available.
- **Source:** Cite file and line or component. Trace token aliases and style inheritance before declaring a literal off-system. Use AST-based measurements if exact complexity counts matter; visual estimates are not parser results.
- **Confidence:** High for directly observed or measured evidence; medium for a supported inference; low for a hypothesis requiring another artifact or test. State the missing observation instead of inventing it.

Color histograms, element counts, and nesting depth may locate concerns. They do not establish confusion, usability, or accessibility by themselves.

## Task and behavior

| ID | Decision criterion | Evidence and focused correction |
| --- | --- | --- |
| TASK-01 | The screen communicates its purpose and supports the user's immediate task. | Trace the task and identify ambiguous labels or missing necessary information. Replace a specific vague label or expose the required information. |
| TASK-02 | Action prominence reflects importance and consequences. | Compare hierarchy within the relevant task region. If unrelated actions compete with the main action, reduce secondary emphasis. Browsing pages can have several legitimate destinations. |
| TASK-03 | Actions produce understandable feedback and a reachable outcome. | Exercise the transition. Expose pending/completion feedback or repair a demonstrated dead end. A terminal confirmation or reading page need not invent another next action. |
| TASK-04 | Errors identify the problem and a useful recovery. | Trigger a realistic error; check guidance and preserved input. Fix the specific recovery failure rather than merely changing red styling. |
| TASK-05 | Irreversible actions are distinguishable and prevent foreseeable mistakes. | Inspect wording, placement, consequences, and recovery options. Use confirmation or undo when appropriate to impact and reversibility. |

## Hierarchy and visual structure

| ID | Decision criterion | Evidence and focused correction |
| --- | --- | --- |
| VIS-01 | Repeated elements use consistent intentional alignment. | Compare common edges, text baselines, and layout containers. Correct an outlier relative to its peers. Account for optical alignment, borders, and text metrics. |
| VIS-02 | Spacing makes relationships clear. | Compare within-group and between-group gaps in context. Increase a specific group boundary or reduce a misleading internal gap. No universal 40px boundary defines relatedness. |
| VIS-03 | Typography conveys content roles and remains readable. | Check role consistency, wrapping, line length, and visual emphasis. Adjust a role or container. Weight, position, and whitespace can establish hierarchy without a 1.25 size ratio. |
| VIS-04 | Content fits supported layouts and text sizes. | Check narrow/wide layouts, long labels, zoom, and representative localized text. Repair overflow and overlap; preserve intentional two-dimensional content where necessary. |

## Cognitive effort and disclosure

| ID | Decision criterion | Evidence and focused correction |
| --- | --- | --- |
| LOAD-01 | Users can recognize options without unnecessary recall or repeated work. | Identify the information they must remember across steps. Keep it nearby or prefill safely. |
| LOAD-02 | Choices are distinguishable and organized around the task. | Inspect duplicate, poorly named, or undifferentiated options. Group or clarify those options. A dense expert toolbar is not automatically overloaded. |
| LOAD-03 | Disclosure reduces irrelevant detail without obstructing essential work. | Identify what users need now versus occasionally. Collapse only secondary content. Do not hide required instructions, errors, frequent controls, or comparison attributes to reduce counts. |
| LOAD-04 | Comparisons preserve common attributes and context. | Align meaningful attributes across items. Use a table or columns when space permits; on narrow layouts preserve labels and comparable ordering. |

## Design-system consistency

| ID | Decision criterion | Evidence and focused correction |
| --- | --- | --- |
| SYS-01 | Repeated design values use the project's tokens or documented exceptions. | Inspect CSS variables, theme objects, utility configuration, and resolved values. Replace an unjustified duplicate with an existing semantic token. Do not invent a token name or replace a status color with a brand color just because they look similar. |
| SYS-02 | Equivalent controls share behavior and appropriate variants. | Inspect shared components and state styles. Consolidate a demonstrated divergence without changing legitimate context-specific variants. |
| SYS-03 | Token and component behavior works in supported modes. | Check theme/density/breakpoint variants and token aliases. Fix a semantic mapping at the correct level. Do not assume light-theme values apply everywhere. |

Figma variables can store reusable values and aliases, organized into collections and modes. Use supplied Figma artifacts as evidence if available; no Figma connection is required. [Figma variables, collections, and modes](https://help.figma.com/hc/en-us/articles/14506821864087-Overview-of-variables-collections-and-modes).

## Accessibility checks

Use the project's applicable target. When none is supplied, WCAG 2.2 AA is a useful review baseline, not a claim of certification. The checks below are a subset. Verify the linked criterion and its exceptions before making a conformance finding.

- **A11Y-01 — Name and semantics:** Prefer native buttons, links, and labeled fields. Check the computed accessible name and role. Visible button text or an associated label often supplies the name; `aria-label` is not mandatory on every control. Where visible text labels a control, its accessible name must contain that text. Avoid replacing “Save changes” with an unrelated hidden name. [Label in Name](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html).
- **A11Y-02 — Keyboard and focus:** Exercise Tab/Shift+Tab and the keys appropriate to the control. Inspect visible focus, logical order, overlays, and return focus after dismissal. Static screenshots leave these checks unverified. Consult the applicable keyboard and focus criteria in [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
- **A11Y-03 — Text contrast:** Compare foreground and actual composited background. AA minimum is 4.5:1 for ordinary text, 3:1 for large text (at least 18pt, or 14pt bold). Evaluate exceptions such as inactive controls and logotypes. Avoid sampling antialiased edge pixels as the text color. Gradients/images require checking the backgrounds behind the text. [Contrast Minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).
- **A11Y-04 — Non-text contrast and cues:** Necessary visual information identifying UI components/states and meaningful graphics generally needs 3:1 against adjacent colors, subject to criterion exceptions. Do not apply this ratio to every decorative border. Provide a non-color cue when color carries information. [Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html); [WCAG 2.2, Use of Color](https://www.w3.org/TR/WCAG22/#use-of-color).
- **A11Y-05 — Pointer targets:** WCAG 2.2 AA's minimum is 24 by 24 CSS pixels, with spacing, equivalent-control, inline, user-agent, and essential exceptions. Measure the interactive hit area, not just its icon. Small targets can qualify through spacing; inspect the criterion before flagging a failure. Larger touch targets may be a design preference. [Target Size Minimum](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html).
- **A11Y-06 — Reflow:** For vertically scrolling content, inspect behavior at 320 CSS pixels wide; the corresponding limit for horizontally scrolling content is 256 CSS pixels high. Check for loss of content/function or unnecessary scrolling in two dimensions, with exceptions for content requiring two-dimensional layout. A screenshot at one width cannot establish this. [Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html).
- **A11Y-07 — Forms and status:** Inspect persistent labels, instructions, error association, and announcement of relevant dynamic status. Do not rely on placeholder text as the only field label. Check actual semantics and behavior rather than adding ARIA indiscriminately. [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

Contrast ratio, when measured: linearize sRGB channels (`c/12.92` if normalized `c <= 0.04045`, otherwise `((c + 0.055)/1.055)^2.4`), then `L = 0.2126R + 0.7152G + 0.0722B`; ratio is `(lighter L + 0.05)/(darker L + 0.05)`. Resolve alpha/compositing before calculation. Do not round a failing ratio upward into a pass. Label screenshot-derived values approximate when color or scale is uncertain. Formula basis: [WCAG relative luminance](https://www.w3.org/TR/WCAG22/#dfn-relative-luminance).

## Implementation quality

- **CODE-01:** Trace event handlers, form submission, validation, loading/error transitions, and state ownership. Report a demonstrated interaction bug or a maintenance risk separately from visual usability.
- **CODE-02:** Prefer existing primitives and semantic tokens. Inline dynamic styles can be appropriate. Intrinsic layout values such as `auto`, percentages, `min-content`, and calculated dimensions are not inherently spacing-token violations.
- **CODE-03:** Component length, nesting, and prop counts are maintenance signals. Refactor around responsibilities or duplicated behavior when it improves the change; preserve public behavior and avoid arbitrary splitting for a numerical quota.

## Contextualize the supplied numeric rules

These original suggestions can become project-specific checks only when deliberately adopted. Otherwise use the interpretation below.

| Original suggestion | Use in this skill |
| --- | --- |
| 8px grid; baseline deviation at most 2px; parent offset at most 4px | Compare against the actual layout system and repeated roles. Document tolerance and coordinate scale when measuring. |
| Spacing only 4/8/12/16/24/32 | Optional starter scale; prefer existing tokens and legitimate exceptions. |
| One focal point; heading/body ratio at least 1.25; at most 3 sizes / 2 families | Review role clarity and competition within the task. Do not flatten necessary hierarchy or override brand typography by count. |
| Related elements below 40px apart, unrelated above 40px | Judge relative spacing, containment, and context. |
| At most 7 interactive elements, 3 colors, 2 decisions per step | Investigate competing choices and semantic color roles. Count alone cannot establish cognitive overload. |
| Content beyond 500px must collapse; more than 3 choices must group | Use task relevance and scanability. Scrolling and visible comparison are often appropriate. |
| Primary action at least 20% larger or higher contrast | Establish perceptible priority through position, grouping, size, and emphasis while meeting actual contrast requirements. |
| Components at most 150 lines, depth 4, 10 props | Optional maintainability thresholds; not evidence of human confusion. |
| Every interactive element needs an aria-label | Require appropriate accessible names and semantics; prefer visible/native labeling. |
| No one-off styles or inline styles | Check semantic consistency and justify meaningful exceptions. |

When the user explicitly requests a strict custom rubric, report its configured checks separately from UX findings and accessibility requirements. Explain when a requested fix would make the task harder, and propose a solution preserving the user's objective.
