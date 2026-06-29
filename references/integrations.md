---
type: page
title: "Integrations"
url: "https://proline.app/integrations"
nav_path: "Main menu → Integrations"
status: documented
created: 2026-06-29
updated: 2026-06-29
tags: [page, admin, integrations]
---

# Integrations

Two columns: per-user connections (left) and org-wide integrations (right). A green check on a card = connected.

## Left — per-user (My Integrations)
- **Email & Calendar**: *Sign in with Google* / *Other Provider*. Governed by Google API Services User Data Policy (Limited Use).
- **Connected Calendars**: three slots — **Production**, **Sales**, **Service**. Each: a "No Connected Calendar" dropdown + checkboxes *Create External Events For ProLine Events* and *Sync External Events to ProLine Calendar*. One external calendar per ProLine calendar.

## Right — org integrations (Company Integrations)
| Integration | Purpose | Connected |
|-------------|---------|-----------|
| **CompanyCam** | Create projects & share photos | ✅ |
| RoofQuote PRO | Import & sync contact data | |
| EagleView | Automate order placement (measurements) | |
| DOPE 360 | Trigger direct-mail automations | |
| SendJim | Trigger direct-mail automations | |
| Angi | Create contacts & start workflows | |
| Quickbooks | Sync accounting data realtime | |
| **Web Leads** | Create contacts & start workflows | ✅ |
| **Web Forms** | Collect leads through forms | ✅ |
| **QuickMeasure** (GAF) | Automate order placement (measurements) | ✅ |
| Hover | Import Hover projects to ProLine | |
| RoofScope | Automate order placement | |
| RidgeQuote | Automate order placement | |
| Measurement | Import CSV measurements | |
| Backup | Automated data backup | |
| Directorii | Collect leads | |
| **ABC Supply** | Sync prices & create orders | ✅ |
| **QXO** | Sync prices & create orders | ✅ |
| **ProLine API** | Authenticate API calls & Zapier | (key mgmt) |

**Connected today**: CompanyCam, Web Leads, Web Forms, QuickMeasure(GAF), ABC Supply, QXO. The **ProLine API** card is where Partner API keys / Zapier auth live (ties to the `proline-api` skill). QuickMeasure feeds [[Project Tabs (right pane)|Measure]] + `gaf-pdf-parsing`. ABC Supply/QXO back the material **Order** flow.

## Related
[[Main Menu (Admin)]] · [[Project Tabs (right pane)]]
