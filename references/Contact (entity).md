---
type: entity
title: "Contact"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [entity]
---

# Contact

A person (customer, lead, or stakeholder) stored in ProLine. Contacts are linked to projects and can be called, texted, or emailed directly.

## Fields
- **Name** (first + last)
- **Phone** — supports call and SMS actions
- **Email**
- **Address**

## Key facts
- A project holds up to three contact slots: Main Contact, Other Contact 1, Other Contact 2
- Global search ("Search projects & contacts") covers contacts and projects together
- Contacts are managed in Data Manager > Contacts tab

## Relationships
- Linked to [[Project (entity)]] (as Main or Other Contact)
- May be the Main Contact of an [[Org (entity)]]

## Where in UI
[[Project Detail]] · Data Manager Contacts tab
