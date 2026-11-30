---
name: journey-runbooks
description: Derive a project's user journeys from its code, docs and running UI, write each one as a markdown runbook a person can follow by hand, and generate its Playwright test from that same markdown. Use whenever work asks for user journeys, end-to-end or Playwright tests, smoke tests, user procedures or runbooks, or checks that a flow still works.
user-invocable: true
---

# Journey runbooks

A journey is one person reaching one goal through the product. This skill turns each journey into
one markdown file that is three things at once: the user procedure a person follows, the runbook an
operator uses when it breaks, and the source of its Playwright test.

**The markdown is the source of truth. No test script is authored or committed.** This is the same
rule drom-flow applies to its own scripts (see `start-here.md` there): code lives as a fenced block
under a `## <path>` heading, and the runnable file is generated from it and gitignored. A test that
lives only in a `.spec.ts` drifts from the procedure people read. A test generated from the
procedure cannot drift without the step-ID check below failing.

## Files

```text
docs/journeys/
  README.md                  index: personas, journey inventory, coverage matrix, playwright.config.ts block
  <journey-id>.md            one runbook per journey, holding its spec block
tests/journeys/              GENERATED from the markdown, gitignored, never edited
  <journey-id>.spec.ts
reports/journeys.json        machine-readable run result (Playwright JSON reporter)
```

Use `template.md` beside this file for a new runbook and `examples/sample.md` for a finished one.
On first use in a project, append to `.gitignore`:

```text
tests/journeys/
playwright.config.ts
playwright-report/
test-results/
.auth/
```

## 1. Derive the journeys

Work from evidence, not imagination. Read sources in this order and record which ones each journey
came from in its `sources:` frontmatter.

1. **Product intent.** Outputs of `/user-story`, `/user-story-mapping`, `/customer-journey-map`,
   `/jobs-to-be-done` or `/prd-development` in the project; README and `docs/`. These name the
   personas and goals.
2. **Structure.** Routes, navigation menus, page components, form submits and the API mutations
   behind them, role or permission checks. Use the repository-intelligence map the engineering skills
   describe for this; fall back to ordinary search when it is unavailable.
3. **Existing tests and support material.** Current e2e tests, QA checklists, support macros,
   incident reports. A past incident is a journey that already failed once.
4. **The running app.** Open it with Playwright (a browser tool, or `npx playwright codegen <url>`)
   and walk each candidate. Copy the exact visible labels. Codegen output is reading material only:
   transcribe what it shows into the runbook, never commit it.

Then build the inventory in `docs/journeys/README.md`:

- **One goal per journey**, named as the user's outcome in their words: `Buy a ticket`, not
  `Checkout flow`. A journey that needs "and" is two journeys.
- **Persona, trigger, outcome.** Who, what starts it, what observable state ends it.
- **Priority.** `P0` if failure loses money, data, legal standing or blocks most users; `P1` for
  frequent core use; `P2` for the rest. Aim for a small P0 set that covers the golden paths and the
  single most likely failure branch of each.
- **Label the evidence** as `Observed` (seen in the running app), `Specified` (written in a story or
  doc) or `Assumed`. An `Assumed` journey is confirmed in the running app or dropped.
- **Coverage matrix.** Journeys as rows, routes or features as columns. An empty column is a
  feature no journey exercises; list it under "Not covered" rather than hiding it.

## 2. Write the runbook

Each journey file follows `template.md`. The rules that make it work as a procedure:

1. **Steps have stable IDs** (`S1`, `S2`, …). IDs are never renumbered: a new step between S2 and
   S3 is `S2a`. The spec names each `test.step` with the same ID, and that is the link between the
   two halves.
2. **One user action per step**, imperative, in the product's language. No selectors, CSS classes,
   test IDs or function names in the Action column.
3. **Exact UI labels in bold.** `Select **Place order**` means a control whose accessible name is
   `Place order`. The spec must locate it by that name, so a renamed button fails the test and the
   runbook at the same moment, which is the point.
4. **Every step has an observable Expected result** a person could check by eye: a heading, a
   message, a value, a URL. "It works" is not a result.
5. **Preconditions are data, not prose.** Account role, seeded records, feature flags, the URL.
   Credentials are named by environment variable (`JOURNEY_USER`, `JOURNEY_PASSWORD`), never written.
6. **"If something goes wrong" is mandatory for P0.** A table of symptom, likely cause and what to
   do. This is what makes the file a runbook rather than a test description. Fill it from incidents
   and from failures you see while building the test.
7. **Manual-only steps are allowed and marked.** An emailed code or a payment provider page gets
   `manual` in the Automation column, and the spec stubs or skips it with a reason
   (`test.step.skip` or a routed mock). The procedure stays complete for humans.

## 3. Write the spec block

The spec lives in the runbook under a heading that is exactly its output path, fenced with **four
backticks** so the code may contain triple backticks:

