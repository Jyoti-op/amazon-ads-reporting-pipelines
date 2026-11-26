# Amazon Ads Reporting Pipelines: Client Reports & MIS

**Automated performance reporting for 100+ Amazon seller accounts across 8 marketplaces**: data pulled from the Amazon Advertising API and Selling Partner API every day, combined into client-ready reports, and delivered by email, Google Drive and WhatsApp with no manual work.

> **Showcase repository.** I designed, built and operated these pipelines as a data engineer at an Amazon ads agency. The source code belongs to my employer, so this repository contains documentation only: no code, credentials, client names or client data. Walkthroughs available on request.

---

## At a glance

| | |
|---|---|
| **Scale** | 100+ seller accounts · 8 marketplaces (US, CA, MX, UK, AE, SA, IN, AU) |
| **Pipelines** | 2 separate pipelines: **Client Performance Reports** (daily + weekly) and **MIS management report** (daily) |
| **Jobs** | ~20 scheduled jobs running unattended on a Linux server |
| **Sources** | Amazon Ads API v3 (SP, SB, SD) · Selling Partner API (orders, business report, FBA inventory, inventory health) |
| **Outputs** | Per-client Excel reports and report images · monthly management workbook |
| **Delivery** | Email (SMTP) · Google Drive · WhatsApp groups |
| **Stack** | Python, pandas, numpy, requests, concurrent.futures, Google Drive / Sheets API, Pillow, cron |

---

## Two different pipelines

They share credentials and account sheets, but they answer different questions, use **different Amazon reports** and serve different audiences, so they run as separate pipelines.

| | **Client Performance Reports** | **MIS Management Report** |
|---|---|---|
| **Question it answers** | How is each product (ASIN) and category performing for this client? | How much did each vendor spend and sell today, across all marketplaces? |
| **Audience** | Clients + account managers | Management |
| **Cadence** | Daily (yesterday) and weekly (last 7 days) | Daily (D-2) |
| **Grain** | Client · ASIN · day / week, rolled up to category | Vendor · marketplace · day |
| **Output** | Per-client Excel (ASIN · Latest · Category) + report images | One month-wide MIS workbook for all vendors |
| **Delivery** | Email + WhatsApp group per client | Shared management workbook |

### Which Amazon reports each one uses

| Amazon report | API | Weekly client report | Daily client report | MIS |
|---|---|:---:|:---:|:---:|
| Sponsored Products **advertised product** report | Ads API | ✅ | ✅ | |
| Sponsored Display **advertised product** report | Ads API | ✅ | ✅ | |
| **Business report** (sales & traffic by ASIN) | SP-API | ✅ | | |
| **Orders** report | SP-API | | ✅ | ✅ |
| **FBA inventory** report | SP-API | ✅ | ✅ | |
| **Inventory health** report | SP-API | ✅ | ✅ | |
| Sponsored Products **campaign** report | Ads API | | | ✅ |
| Sponsored Brands **campaign** report | Ads API | | | ✅ |
| Sponsored Display **campaign** report | Ads API | | | ✅ |

In short:
- **Weekly client report:** product reports (SP + SD advertised product), the **business report** (sessions, revenue, units) and the **inventory reports** (FBA inventory + inventory health).
- **Daily client report:** the same product and inventory reports, but revenue and units come from the **orders report** instead of the business report.
- **MIS:** campaign-level (SP, SB and SD campaign reports) plus orders.

Google Sheets act as the **control plane** for both: adding a client, changing recipients or renaming a vendor is a sheet edit, never a code change.

---

## Pipeline 1: Client Performance Reports (daily + weekly)

The same report layout and metric definitions run on two cadences. The weekly report takes sales and traffic from the business report; the daily report takes sales from the orders report.

```mermaid
flowchart LR
    subgraph SRC["Amazon reports (product level)"]
        SP["SP advertised product"]
        SD["SD advertised product"]
        BR["Business report<br/>(weekly)"]
        OR["Orders<br/>(daily)"]
        FBA["FBA inventory"]
        IH["Inventory health"]
    end
    F["Fetchers<br/>parallel · rate-limited · retry rounds"]
    C["Collate by ASIN<br/>+ category mapping"]
    M["Metrics<br/>ACOS · TACOS · CTR · CPC · CVR · inventory age"]
    X["Client workbook<br/>ASIN · Latest · Category"]
    I["Report images"]
    E["Email to client"]
    W["Client WhatsApp group"]

    SP & SD & BR & OR & FBA & IH --> F --> C --> M --> X
    X --> E
    X --> I --> W
```

**Daily** (yesterday, every morning):

```
06:00  sync account sheets
08:00  Sponsored Display advertised product report   ─┐
08:21  Sponsored Products advertised product report   │
09:15  FBA inventory report                           ├─▶ Drive "Daily Data" folder
09:15  orders report                                  │
09:25  inventory health report                       ─┘
11:10  collate → <account>_daily_report.xlsx
11:30  email each client its report
11:35  render summary image → post to the client's WhatsApp group
```

**Weekly** (last 7 days, every week):

- **Product reports** (SP + SD advertised product), **business report** and **inventory reports** (FBA inventory + inventory health) for the 7-day window, merged into **one row per ASIN**
- Three sheets per client: **ASIN** (full history), **Latest** (this week), **Category** (rolled up by product category)
- **Week-aware updates:** re-running a week replaces it instead of adding a duplicate
- Category tables rendered as images, sorted by ad spend, with a TOTAL row, sent to client WhatsApp groups and internal team chats

