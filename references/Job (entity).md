---
type: entity
title: "Job"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [entity]
---

# Job

A production work order spawned from a [[Project (entity)]], representing the physical installation or service being performed.

## Key facts
- Grouped on the Jobs board by job type (e.g. Roof Replacement)
- One project can have multiple jobs (e.g. roof + gutters)
- Carries its own production stage progression

## Production stages
Planning → Install Date Given → Crew Scheduled → Material Scheduled

## Relationships
- Belongs to [[Project (entity)]]
- May be linked to [[Order (entity)]] (materials)
- Associated [[Task (entity)]] and [[Event (entity)]] records

## Where in UI
[[Boards]] (Jobs tab) · [[Project Tabs (right pane)]] (Jobs tab)
