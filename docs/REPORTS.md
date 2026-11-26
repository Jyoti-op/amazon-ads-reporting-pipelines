# Reports & schedules

[← Back to README](../README.md)

All times UTC. All figures below are **illustrative examples**, not client data.

---

## Pipeline 1: Client Performance Reports

Product-level reports: SP and SD advertised product, business report, orders, FBA inventory and inventory health.

### Daily

| Time | Job | Source | Output |
|---|---|---|---|
| 06:00 | Sync account sheets | Google Sheets | Working account list |
| 08:00 | Sponsored Display report (D-1) | Ads API | CSV per account |
| 08:21 | Sponsored Products report (D-1) | Ads API | CSV per account |
| 09:15 | FBA inventory | SP-API | CSV per account |
| 09:15 | Orders | SP-API | CSV per account |
| 09:25 | Inventory health | SP-API | CSV per account |
| — | Business report (sales & traffic) | SP-API | CSV per account |
| 11:10 | Collate | all of the above | `<account>_daily_report.xlsx` |
| 11:30 | Email | report + recipient sheet | one email per client |
| 11:35 | Image | report | PNG posted to the client's WhatsApp group |

### Weekly

| Step | What happens |
|---|---|
| Fetch | Last 7 days of SP and SD advertised-product reports per account (parallel, 15 workers) |
| Fetch | Business report (sales & traffic) and orders report for the same 7 days |
| Fetch | FBA inventory and inventory health, with retry rounds (5 × 30 min) |
| Collate | SP + SD + business report + orders + FBA + inventory health merged by ASIN |
| Write | Append to the client's workbook; replace the week if it already exists |
| Render | Category table → PNG, sorted by ad spend, TOTAL row on top |
| Deliver | Email with workbook · images to client WhatsApp group and internal team chat |

#### Weekly workbook layout

**Sheet `ASIN`** (one row per ASIN per week, full history):

| ASIN | Category | Impressions | Clicks | Ad Spend | Ad Sales | Ad Units | Sessions | Revenue | Total Units | Stocks | Inventory90+ | ACOS | TACOS | CTR | CPC | Conv. Rate | Start Date | End Date | Week No. |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B0XXXXXX01 | Kitchen | 48,210 | 612 | 410.20 | 1,980.00 | 66 | 3,120 | 5,420.00 | 181 | 340 | 25 | 20.7 | 7.6 | 1.27 | 0.67 | 5.8 | 2026-11-16 | 2026-11-22 | 47 |

**Sheet `Latest`**: the same columns, current week only.

**Sheet `Category`**: totals per category with ratios recalculated from the sums.

| Category | Impressions | Clicks | Ad Spend | Ad Sales | Revenue | ACOS | TACOS | CTR | CPC |
|---|---|---|---|---|---|---|---|---|---|
| **TOTAL** | 182,400 | 2,310 | 1,540.80 | 6,920.00 | 21,300.00 | 22.3 | 7.2 | 1.27 | 0.67 |
| Kitchen | 96,100 | 1,240 | 820.10 | 3,860.00 | 11,200.00 | 21.2 | 7.3 | 1.29 | 0.66 |
| Home Decor | 86,300 | 1,070 | 720.70 | 3,060.00 | 10,100.00 | 23.6 | 7.1 | 1.24 | 0.67 |

## Pipeline 2: MIS management report

Campaign-level reports: SP, SB and SD campaign reports, plus orders.

### Daily

| Time | Job | Output |
|---|---|---|
| 02:00 | SP campaign report (D-2) | CSV per account |
| 02:25 | SB campaign report (D-2) | CSV per account |
| 03:00 | SD campaign report (D-2) | CSV per account |
| 08:30 | All-orders report (SP-API) | CSV per account, dated folder |
| 08:40 | Merge SP + SB + SD | one combined file per account + marketplace (requires all three) |
| 09:30 | Rename + validate | account → vendor names from mapping sheet; missing accounts emailed to the team |
| 09:50 | Join campaigns + orders | per-vendor MIS table |
| 10:05 | Write workbook | 10 metrics into the month's workbook at the vendor/day row |

**Why D-2:** Amazon keeps attributing conversions to ad clicks for days afterwards, so the management report uses data from two days ago, when numbers have mostly settled.

**Multi-currency:** every file carries its currency (USD, INR, GBP, CAD, AED, AUD, EUR, MXN), which is how vendors selling in several marketplaces are split correctly.
