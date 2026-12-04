# Build 1 notes

## Session 1 findings
- Seat types offered: View-Only, Core (2 left), Developer,
  Revenue Enterprise, Sales Enterprise (unlimited), Service Enterprise
- Rep A = Jane Doe, Rep B = Ben Doe: Sales Enterprise Seat, Sales rep permissions
- Result: built-in rotation is available for session 3

## Properties (Contact object)

| Label | Internal name | Type | Options |
|---|---|---|---|
| Number of venues | number_of_venues | Number | |
| Segment | segment | Dropdown select | Single, Multi-site, Group |
| Routing reason | routing_reason | Single-line text | |
| SLA breached | sla_breached | Single checkbox | |
| Lead country | lead_country | Dropdown select | Australia, New Zealand, United Kingdom, United States, Other |
| Lead Status (default) | hs_lead_status | Radio select | Added: Needs review, Referred to partner, Self-serve |

## Session 1 test result
- Form: Fernhill demo request, 7 fields, Number of venues optional
- Company name field uses the Company object property (internal name: name)
- Test lead created 1 contact, associated to company Harbour Lane Cafe
- Default on submission: Lifecycle stage = Lead, Lead status = New
- Country/Region default property is free text, so Lead country (dropdown) replaces it