`````text
## tests/journeys/buy-ticket.spec.ts

````ts
import { test, expect } from '@playwright/test';
...
````
`````

Locator and assertion rules:

- **Locate the way the runbook describes**: `getByRole('button', { name: 'Place order' })`,
  `getByLabel('Email')`, `getByText`. CSS and XPath are not allowed. `getByTestId` only when the
  control has no accessible name, and then report that as an accessibility finding (`/accessibility`).
- **One `test.step('S<n> …')` per runbook step**, in order, with the step's action text as its title.
  The HTML report then reads as the procedure, and a failure names the runbook line.
- **Assert the Expected column** with web-first assertions (`await expect(locator).toBeVisible()`,
  `toHaveURL`, `toHaveText`). Never `waitForTimeout`; never a bare `isVisible()` check.
- **Tag by priority** in the test title: `test('Buy a ticket @p0', …)`, so `--grep @p0` is the smoke run.
- **Independent and repeatable.** Each journey seeds what it needs (API call or fixture in
  `beforeEach`) and does not depend on another journey's leftovers. Sign-in happens once in a
  `setup` project that writes `.auth/<persona>.json` storage state.

The shared `playwright.config.ts` lives the same way, as a block in `docs/journeys/README.md` under
`## playwright.config.ts`. A working config is in `examples/sample.md`.

## 4. Generate, check, run

These commands are the whole toolchain. They are documented here, not stored as script files.

**Generate** every spec and the config from the markdown (POSIX awk; only headings naming
`tests/journeys/*.ts` or `playwright.config.ts` are written, and paths containing `..` are refused):

```bash
awk -v out="${OUT:-.}" '
  /^## / && !f { n = 0; p = $2
                 if (NF == 2 && p !~ /\.\./ && (p ~ /^tests\/journeys\/[A-Za-z0-9._\/-]+\.ts$/ || p == "playwright.config.ts")) n = 1
                 next }
  /^````[[:space:]]*$/ && f { f = 0; close(t); n = 0; next }
  /^````[A-Za-z0-9_-]*[[:space:]]*$/ && !f {
                 if (n) { f = 1; t = out "/" p; d = t; sub(/\/[^\/]*$/, "", d)
                          system("mkdir -p \"" d "\""); printf "" > t }
                 next }
  f { print > t }' docs/journeys/*.md
```

**Check for drift** before committing: regenerate into a scratch directory and compare. A
difference means someone edited a generated file; copy the change back into the markdown block, then
regenerate.

```bash
OUT=$(mktemp -d)  # then run the generate command above, and:
diff -r "$OUT/tests/journeys" tests/journeys && diff "$OUT/playwright.config.ts" playwright.config.ts
```

**Check that steps and spec agree.** For each runbook, the step IDs in its Steps table must equal,
in order, the IDs in its `test.step` titles:

```bash
for f in docs/journeys/*.md; do [ "$(basename "$f")" = README.md ] && continue
  a=$(grep -oE '^\| *S[0-9]+[a-z]? *\|' "$f" | tr -dc 'Sa-z0-9\n')
  b=$(grep -oE "test\.step(\.skip)?\('S[0-9]+[a-z]?" "$f" | grep -oE 'S[0-9]+[a-z]?$')
  [ "$a" = "$b" ] || echo "MISMATCH $f"
done
```

**Run**, smoke first:

```bash
npx playwright test --grep @p0      # smoke
npx playwright test                 # all journeys
```

The config writes `reports/journeys.json`. Read the JSON result, not the HTML, and open a trace
(`npx playwright show-trace`) only for a failing journey. For repeat-until-green work follow
`workflows/closed-loop.md` with check command `npx playwright test` and pass condition
`stats.unexpected == 0` in `reports/journeys.json`.

## 5. Triage a failure

Classify before touching anything:

| Class | Sign | Fix in |
|---|---|---|
| Product defect | The runbook step, followed by hand, also fails | the product; the runbook stays |
| Intended UI change | The label or flow changed on purpose | the runbook's Action and Expected, then the spec block, then regenerate |
| Environment or data | Seed missing, service down, expired credentials | preconditions or seeding; add the symptom to "If something goes wrong" |
| Flake | Passes on retry, timing-dependent | the locator or assertion (web-first, wait on state); never a sleep or an added retry |

Never weaken an Expected result or delete a step to make a run green. If behaviour changed
intentionally, change the runbook first, because people follow it.

After a fully passing run, set `last-verified:` in each passing runbook's frontmatter to the date and
short commit, so a reader can see how fresh the procedure is.

## Done means

- `docs/journeys/README.md` lists every journey with persona, priority and evidence label, and the
  coverage matrix names what is not covered.
- Every P0 journey has a runbook with steps, expected results, an "If something goes wrong" table
  and a spec block.
- Generate, drift check and step check all pass, and nothing under `tests/journeys/` is tracked.
- `npx playwright test --grep @p0` passes, with the result in `reports/journeys.json`.
