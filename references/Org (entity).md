---
type: entity
title: "Org"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [entity]
---

# Org

An organization or company that can be associated with one or more projects. Used for B2B relationships.

## Key facts
- **Lifecycle** — NEW / ACTIVE / INACTIVE
- **Types** — Developer/General Contractor, Solar, Property Manager, Real Estate Agent, Local Business
- Has a designated Main Contact (a [[Contact (entity)]])
- Optionally linked to Projects; not every project requires an org

## Relationships
- Has one Main Contact → [[Contact (entity)]]
- Optionally linked to one or many [[Project (entity)]] records

## Where in UI
[[Boards]] (Orgs tab)
