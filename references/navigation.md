---
type: structure
title: "Navigation Structure"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [structure, navigation, sitemap]
---

# Navigation Structure

The full ProLine UI skeleton. Three entry surfaces: the **left sidebar** (apps), the **top bar** (search/notifications/profile), and the **top-left hamburger** (admin menu).

## Left sidebar (app nav)
- **Dashboard** → [[Dashboard]] (analytics: Overview, Usage, Leaderboard, Marketing, Sales, Production, Cash Flow, Billing, Profitability, Activity, Map)
- **Boards** → [[Boards]] (kanban; tabs Orgs / Projects / Jobs; funnel pills → [[Pipeline Stages]])
- **Tasks** → [[Nav Apps — Tasks, Events, Messages, Calls|Tasks]]
- **Events** → [[Nav Apps — Tasks, Events, Messages, Calls|Events calendar]]
- **Messages** → [[Nav Apps — Tasks, Events, Messages, Calls|Messages]] (SMS / Chat)
- **Calls** → [[Nav Apps — Tasks, Events, Messages, Calls|Calls]] (Calls / Voicemails)
- **+ (Create)** → quick-create: Project, Organization, Contact, Event, Task, Message, Call

Clicking a board card opens [[Project Detail]] (overlay) with the [[Project Tabs (right pane)]] workspace.

## Top bar
- **Global search** — "Search projects & contacts…"
- **Notifications** (bell) — @mentions, task & due-today alerts, Mark All As Read
- **Profile avatar** — team header (org name) + member list w/ roles & phones, Refresh App, Log Out, Privacy/Terms

## Hamburger → Admin menu → [[Main Menu (Admin)]]
Data Manager · Workflows · Broadcasts · Integrations · Contractor Hub (Beta) · ProTrainer AI (Beta) · Guides & Support · Product Updates · Submit an Idea · ProCanvas · Manage Team · Plan & Billing · Account Settings · Company Settings

## URL map (key routes)
| Route | Screen |
|-------|--------|
| `/dashboard` | Boards (kanban) **and** Dashboard analytics (same route, different render) |
| `/project/<id>` | Project portal / detail |
| `/data-manager/projects` | [[Data Manager]] (also /orgs, /files, /contacts, /jobs, /activities) |
| `/workflows/folders` | [[Workflows (Automation Builder)]] |
| `/broadcast/broadcasts` | Broadcasts (gated) |
| `/integrations` | [[Integrations]] |
| `/contractor-hub` | Contractor Hub |
| `/pro-trainer` | ProTrainer AI |
| `/manage-team` | [[Manage Team]] |
| `/billing` | Plan & Billing |
| `/account-settings/profile` | Account Settings |
| `/company-settings` (→ `/company-settings/projects/stages` …) | [[Company Settings]] |

## Related
[[ProLine Overview]] · [[Coverage Checklist]]
