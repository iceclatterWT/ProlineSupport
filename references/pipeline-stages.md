---
type: structure
title: "Pipeline Stages"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [structure, pipeline, canonical]
---

# Pipeline Stages

Source of truth: **Company Settings → Projects → Stages** (`/company-settings/projects/stages`, "Manage Your Stages"). Stages are grouped into **pipelines** (the [[Boards]] funnel pills) and each stage maps to a reporting **status** (the dropdown used for metrics). Stages are color-coded and drag-reorderable; **+ Type to add a new pipeline**.

Reporting statuses in use: **Lead · Inspection · Open · Won · Complete · Closed · Lost · Disqualified**.

## LEADS
| Stage | Status |
|-------|--------|
| New Leads | Lead |
| 1st → 10th Attempt (10 stages) | Lead |
| Not Interested | Lost |

## APPOINTMENT
| Stage | Status |
|-------|--------|
| Booked | Inspection |
| Issued | Inspection |
| Disposition Pending | Open |
| Proposal Sent | Open |
| _(Ready For Production — linked from Sold/Production)_ | |

## NO PITCH (`NP-`)
| Stage | Status |
|-------|--------|
| NP - Unconfirmed | Lost |
| NP - Cancel | Lost |
| NP - No Show | Lost |
| NP - Cad | Lost |
| NP - No Rep Avail | Open |
| NP - Disqualified | Disqualified |

## PITCH MISS (`PM-`) — loss reasons
| Stage | Status |
|-------|--------|
| PM - Follow Up | Lead |
| PM - Price | Lost |
| PM - Spouse | Lost |
| PM - Credit Fail | Lost |
| PM - Other Company | Lost |
| PM - Misc | Lost |
| Timing | Lost |

## SOLD / PRODUCTION
| Stage | Status |
|-------|--------|
| Ready For Production | Won |
| Install Date Given | Won |
| Materials Ordered | Won |
| Job Scheduled | Won |
| Job Complete (Billing) _(linked to Billing pipeline)_ | |

## BILLING
| Stage | Status |
|-------|--------|
| Job Complete | Complete |
| Invoice Sent | Complete |
| Paid & Closed | Closed |
| Warranty Submitted | Closed |
| Cancel | Lost |

## Jobs board (separate, grouped by job type e.g. Roof Replacement)
Production scheduling stages: `Planning · Install Date Given · Crew Scheduled · Material Scheduled` (+more).

## Orgs board
Lifecycle columns: `NEW · ACTIVE · INACTIVE`. Org-type pills: Developer/General Contractor, Solar, Property Manager, Real Estate Agent, Local Business.

## Notes
- The `status` is what dashboards/metrics aggregate on — many distinct stages collapse to `Lost` or `Won`. Cross-check the pipeline-dictionary reference before changing metric logic.
- Each stage has a gear/edit pencil for rename, color, status, and attached automation.

## Related
[[Boards]] · [[Company Settings]] · [[Navigation Structure]]
