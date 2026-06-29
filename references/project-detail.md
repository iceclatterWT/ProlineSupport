---
type: page
title: "Project Detail"
url: "https://proline.app/project/<id>"
nav_path: "Boards → click any project card"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [page, project, core, record]
---

# Project Detail

Full-screen overlay opened by clicking a project card. The single most important screen — every project's record. Two panes.

## Left pane — project fields
- **Project Number** (e.g. <n>), **Project Portal URL** (`proline.app/project/<id>`, copy button), **Project Name**.
- **Location** / **Area** (territory).
- **Pipeline** + **Stage** (e.g. Billing → Paid & Closed) — the live kanban position.
- **Roles**: Assignee, Inside Sales, Production, Accounting (each a user chip).
- **Organization** (linked [[Org (entity)]], optional).
- **Contacts**: Main Contact + Other Contact 1/2, each with inline **call** and **SMS** icons. See [[Contact (entity)]].
- **Classification**: Category (Residential/Commercial), Type (Retail/Insurance…), Services (Roof Replacement…, +Add), Tags (+Add).
- **Address**: Address 1/2, City, State, Zip (edit pencil + map pin).
- **Insurance block**: Carrier, Policy Number, Claim Number, Deductible.
- **Notes** (free text).
- **ProLine ID** (internal record id).

## Right pane — tabbed workspace
Tabs: **Activity · Workflows · Events · Files · Tasks · Measure · Quote · Order · Jobs · Billing · Budget** — all documented in [[Project Tabs (right pane)]].

**Activity** (default): chronological feed of stage moves ("Project was moved from X to Y"), outbound SMS/email (rendered inline), payments ("$X,XXX card payment… invoice complete"). Filter dropdown (**All Activity** / by type) + export/download.

## Action bar (bottom-right of right pane)
Round buttons: **Call**, **SMS**, **Email**, **Voice/record**, **+ (add activity/note)**.

## Related
[[Boards]] · [[Pipeline Stages]] · [[Project (entity)]] · [[Contact (entity)]]
