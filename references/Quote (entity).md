---
type: entity
title: "Quote"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [entity]
---

# Quote

A customer-facing proposal or estimate attached to a [[Project (entity)]]. A signed/approved quote converts a lead into a sold job.

## Key facts
- **Sub-types** — Quotes and Estimates (Beta)
- **Status** — Signed (+ date) / Approved (+ date)
- **Actions** — Edit, Duplicate, Delete, Open (customer-facing view)
- Built from the project's price list
- Multiple quotes can exist per project (revisions, alternates)

## Relationships
- Belongs to [[Project (entity)]]
- Approval/signing drives pipeline stage advancement
- Approved total feeds [[Invoice (entity)]] contract total

## Where in UI
[[Project Tabs (right pane)]] (Quote tab)
