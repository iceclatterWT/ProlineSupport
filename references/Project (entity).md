---
type: entity
title: "Project"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [entity]
---

# Project

The central record in ProLine — one per sales/production engagement, moving through pipelines from lead to billing.

## Fields
- **Project Number** — auto-assigned identifier
- **Project Portal URL** — `proline.app/project/<id>`
- **Project Name**, Location/Area
- **Pipeline + Stage** — Leads → Appointment → Sold/Production → Billing (also: No Pitch, Pitch Miss)
- **Roles** — Assignee, Inside Sales, Production, Accounting
- **Organization** — optional link to [[Org (entity)]]
- **Main Contact**, Other Contact 1, Other Contact 2 — links to [[Contact (entity)]]
- **Category** — Residential / Commercial
- **Type** — Retail / Insurance
- **Services** — e.g. Roof Replacement
- **Tags**, Address, Notes, ProLine ID
- **Insurance block** — Carrier, Policy Number, Claim Number, Deductible

## Relationships
- Has many [[Quote (entity)]], [[Order (entity)]], [[Invoice (entity)]], [[Payment (entity)]]
- Has many [[Job (entity)]], [[Task (entity)]], [[Event (entity)]]
- Belongs to [[Org (entity)]] (optional)
- Linked to [[Contact (entity)]] (Main + Others)

## Tabs
Activity · Workflows · Events · Files · Tasks · Measure · Quote · Order · Jobs · Billing · Budget

## Where in UI
[[Project Detail]] · [[Project Tabs (right pane)]] · [[Boards]]
