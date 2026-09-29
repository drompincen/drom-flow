# Findings and verification

## Default review report

Start with the task, inspected artifacts/states, and main conclusion. Use a short prioritized list; omit categories with no findings. State “no supported findings in the inspected scope” when appropriate, with coverage limits.

For each issue:

```text
UI-01 — [Category] Short description
Severity: critical | major | minor
Scope: local | systemic
Evidence: file:line/component or image region, viewport/state, observed fact
Rule: rule ID; standard, project constraint, or heuristic
Impact: consequence for the user's task
Confidence: high | medium | low, with reason where needed
Fix: one focused, actionable correction
Verify: an observable acceptance check
```

- **Critical:** Blocks an essential task for relevant users, causes loss of work, or creates a serious foreseeable mistake with no reasonable recovery.
- **Major:** Causes substantial confusion, repeated errors, exclusion, or a burdensome workaround.
- **Minor:** Local readability, consistency, or polish issue with limited task impact.
- **Systemic scope:** Shared root cause or recurring pattern. Assign severity separately according to impact.

Classify impact in context; a contrast issue is not automatically minor and a token mismatch is not automatically critical. Do not inflate severity because a numerical threshold was crossed. Keep low-confidence risks visibly provisional.

One focused fix can require several coupled code changes. Split findings when the causes and acceptance checks are independent. Do not reduce a coherent behavior repair to a cosmetic one-line change merely to be “atomic.”

## Repair/create summary

Lead with delivered behavior and file links. Briefly connect material changes to their user benefit, report checks actually run, and identify unresolved findings or unavailable verification. Include comparison captures when available and useful. Do not call code-inspected behavior runtime-tested.

## Optional machine-readable output

When requested, return valid JSON using this shape. Arrays may be empty; do not fabricate findings to populate it. The example is illustrative, not evidence from a real UI.

```json
{
  "mode": "review",
  "task": "Save account settings",
  "coverage": {
    "artifacts": ["settings.png"],
    "states": ["default"],
    "viewport": null,
    "limitations": ["Screenshot only; keyboard and submission behavior unverified"]
  },
  "findings": [
    {
      "id": "UI-01",
      "category": "task-clarity",
      "severity": "major",
      "scope": "local",
      "rule_id": "TASK-01",
      "rule_basis": "heuristic",
      "description": "Two adjacent actions share the label Continue",
      "evidence": [{"source": "settings.png", "location": "bottom action row", "observation": "Both controls display Continue", "method": "visual"}],
      "impact": "The user cannot distinguish saving from leaving the screen",
      "confidence": "medium",
      "fix": "Label each action with its actual outcome after checking its handler",
      "verification": "Visible labels accurately distinguish the two outcomes",
      "status": "open"
    }
  ],
  "checks": [{"name": "Keyboard flow", "status": "not-run", "evidence": "No runtime available"}],
  "changed_files": []
}
```

Allowed finding status values: `open`, `fixed`, `unverified`, `accepted-exception`. Use `fixed` only after the relevant acceptance check; an edit awaiting verification is `unverified`. Use `accepted-exception` only with a documented applicable exception or an explicit user decision. Check status values: `pass`, `fail`, `not-run`, `not-applicable`.

Record actual measured values with units, method, and applicable threshold when a numeric check supports a finding. Use `null` for unknown structured values. Never serialize a visual estimate as an exact CSS measurement.
