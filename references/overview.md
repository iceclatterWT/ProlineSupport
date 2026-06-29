---
type: meta
title: "ProLine Overview"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [overview]
---

# ProLine Overview

**ProLine** (proline.app) is the Bubble.io-based roofing CRM that runs the company's sales→production→billing pipeline. This vault is a complete catalog of its UI as of 2026-06-29 (plan: **Good**, $497/mo).

## What it does
A single record — the **[[Project (entity)|Project]]** — moves through pipelines on the **[[Boards]]** kanban: **Leads → Appointment → Sold/Production → Billing**, with **No Pitch** and **Pitch Miss** as off-ramps. Each stage maps to a reporting **status** (Lead/Inspection/Open/Won/Complete/Closed/Lost/Disqualified) — see [[Pipeline Stages]].

## The four surfaces
1. **Boards** — kanban of Orgs / Projects / Jobs.
2. **[[Project Detail]]** — the record: left = fields, right = an 11-tab workspace ([[Project Tabs (right pane)]]: Activity, Workflows, Events, Files, Tasks, Measure, Quote, Order, Jobs, Billing, Budget).
3. **App nav** — [[Dashboard]] (11 analytics reports), Tasks, Events, Messages (SMS/Chat), Calls.
4. **Admin** ([[Main Menu (Admin)]]) — [[Data Manager]] (bulk/CSV), [[Workflows (Automation Builder)]] (automation), [[Integrations]] (GAF, CompanyCam, ABC Supply, QXO, ProLine API…), [[Manage Team]] (RBAC), [[Company Settings]] (pipelines, templates, price list), Plan & Billing.

## How it connects to the dashboard stack
- **Webhooks** fire on stage changes & quote/payment events → the company dashboard.
- **Partner API** mirrors the Data Manager / records.
- **GAF QuickMeasure** integration feeds the Measure tab.
- **Speed-to-lead automations** live in Workflows (e.g. `Speed To Lead - [Reps]`).
- **Material orders** route through ABC Supply / QXO integrations (OrderAutomator).

## Entry points
[[Navigation Structure]] · [[Pipeline Stages]] · [[index|Master Catalog]] · [[Coverage Checklist]]
