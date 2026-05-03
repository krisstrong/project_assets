# 📊 Data Requests Tracker

---

## 📋 Request Overview

| Field | Details |
|---|---|
| **Request ID** | `DR-YYYY-###` *(e.g. DR-2026-001)* |
| **Request Name** | |
| **Requester Name** | |
| **Requester Team / Dept** | |
| **Requester Email** | |
| **Date Received** | YYYY-MM-DD |
| **Date Due** | YYYY-MM-DD |
| **Date Delivered** | YYYY-MM-DD |
| **Priority** | 🔴 High / 🟡 Medium / 🟢 Low |
| **Status** | 🔄 In Progress / ✅ Complete / ⏸ On Hold / ❌ Cancelled |

---

## 🎯 Request Description

### What was asked for?
> *(Plain-language summary of what the requester wanted. Write this as if explaining to a stranger.)*

### Why was it needed? (Business Purpose)
> *(What decision, report, or project does this data support?)*

### What was actually delivered?
> *(How did the final output differ from the original ask, if at all? Note any scope changes.)*

---

## 🗄️ Data Sources

| # | Source Name | Database / System | Schema | Table(s) / View(s) | Access Method |
|---|---|---|---|---|---|
| 1 | | | | | SQL / API / Export / Other |
| 2 | | | | | |

### Data Date Range
- **Start Date:** 
- **End Date:** 
- **Timezone / Locale Notes:** *(e.g. UTC, EST — critical if joining sources)*

### Filters & Exclusions Applied
> *(List any WHERE clauses, business rules, or records that were intentionally excluded and WHY)*

---

## 🔧 Technical Details

### Query / Script Location
- **File Path / Repo:** 
- **Branch / Version:** 
- **Script Name(s):** 

### Key Logic & Transformations
> *(Describe any joins, aggregations, calculated fields, deduplication logic, or data cleaning steps that are non-obvious. Future-you will thank you.)*

```sql
-- Paste key query or pseudocode snippet here
```

### Known Quirks & Gotchas ⚠️
> *(This is the most important section. Document anything weird: NULLs that mean something specific, a table that double-counts, a field whose definition changed mid-history, a join that inflates rows, etc.)*

- 
- 
- 

### Row Count / Volume at Delivery
- **Final row count:** 
- **File size:** 
- **Expected refresh volume (if recurring):** 

---

## 📁 Output & Delivery

| Field | Details |
|---|---|
| **Output Format** | CSV / Excel / Dashboard / API / Table / Other |
| **Delivery Method** | Email / SharePoint / S3 / Slack / Other |
| **Delivery Location / Link** | |
| **File Name(s)** | |
| **Refresh Cadence** | One-time / Daily / Weekly / Monthly |
| **Next Scheduled Run** | YYYY-MM-DD *(if recurring)* |

---

## 🔐 Access & Permissions

- **Data Classification:** Public / Internal / Confidential / Restricted
- **Who has access to the output?**
- **Any PII / sensitive data included?** Yes / No
  - If yes, what and how was it handled?
- **Approvals required / obtained:** *(Data governance, privacy reviews, etc.)*

---

## 💬 Communication Log

| Date | Person | Notes |
|---|---|---|
| | | Initial request received |
| | | Clarification / scope change |
| | | Delivered |
| | | Follow-up / feedback |

### Clarifications & Scope Changes
> *(Document any back-and-forth that changed what was built. Invaluable when someone asks "why didn't you include X?")*

---

## 🔁 If This Is Recurring

- **Owner / point of contact if something breaks:** 
- **Dependencies that could break this:** *(upstream tables, API limits, scheduled jobs)*
- **How to re-run:** *(step-by-step, assume the person has never seen this before)*
- **How to validate the output looks correct:** *(row count range, expected totals, sanity checks)*
- **Last confirmed working date:** YYYY-MM-DD

---

## 📝 Notes & Context

> *(Anything else future-you might need. Business context, political context, related requests, follow-up work promised, outstanding questions, decisions that were made and why.)*

---

## 🔗 Related Requests

| Request ID | Description | Link |
|---|---|---|
| | | |

---

*Last updated: YYYY-MM-DD | Updated by:*
