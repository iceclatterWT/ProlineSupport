---
type: page
title: "Project Tabs (right pane)"
url: "https://proline.app/project/<id>"
nav_path: "Project Detail → right-pane tab bar"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [page, project, record]
---

# Project Tabs (right pane)

The right pane of [[Project Detail]] is a tab bar: **Activity · Workflows · Events · Files · Tasks · Measure · Quote · Order · Jobs · Billing · Budget**. Captured 2026-06-29 from project #<n>.

## Activity (default)
Chronological feed: stage moves, outbound SMS/email (rendered inline), payments. Filter dropdown (All Activity / by type) + export. Bottom action bar: Call, SMS, Email, Voice, +Add.

## Workflows
Automation sequences attached to the project.
- **Active Workflows**: name, status (e.g. *Paused*), Progress (*Step 1 of 13*), Next Step datetime.
- **Start New Workflow** button.
- **Previous Workflows**: stopped/finished runs with date (e.g. Referral Requests, Review Requests, Install Date + Pre Roofing Checklist, Speed To Lead).
These are the per-project instances of templates configured in [[Settings — Automations]].

## Events
Per-project calendar events (e.g. "Roof Replacement – All Day"). Banner: *event times use the project's location timezone*. **New Event** button. See [[Event (entity)]].

## Files
Thumbnail grid of project documents (GAF reports, photos, PDFs). Filter funnel, Back/Next pagination, **Add Content** (upload). Source for the `proline-navigation` GAF PDF download flow.

## Tasks
Per-project to-dos. **View Completed Tasks** toggle, **New Task** button. See [[Task (entity)]].

## Measure
GAF QuickMeasure reports. Each row: Report #, age, status (*Complete*). **New Report** (+GAF integration button) orders a measurement. Feeds the `gaf-pdf-parsing` skill.

## Quote
Sub-tabs **Quotes** / **Estimates (Beta)**. Quote rows with status badge (*Signed* / *Approved* + date) and edit / duplicate / delete / open icons. **New Quote** button. See [[Quote (entity)]].

## Order
Material/supplier orders. Row: name (*Material Order*), status (*Pending (Sent on …)*) + edit / delete / open. **New Order**. See [[Order (entity)]]. Drives the OrderAutomator flow.

## Jobs
Production work orders spawned from the project. **New Job** button. Appear on the [[Boards]] Jobs board. See [[Job (entity)]].

## Billing
Sub-tabs **Invoices** / **Payments**. **Billing Summary**: Contract Total, Total Invoiced, Uninvoiced Balance, Payments Received, Outstanding Balance. **Running Balance Invoices** + **Standalone Invoices** lists (Deposit, Invoice…) with paid badges + icons. **New Invoice** button. See [[Invoice (entity)]], [[Payment (entity)]].

## Budget
**Project Analysis** P&L: Contract Value, Revenue, Costs (% badge), Commission, Service Tax, Gross Profit, Gross Margin %. **Cost Line Items** table: Name / Amount / Type (Misc, Material, Labor), editable. **Add Cost** + export.

## Related
[[Project Detail]] · [[Boards]] · [[Settings — Automations]]
