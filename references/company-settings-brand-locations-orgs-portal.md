---
type: page
title: "Company Settings — Brand, Locations, Services, Orgs, Portal, Reviews"
url: "https://proline.app/company-settings/*"
nav_path: "Company Settings → (multiple sections)"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [page, admin, settings]
---

# Company Settings — Brand · Reviews · Locations · Jobs & Services · Organizations · Portal

## Brand (`/brand`)
Logo (upload + Download), **Company Name**, **Legal Business Name**. Save/Cancel.

## Reviews (`/reviews`)
**Review Generation** — "Use Review Landing Page" toggle. When on, ProLine inserts the `{{company_review_url}}` variable (review landing page) instead of the raw Review Request URL, appending an `?id=` tracking param on click.

## Locations (`/locations`)
Per-location cards (one marked **Default**). Fields: Location Name, Default toggle; **Office Address** (Line 1/2, City, State, Postal, Country, **Time Zone**); "Use Different Billing Address on Invoices" toggle; **Service Tax** + **Vendor Taxes** selectors; **Review Settings** (Review Landing Page URL `proline.app/review/<id>`, Review Request URL — a LeadConnector/GHL link). **Add Location**. (Office address and timezone are configured per location.)

## Jobs & Services (`/services`)
**Project Services** — selectable on the project detail page; used for analytics + workflow routing. Drag-ordered, expandable rows: **Roof Replacement, Roof Repair, Siding, Gutters**. **+ Add Service**.

## Organizations (`/organization`)
**Manage Your Organization** — Org Types + Org Stages builder (same kanban-config pattern as [[Pipeline Stages]]). Types: **Local Business, Real Estate Agent, Developer / General Contractor, Property Manager, Solar**, each with **NEW · ACTIVE · INACTIVE** stages. **+ Type to add new Org Type**.

## Portal (`/portal`)
**Project Portal Settings** (the `proline.app/project/<id>` customer portal).
- **"Refer Us" Settings**: Referral Description/Reward (text), **Assign New Lead To** (Referrer's Assignee), **Project Stage** (Default Stage), **Contact Lead Source (Referral Only)** (lead-source dropdown for referral-portal submissions).
- **Custom Portal Pages**: New Page 1/2/3 (drag-ordered, expandable) + **Add Portal Page** — customizable pages to share info / collect customer data.

## Related
[[Company Settings]] · [[Company Settings — Contacts]] · [[Pipeline Stages]]
