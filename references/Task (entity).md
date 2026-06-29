---
type: entity
title: "Task"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [entity]
---

# Task

A to-do item that can exist globally or be scoped to a [[Project (entity)]], with an optional assignee and due date.

## Key facts
- Fields: title, assignee, due date, linked project (optional)
- Supports @mention notifications to alert team members
- Toggle to show/hide completed tasks
- Tasks without a project appear in the global Tasks app only

## Relationships
- Optionally belongs to [[Project (entity)]]
- Assigned to a team member (user)

## Where in UI
[[Nav Apps — Tasks, Events, Messages, Calls]] (global Tasks view) · [[Project Tabs (right pane)]] (Tasks tab)
