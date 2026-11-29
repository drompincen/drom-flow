# Sample: a ticketing app with one P0 journey

This sample holds two files of a host project, separated by the horizontal rule:
`docs/journeys/README.md` (index and shared config) and `docs/journeys/buy-ticket.md` (one
runbook). Running the generate command from the skill over this file writes
`playwright.config.ts`, `tests/journeys/auth.setup.ts` and `tests/journeys/buy-ticket.spec.ts`.

---

<!-- docs/journeys/README.md -->

# User journeys

Generated tests live in `tests/journeys/` and are gitignored. Edit this folder, never them.

## Personas

| Persona | Who | Account |
|---|---|---|
| Attendee | Member of the public buying for an event | `JOURNEY_USER` / `JOURNEY_PASSWORD` |
| Organiser | Creates events and reads sales | `JOURNEY_ORGANISER_USER` / `JOURNEY_ORGANISER_PASSWORD` |

## Inventory

| Journey | Persona | Priority | Evidence | Sources | Status |
|---|---|---|---|---|---|
| [Buy a ticket](buy-ticket.md) | Attendee | P0 | Observed | story TIX-12, `src/routes/checkout.ts`, incident 2026-10-03 | automated |
| Get a refund | Attendee | P1 | Specified | story TIX-31 | draft |
| Publish an event | Organiser | P0 | Assumed | `src/routes/admin/events.ts` | draft, confirm in app |

## Coverage

| Journey | Sign in | Events list | Checkout | Refunds | Admin |
|---|---|---|---|---|---|
| Buy a ticket | x | x | x | | |
| Get a refund | x | | | x | |
| Publish an event | x | | | | x |

Not covered: password reset, organiser sales report.

## playwright.config.ts

````ts
import { defineConfig, devices } from '@playwright/test';

const baseURL = process.env.JOURNEY_BASE_URL ?? 'http://localhost:3000';

export default defineConfig({
  testDir: 'tests/journeys',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 1 : 0,
  reporter: [
    ['list'],
    ['json', { outputFile: 'reports/journeys.json' }],
    ['html', { open: 'never' }],
  ],
  use: { baseURL, trace: 'on-first-retry', screenshot: 'only-on-failure' },
  webServer: process.env.JOURNEY_START_CMD
    ? { command: process.env.JOURNEY_START_CMD, url: baseURL, reuseExistingServer: !process.env.CI }
    : undefined,
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    {
      name: 'attendee',
      testIgnore: /.*\.setup\.ts/,
      use: { ...devices['Desktop Chrome'], storageState: '.auth/attendee.json' },
      dependencies: ['setup'],
    },
  ],
});
````

## tests/journeys/auth.setup.ts

````ts
import { test as setup, expect } from '@playwright/test';

// Signs the attendee in once and saves the session for every attendee journey.
setup('sign in as attendee', async ({ page }) => {
  const user = process.env.JOURNEY_USER;
  const password = process.env.JOURNEY_PASSWORD;
  if (!user || !password) throw new Error('Set JOURNEY_USER and JOURNEY_PASSWORD');
  await page.goto('/login.html');
  await page.getByLabel('Email').fill(user);
  await page.getByLabel('Password').fill(password);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page.getByRole('heading', { name: 'Upcoming events' })).toBeVisible();
  await page.context().storageState({ path: '.auth/attendee.json' });
});
````

---

<!-- docs/journeys/buy-ticket.md -->

```yaml
id: buy-ticket
title: Buy a ticket
persona: Attendee
priority: P0
trigger: The attendee wants to go to an upcoming event
outcome: An order confirmation with an order number is shown
evidence: Observed
sources: [story TIX-12, src/routes/checkout.ts, incident 2026-10-03]
status: automated
last-verified: 2026-11-29 @ 25f5533
```

# Buy a ticket

A signed-in attendee picks an upcoming event, enters who the ticket is for, and places the order.
When it is done they have an order number they can quote to support.

## Before you start

| Need | Value |
|---|---|
| URL | `<base URL>/events.html` |
| Account | Attendee; credentials in `JOURNEY_USER` / `JOURNEY_PASSWORD` |
| Data | At least one event with tickets left (the seed creates "Harbour Jazz Night") |
| Flags | none |

## Steps

| Step | Action | Expected result | Automation |
|---|---|---|---|
| S1 | Open the events page | The **Upcoming events** heading is shown | auto |
| S2 | Next to **Harbour Jazz Night**, select **Buy ticket** | The **Your details** form opens | auto |
| S3 | Enter the attendee's name in **Full name** and their address in **Email** | Both fields show what was typed | auto |
| S4 | Select **Place order** | **Order confirmed** is shown with an order number starting `TIX-` | auto |
| S5 | Check the confirmation email arrives | One email with the same order number | manual |

## Done when

The **Order confirmed** page shows an order number, and the same number arrives by email.

## If something goes wrong

| Symptom | Likely cause | What to do |
|---|---|---|
| **Buy ticket** is missing | The event is sold out or the seed did not run | Re-run the seed; check the event's ticket count |
| **Place order** does nothing | Payment service unreachable | Check the payment service status page, then retry |
| No order number on the confirmation | Order saved but numbering failed (incident 2026-10-03) | Do not retry; find the order by email in the admin and page the on-call |

## tests/journeys/buy-ticket.spec.ts

````ts
import { test, expect } from '@playwright/test';

test.describe('Buy a ticket', () => {
  test('Buy a ticket @p0', async ({ page }) => {
    await test.step('S1 Open the events page', async () => {
      await page.goto('/events.html');
      await expect(page.getByRole('heading', { name: 'Upcoming events' })).toBeVisible();
    });
    await test.step('S2 Next to Harbour Jazz Night, select Buy ticket', async () => {
      const event = page.getByRole('listitem').filter({ hasText: 'Harbour Jazz Night' });
      await event.getByRole('button', { name: 'Buy ticket' }).click();
      await expect(page.getByRole('heading', { name: 'Your details' })).toBeVisible();
    });
    await test.step('S3 Enter name and email', async () => {
      await page.getByLabel('Full name').fill('Ada Lovelace');
      await page.getByLabel('Email').fill('ada@example.test');
      await expect(page.getByLabel('Full name')).toHaveValue('Ada Lovelace');
      await expect(page.getByLabel('Email')).toHaveValue('ada@example.test');
    });
    await test.step('S4 Select Place order', async () => {
      await page.getByRole('button', { name: 'Place order' }).click();
      await expect(page.getByRole('heading', { name: 'Order confirmed' })).toBeVisible();
      await expect(page.getByText(/TIX-\d+/)).toBeVisible();
    });
    await test.step.skip('S5 Check the confirmation email arrives (manual: no test mailbox)', async () => {});
  });
});
````
