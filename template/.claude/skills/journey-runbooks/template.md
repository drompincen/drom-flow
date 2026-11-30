---
id: <journey-id>                 # kebab-case, equals the file name and the spec name
title: <Goal in the user's words>
persona: <who>
priority: P0 | P1 | P2
trigger: <what makes the person start>
outcome: <observable end state>
evidence: Observed | Specified | Assumed
sources: [<story, doc, route file, incident>]
status: draft | automated | manual-only
last-verified: <YYYY-MM-DD @ short-commit, set after a passing run>
---

# <Goal in the user's words>

<One or two sentences: who does this, why, and what they have when it is done.>

## Before you start

| Need | Value |
|---|---|
| URL | `<base URL>/<path>` |
| Account | `<role>`; credentials in `JOURNEY_USER` / `JOURNEY_PASSWORD` |
| Data | <records that must exist, and how they are seeded> |
| Flags | <feature flags or config> |

## Steps

| Step | Action | Expected result | Automation |
|---|---|---|---|
| S1 | Open **<page>** | The **<heading>** heading is shown | auto |
| S2 | Select **<label>** | <what the person sees> | auto |
| S3 | <action that cannot run headless> | <result> | manual |

## Done when

<The outcome, restated as what a person checks: a confirmation, a record, an email.>

## If something goes wrong

| Symptom | Likely cause | What to do |
|---|---|---|
| <what the person sees> | <cause> | <action, who to contact> |

## tests/journeys/<journey-id>.spec.ts

````ts
import { test, expect } from '@playwright/test';

test.describe('<Goal in the user\'s words>', () => {
  test('<Goal> @p0', async ({ page }) => {
    await test.step('S1 Open <page>', async () => {
      await page.goto('/<path>');
      await expect(page.getByRole('heading', { name: '<heading>' })).toBeVisible();
    });
    await test.step('S2 Select <label>', async () => {
      await page.getByRole('button', { name: '<label>' }).click();
      await expect(page.getByText('<what the person sees>')).toBeVisible();
    });
    await test.step.skip('S3 <action> (manual: <reason>)', async () => {});
  });
});
````
