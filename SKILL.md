---
name: proline-support
description: Use when answering questions about, navigating, or troubleshooting the ProLine roofing CRM (proline.app) — finding where a setting or screen lives, what a pipeline stage means and how it maps to reporting status, what a screen or tab does, how to perform an action (add a lead source, build a quote, configure stages/automations), or explaining the data model (projects, jobs, contacts, orgs, quotes, orders, invoices, payments).
---

# ProLine Support

Reference catalog of the **ProLine** roofing CRM UI (proline.app), a Bubble.io app. Use it to locate any screen, explain any field/stage, or walk a user through a task. All example data is redacted — describe the UI, not any real account.

## How ProLine is organized

Four surfaces:
1. **Boards** — kanban of **Orgs / Projects / Jobs**. The Project is the central record; it moves through pipelines (Leads → Appointment → Sold/Production → Billing, with No Pitch / Pitch Miss off-ramps).
2. **Project Detail** — opened from a board card. Left pane = fields; right pane = 11 tabs (Activity, Workflows, Events, Files, Tasks, Measure, Quote, Order, Jobs, Billing, Budget).
3. **App nav** (left sidebar) — Dashboard (analytics), Tasks, Events, Messages (SMS/Chat), Calls, + (create).
4. **Admin** — the top-left **hamburger** menu (Data Manager, Workflows, Integrations, Contractor Hub, ProTrainer AI, Manage Team, Plan & Billing, Account Settings, **Company Settings**).

## Finding things fast

| User asks… | Where it is |
|------------|-------------|
| Pipeline stages / what a stage means | Boards funnel pills; configured at Company Settings → Projects → Stages. See `references/pipeline-stages.md` |
| **Add/edit a lead source** | Company Settings → **Contacts** → Lead Sources → **+ Add Lead Source**. See `references/company-settings-contacts.md` |
| Project types / categories / tags / areas | Company Settings → Projects → Types/Categories/Tags/Areas. `references/company-settings-projects.md` |
| Quotes / estimates | Project Detail → Quote tab; templates at Company Settings → Quote Templates. `references/project-tabs.md` |
| Material orders | Project Detail → Order tab (ABC Supply / QXO). `references/project-tabs.md` |
| Invoices / payments / merchant fees | Project Detail → Billing tab; Company Settings → Invoice Templates (merchant settings). `references/project-tabs.md`, `references/company-settings-pricing-templates-merchant.md` |
| Job profitability / costs | Project Detail → Budget tab. `references/project-tabs.md` |
| Automations / speed-to-lead | Main menu → Workflows; triggers via Event Types. `references/workflows.md` |
| Bulk edit / CSV import-export | Main menu → Data Manager. `references/data-manager.md` |
| Users, roles, permissions | Main menu → Manage Team. `references/manage-team.md` |
| Integrations (GAF, CompanyCam, QuickBooks…) | Main menu → Integrations. `references/integrations.md` |
| Plan, seats, billing | Main menu → Plan & Billing. `references/account-and-billing.md` |
| Calendars / phone / quiet hours / email signature | Company Settings (Events / Phone / Automation Rules / Emails). `references/company-settings-automation-phone-comms.md` |

## URL pattern

Most admin screens are `https://proline.app/company-settings/<section>` (e.g. `/projects/stages`, `/contacts`) or top-level (`/data-manager/projects`, `/workflows/folders`, `/integrations`, `/manage-team`, `/billing`). Full map in `references/navigation.md`.

## Pipeline status mapping (the gotcha)

Each stage maps to a reporting **status** (Lead, Inspection, Open, Won, Complete, Closed, Lost, Disqualified). Dashboards aggregate on *status*, so many differently-named stages collapse to `Lost` or `Won`. Always check `references/pipeline-stages.md` before reasoning about a metric.

## Reference index

- `references/overview.md` — what ProLine is, at a glance
- `references/navigation.md` — full nav skeleton + URL map
- `references/pipeline-stages.md` — every pipeline, stage, and status mapping
- `references/boards.md`, `references/project-detail.md`, `references/project-tabs.md` — core record screens
- `references/dashboard.md`, `references/nav-apps.md` — analytics + comms apps
- `references/admin-menu.md` + `references/data-manager.md`, `references/workflows.md`, `references/integrations.md`, `references/manage-team.md`, `references/account-and-billing.md` — admin
- `references/company-settings*.md` — every Company Settings sub-form
- `references/*(entity).md` — data model (Project, Job, Contact, Org, Quote, Order, Invoice, Payment, Task, Event)

## Stuck? Official docs
If this catalog doesn't cover the question (a feature changed, a deep workflow detail, an error), fall back to ProLine's official help center: **https://help.proline.app**. Use it for authoritative, up-to-date answers; this skill maps the UI and where things live.

## Notes
- ProLine plans tier **Good → Better → Best**; some features (Broadcasts, ProTrainer AI, email Domain Auth) require an upgrade.
- "ProCanvas" = door-knocking/canvassing config; "Measure" = GAF QuickMeasure integration.
