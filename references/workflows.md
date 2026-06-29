---
type: page
title: "Workflows (Automation Builder)"
url: "https://proline.app/workflows/folders"
nav_path: "Main menu → Workflows"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [page, admin, automation, workflows]
---

# Workflows (Automation Builder)

The org-level automation engine where multi-step sequences are authored (distinct from the per-project [[Project Tabs (right pane)|Project → Workflows]] tab, which runs instances of these). Opens in a new tab.

## Tabs
- **Triggers** — event triggers that auto-start workflows (e.g. stage change, new lead).
- **Workflows** (default) — the library of sequence templates.
- **Active Workflows** — currently running instances across all projects.

## Library view
**Search Workflows**, **Create Folder**, **Create Workflow**. Workflows are grouped into **folders** by purpose, e.g.:
- **SPEED-TO-LEAD** (9): Website STL, Angi Leads, RQP Leads, Booking Link, Speed To Lead, Lead SMS & Email Outreach, Meta Ads STL, **Speed To Lead - [Reps]** (Active, example workflow)…
- **SALES FOLLOW-UP** (10): Other Follow-Up, Exteriors Follow-Up, **Roof Replacement Follow-Up** (Active, 58 steps, 3 active, 12 runs), Solar Follow-Up, Roof Repair Follow-Up, Commercial Roofing F/U, Contingency Follow-Up, Deposit Invoice Follow-Ups…
- …more folders below.

### Workflow card
Name · status dot (**Active** / **Inactive**) · Last updated · **Steps** count (often 35–58) · **Active now** · **Runs this week** · **Total runs** · delete / duplicate / edit icons. Editing opens the step-by-step builder (SMS, email, wait, branch steps — speed-to-lead automations live here).

## Related
[[Project Tabs (right pane)]] · [[Broadcasts]] · [[Main Menu (Admin)]] — see webhook skills for how these drive the dashboard.
