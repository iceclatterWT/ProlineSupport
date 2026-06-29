---
type: page
title: "Boards"
url: "https://proline.app/dashboard"
nav_path: "Left sidebar → Boards"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [page, board, core]
---

# Boards

The primary working surface — a kanban of cards moving left→right through pipeline stages. Default landing view after sign-in.

## Board types (top tabs)
- **Orgs** — board of organizations/companies.
- **Projects** — board of sales/production projects (the default). See [[Project (entity)]].
- **Jobs** — board of jobs (production work orders). See [[Job (entity)]].

## Funnel filter (pill row, Projects tab)
Stage-group pills, each with a live count. Clicking one filters the columns to that group:
- **Leads** · **Appointment** · **No Pitch** · **Pitch Miss** · **Sold / Production** · **Billing**

A **Filters** control and an **All Projects / My Projects** dropdown sit to the left of the pills (also "PLACEHOLDER" + custom saved views).

## Columns (pipeline stages)
Each pill expands to its constituent stages as kanban columns. Example — *Sold / Production* group columns:
`Ready For Production` · `Install Date Given` · `Materials Ordered` · `Job Scheduled` … (scroll right for more)

Each column header shows: stage name, live count, a **gear** (stage/column settings) and an **info** icon. Full stage list: see [[Pipeline Stages]].

## Cards
Each card = one project. Shows: colored initial avatar, contact/project name, a numeric badge (days-in-stage or age), a clock icon, and the **Address** line. Click a card → [[Project Detail]].

## Page chrome
- Top bar: PROLINE logo, **global search** (“Search projects & contacts…”), notifications bell, profile avatar.
- Bottom-right: **Intercom** support messenger.
- Horizontal scrollbar under the columns (stages overflow the viewport).

## Related
[[Navigation Structure]] · [[Project Detail]] · [[Pipeline Stages]]