---

## Pipeline 2: MIS management report (daily)

A campaign-level view of every vendor and currency, written into one month-wide workbook.

```mermaid
flowchart LR
    subgraph SRC["Amazon reports (campaign level)"]
        SPC["SP campaign"]
        SBC["SB campaign"]
        SDC["SD campaign"]
        ORD["Orders"]
    end
    CMB["Merge SP + SB + SD<br/>per account (all 3 required)"]
    REN["Map account → vendor<br/>flag missing accounts"]
    J["Join campaigns + orders<br/>per vendor · currency"]
    WB["MIS workbook<br/>10 metrics · vendor × day"]

    SPC & SBC & SDC --> CMB --> REN --> J --> WB
    ORD --> REN
```

```
02:00–03:00  SP / SB / SD campaign reports (D-2, so Amazon data has settled)
08:30        all-orders report (SP-API)
08:40        merge SP + SB + SD per account
09:30        map raw account names → vendor names, email the team a list of missing accounts
09:50        join campaigns + orders per vendor
10:05        write 10 metrics into the month's workbook at the right vendor/day row
```

Full schedules and report layouts: [docs/REPORTS.md](docs/REPORTS.md)

---

## Metrics computed

| Metric | Formula |
|---|---|
| **Ad spend** | SP spend + SD cost |
| **Ad sales / ad units** | SP 7-day sales + SD sales (units likewise) |
| **ACOS** | ad spend ÷ ad sales × 100 |
| **TACOS** | ad spend ÷ total revenue × 100 (MIS: includes promotion discounts) |
| **CTR** | clicks ÷ impressions × 100 |
| **CPC** | ad spend ÷ clicks |
| **Conversion rate** | total units ÷ sessions × 100 |
| **Inventory 90+ / 180+** | units aged over 90 / 180 days, from inventory health |
| **Stock / reserved** | FBA warehouse and reserved quantities |

Every ratio uses safe division (zero when the denominator is zero), and category-level metrics are **recalculated from summed totals**, not averaged, so they stay mathematically correct.

---

## Engineering challenges solved

| Challenge | Solution |
|---|---|
| **Amazon reports are asynchronous** | Request → poll status → download when ready, for every account and report type |
| **Rate limits (HTTP 425 / 429)** | Exponential backoff with retries; requests staggered across accounts |
| **Access tokens expire after ~60 min** | Tokens refreshed automatically at 45 minutes during long polling loops |
| **100+ accounts, slow reports** | Thread pools (up to 15 parallel accounts) instead of a sequential loop |
| **SP-API reports fail intermittently** | Retry rounds: failed sellers retried up to 5 times, 30 minutes apart; config errors skipped, not retried |
| **Large reports arrive compressed** | Bytes checked for gzip and decompressed before parsing; reading them as text silently corrupted only the biggest accounts |
| **Accounts differ** | Required reports per account (some have no FBA or no Display ads) and per-seller stock rules kept as configuration |
| **Marketplaces live in different time zones** | Report day windows shifted per marketplace (India, Australia, rest) |
| **Missing data looked like zero sales** | Missing accounts detected and emailed to the team; incomplete report sets skipped instead of producing understated numbers |
| **Re-runs created duplicates** | Week- and day-aware replace logic in every output |
| **Credentials were hardcoded in early scripts** | Refactored into one config module reading environment variables, with shared auth helpers |

---

## Impact

- Daily and weekly reporting for 100+ accounts runs **unattended**; what used to be manual downloads and spreadsheet work across many seller accounts now arrives in clients' inboxes and WhatsApp groups automatically.
- Clients get **consistent metric definitions** across daily, weekly and management reports.
- Onboarding a new client is a **spreadsheet edit**, not a code change.
- The same data foundation later fed an S3 data lake and an AI ads agent (see below).

---

## What I would do differently today

Built under real deadlines, these pipelines are script-based. I'm rebuilding the same reporting on a modern data stack to fix their limits:

| Today | Rebuild |
|---|---|
| Cron jobs chained by clock time | Airflow DAGs with real dependencies, retries and a quality gate |
| Business logic in pandas scripts | dbt models: tested, documented SQL with lineage |
| CSV / Excel on Drive as storage | A warehouse (DuckDB / Snowflake) with full history |
| No automated tests | dbt tests + pytest + GitHub Actions CI |

**→ [amazon-ads-elt-platform](https://github.com/Jyoti-op/amazon-ads-elt-platform)**: the open rebuild, on synthetic data.

---

## Related work

- **[amazon-ads-ai-agent-platform](https://github.com/Jyoti-op/amazon-ads-ai-agent-platform)**: an AI agent platform (MCP server, 67 tools) that lets analysts query and manage Amazon Ads in plain English, on top of an S3 data lake fed by companion pipelines.
- **[amazon-ads-elt-platform](https://github.com/Jyoti-op/amazon-ads-elt-platform)**: modern ELT rebuild of these reports with dbt, Airflow and Snowflake / DuckDB.

---

## Disclaimer

Documentation and portfolio material only. Built as an employee; all code, client names, credentials and data remain the property of the employer and its clients and are not included. All rights reserved; see [LICENSE](LICENSE).
