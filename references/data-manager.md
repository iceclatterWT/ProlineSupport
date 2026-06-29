---
type: page
title: "Data Manager"
url: "https://proline.app/data-manager/projects"
nav_path: "Main menu (hamburger) → Data Manager"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [page, admin, data, bulk]
---

# Data Manager

Bulk data console — flat, filterable, exportable lists of every record type. Opens in a new tab. Entity tabs across the top:
**Projects · Orgs · Files · Contacts · Jobs · Activities · Bulk Actions**

## Projects view (`/data-manager/projects`)
Header counter: "Displaying <N> projects." A-Z list with per-row quick-action icons (open / workflow / duplicate).

**Filter bar**: Stages, Started Stage Before, Started Stage After, Past Stage, Location, Status, Tags, Lead Source, Sort Direction (A-Z), Zip Codes, Assignee, Inside Sales, Accounting, Production.

**Bulk actions**: **Bulk Edit Projects**, **Bulk Delete Projects**, **Export CSV**, **Import CSV**.

## Other entity tabs
Each is the same list-manager pattern scoped to that entity (Orgs, Files, Contacts, Jobs, Activities) with entity-appropriate filters and CSV import/export. **Bulk Actions** is a dedicated tab for batch operations across records.

## Why it matters
This is the canonical place for bulk edits, CSV import/export, and deep filtering — the UI counterpart to the ProLine Partner API (`proline-api` skill). Use it to reconcile data the dashboard reads.

## Related
[[Navigation Structure]] · [[Project (entity)]] · [[Main Menu (Admin)]]
