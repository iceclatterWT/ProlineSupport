---
type: page
title: "Company Settings — Hours, Automation, Phone, Tasks, Snippets, Emails, Features, Canvassing"
url: "https://proline.app/company-settings/*"
nav_path: "Company Settings → (multiple sections)"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [page, admin, settings, automation, phone]
---

# Company Settings — Hours · Automation · Phone · Tasks · Comms · Features

## Working Hours (`/working-hours`)
Company Working Hours: Start 9 AM, End 8 PM; Off on Saturday (no), Off on Sunday (yes). **Outside Hours Behavior**: "Do Calls Outside Working Hours" toggle.

## Automation Rules (`/automation`)
**Automation Hours & Rules** — restrict "optimal time" / "starts immediately" steps + broadcasts to allowed windows: Don't Send Before **8 AM**, Don't Send After **10 PM**, Don't Send on Major US Holidays (✓), Canadian Holidays / Saturday / Sunday (off).

## Phone (`/phone`)
- **Phone Settings**: Completed Call Note Prompt ✓, Record Outgoing ✓, Record Incoming ✓, Record Alert for Incoming ("This call may be recorded" announcement) ☐.
- **Phone Number Registrations**: **Phone Carrier Registration** (A2P/10DLC compliance — approved) + **Free Caller Registry** (optional anti-spam-label).
- **AI Call Analysis** (Beta, Better/Best plans): editable **Call Scoring Prompt** (1–10 QA rubric) + **Call Summary Prompt** (used on the [[Nav Apps — Tasks, Events, Messages, Calls|Calls]] recordings).

## Tasks (`/tasks`)
**Mention Tasks**: "Create a single task when multiple users are mentioned" toggle. **Task Templates** (New Task, +Add).

## Snippets (`/snippets`)
Reusable text snippets for messaging, emails, and workflows. **+ Add Snippet**.

## Emails (`/email/*`)
- **Email Settings** (`/email/email-settings`): BCC Address; **2 Way Sync** (Beta — pulls in externally-sent emails + replies); **Signature** template with `{{user_fname}} {{company_name}} {{company_address1}} … {{email_unsubscribe}}` variables.
- **Domain Authentication** (`/email/domain-authentication`): SPF/DKIM domain setup for broadcasts — _gated, upgrade required_.
- **Manage Senders** (`/email/manage-senders`): sender identities for broadcasts — _gated, upgrade required_.

## New Features (`/new-features`)
Feature opt-ins: **Workflows** (Activate), **AI On Workflows** (Beta — AI message remix/reschedule in step editor, consumes ProCredits; currently enabled), **Subscriptions** (Beta — recurring/maintenance billing + auto scheduling), **Invoice Line Items** (enabled — custom invoices from price list, access gated via Permission Profile Billing Access).

## ProCanvas / Canvassing (`/canvassing`)
Door-knocking config: **Default Outcomes** (Interested, No Answer, Callback, Not Interested — color-coded pins, +Add) and **Rejection Reasons** (No Damage, Too Much Money, No Soliciting, Other, +Add).

## Other (`/other`)
"Other Settings" — currently empty.

## Related
[[Company Settings]] · [[Workflows (Automation Builder)]] · [[Nav Apps — Tasks, Events, Messages, Calls]]
