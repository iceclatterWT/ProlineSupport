---
type: page
title: "Company Settings — Events, Measurements, Price List, Templates, Merchant"
url: "https://proline.app/company-settings/*"
nav_path: "Company Settings → (multiple sections)"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [page, admin, settings, billing, templates]
---

# Company Settings — Events · Measurements · Price List · Templates · Merchant

## Events (`/events`)
- **Event Title** format radio: Event Name / **Project name** (default) / Contact name / Street Number and Name.
- **Calendars** (own availability per team member, events can overlap): **Sales · Production · Service** (+ Add Calendar).
- **Event Types**: **Repair / Call Back · Roofing Estimate** (★ default) **· Roof Replacement · Misc Production Task** (+ Add). Each has **event triggers** that auto-start [[Workflows (Automation Builder)|workflows]] and move projects to new stages — star/edit/triggers/delete icons.

## Measurements (`/measurements`)
"Control the measurement fields and sub-calculations available in measurement reports." Two expandable groups: **Measurement Report Fields**, **Measurement Sub Calculations** (drives GAF/QuickMeasure report parsing).

## Price List (`/price-list`)
Per-location priced-items catalog ("Location: Company Defaults" selector) — items added to quotes/quote templates. Search by Name, Filter by Type, Filter by Template, import/export, **Add Price**. Supplier sub-tabs: **Unlinked · ABC Supply · QXO**. Columns: Item Name, **Margin** (Yes/No), **Type** (Material/Labor/Misc), **Cost**, **Unit of Measure** (RL/SQ/BDL/EA/LFT/BN). ~10 pages of GAF + labor items. Also **Cost Categories** and **Tools & Utilities** groups; **View Deleted Prices**.

## Quote Templates (`/quotes`)
Per-location. 10 templates: GAF Timbersteel Roof Replacement, New Project Sheet, GAF Timberline HDZ Roof Replacement, Internal Production Q, UHDZ Roof Replacement, Change Order, Certificate of Completion, 60mil EPDM Roof System, Gutter Replacement, Chimney Reflash (Roof Repair). **+ Add** / **Add From Library**.

## Order Templates (`/orders`)
Per-location: **Material Order**, **Work Order**. + Add Order Template.

## Invoice Templates + Merchant (`/billing`)
- **Invoice Templates**: Deposit, Balance, Other (+ Add).
- **Merchant Settings**: Merchant Account **Approved** (process payments online via ProLine). Google My Business profile link. **Fees** — Cards: 3.2% + $0.25 (refunds $0.25, disputes $25); ACH/eCheck: 0.5% up to $50 (refunds $0.25, returns/bounces $10, disputes $25).
- **Merchant Reports**: **Payments / Chargebacks / Deposits** tabs — live table (Created, Status, Amount, Customer, card brand+last4, Expected date). Export + refresh.

## Related
[[Company Settings]] · [[Project Tabs (right pane)]] · [[Integrations]]
