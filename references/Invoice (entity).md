---
type: entity
title: "Invoice"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [entity]
---

# Invoice

A billing document sent to the customer for amounts owed on a [[Project (entity)]].

## Key facts
- **Types** — Running Balance invoices (Deposit, Invoice) and Standalone invoices
- **Status** — Paid (+ date)
- The Billing Summary panel tracks:
  - Contract Total
  - Total Invoiced
  - Uninvoiced Balance
  - Payments Received
  - Outstanding Balance

## Relationships
- Belongs to [[Project (entity)]]
- Derived from approved [[Quote (entity)]] (contract total)
- Settled by [[Payment (entity)]] records

## Where in UI
[[Project Tabs (right pane)]] (Billing tab)
