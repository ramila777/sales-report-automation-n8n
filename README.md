# Daily Sales Plan vs Actual Report: n8n + Google Sheets

An automated daily report that compares sales **actuals vs. plan** per branch and emails an alert when a branch falls more than 10% below plan.

Built as a small automation project with **Google Sheets** (data + formulas) and **n8n** (workflow automation).

![Workflow overview](screenshots/07-workflow-overview.png)

---

## What it does

Every day at 09:00 (Asia/Baku time) the workflow:

1. Reads the `summary` sheet (plan vs. actual per branch)
2. Keeps only the branches with status `Plandan asagi` (more than 10% below plan)
3. Groups them into a single list
4. Sends **one** HTML alert email listing those branches with their actual, plan and deviation %

The report is fully automatic: no manual export, no copy-paste.

## Sample alert

> **Subject:** Plan-fakt xəbərdarlığı: 2 filial plandan aşağıdır
>
> Aşağıdakı filiallar planı 10%-dən çox geridə qalır:
> - **Mərkəz**: fakt 272, plan 400, kənarlaşma -32.0%
> - **Sumqayıt**: fakt 140, plan 180, kənarlaşma -22.2%

![Alert email](screenshots/06-email-alert.png)

---

## Architecture

```
Schedule Trigger  →  Google Sheets  →  Filter  →  Aggregate  →  Gmail
   (daily 09:00)     (read summary)   (status)    (one list)    (send alert)
```

| Node | Purpose | Key setting |
|---|---|---|
| **Schedule Trigger** | Starts the workflow every day | Interval: days, every 1 day, hour 9 |
| **Get row(s) in sheet** | Reads the `summary` sheet | Operation: Get Row(s) |
| **Filter** | Keeps only branches below plan | `Status` equals `Plandan asagi` |
| **Aggregate** | Merges the filtered rows into one list | All Item Data (Into a Single List) |
| **Send a message (Gmail)** | Sends the HTML alert | Subject and body built with n8n expressions |

**Why Aggregate?** Filter returns one item per branch. Without Aggregate, the Gmail node would send one email per branch. Aggregate collapses them into a single item so one email contains all branches.

---

## Google Sheet structure

The sheet has three tabs.

**`satis`** (daily sales, one row per sale line)

| Tarix | Filial | Kanal | Mehsul | Miqdar | Qiymet | Gelir |
|---|---|---|---|---|---|---|

**`Plan`** (daily revenue plan per branch)

| Filial | Gunluk_Plan |
|---|---|

**`summary`** (plan vs. actual, read by n8n)

| Column | Formula (row 2) | Meaning |
|---|---|---|
| Fakt | `=SUMIFS(satis!G:G, satis!B:B, A2, satis!A:A, $H$1)` | Revenue of the branch on the report date |
| Plan | `=VLOOKUP(A2, Plan!A:B, 2, FALSE)` | Daily plan of the branch |
| Kenarlasma | `=(B2-C2)/C2` | Deviation from plan |
| Status | `=IF(D2<-0.1, "Plandan asagi", "OK")` | Flag if more than 10% below plan |

The report date is kept in a separate parameter cell (`H1`) and referenced as `$H$1`, so the formula can be copied down to every branch without the date reference shifting.

![Summary sheet](screenshots/00-sheet-summary.png)

---

## Step-by-step screenshots

| Step | Screenshot |
|---|---|
| Schedule Trigger (daily 09:00) | ![](screenshots/01-schedule-trigger.png) |
| Google Sheets node output (5 branches) | ![](screenshots/02-sheets-node-output.png) |
| Filter output (2 branches kept, 3 discarded) | ![](screenshots/03-filter-output.png) |
| Aggregate output (2 rows merged into 1 list) | ![](screenshots/04-aggregate-output.png) |
| Gmail node | ![](screenshots/05-gmail-node.png) |

---

## Repository structure

```
sales-report-automation-n8n/
├── README.md
├── data/
│   ├── Satis.csv                  # sample sales data
│   └── Plan.csv                   # sample daily plan per branch
├── workflow/
│   └── daily-sales-report.json    # exported n8n workflow
└── screenshots/
```

## How to run it yourself

1. Create a Google Sheet with three tabs named `satis`, `Plan` and `summary`.
2. Import `data/Satis.csv` into `satis` and `data/Plan.csv` into `Plan`.
3. Build the `summary` tab as described above (branch names in `A2:A6`, report date in `H1`).
4. In n8n, go to **Import from file** and select `workflow/daily-sales-report.json`.
5. Re-connect the credentials (Google Sheets and Gmail) and re-select the Google Sheet in the Google Sheets node.
6. Change the **To** address in the Gmail node.
7. Click **Execute workflow** to test, then publish the workflow so the schedule runs.

## Notes and limitations

- **Sample data:** all data in this repo is synthetic sample data created for demonstration. It is not real company data.
- **Report date:** since the sample data covers fixed dates (20 to 22 October 2026), the report date in `H1` is set to a fixed date (`2026-10-21`). With live data it would be `=TODAY()-1` (yesterday).
- **Threshold:** the 10% threshold is hard-coded in the `Status` formula. It could be moved to a parameter cell.
- **No alert when all is fine:** if no branch is below plan, the Filter node returns no items and no email is sent.
- **Hosting:** the workflow was built and tested on an n8n Cloud trial. The exported JSON can be imported into any n8n instance (including the free self-hosted Community Edition).
- **Naming:** column names and the status value (`Kenarlasma`, `Plandan asagi`) are written without Azerbaijani diacritics on purpose, so that the Filter condition and n8n expressions match exactly and avoid encoding problems. Data values and the email text keep the diacritics.
- **Extra fields:** the report date is stored in `G1:H1` of the `summary` sheet, so n8n also reads two empty extra fields (`Hesabat tarixi` and the date). The workflow does not use them. They can be removed by setting the range to `A:E` in the Google Sheets node (Options → Data Location on Sheet).

## Possible improvements

- Send the alert to Slack or Telegram as well as email
- Add a weekly summary email with all branches, not only those below plan
- Add an error-notification workflow for failed runs
- Move the threshold and recipient list into a settings sheet

## Tools

Google Sheets (SUMIFS, VLOOKUP, IF), n8n (Schedule Trigger, Google Sheets, Filter, Aggregate, Gmail, expressions), Gmail API via OAuth2.

---

## Qısa təsvir (Azərbaycan dilində)

Bu layihə satış planı ilə faktı gündəlik müqayisə edən və plandan 10%-dən çox geridə qalan filiallar barədə e-poçtla avtomatik xəbərdarlıq göndərən n8n workflow-dur.

- **Məlumat:** Google Sheets-də 3 vərəq (`satis`, `Plan`, `summary`). Plan-fakt hesabı `SUMIFS`, `VLOOKUP` və `IF` formulları ilə aparılır.
- **Avtomatlaşdırma:** n8n hər gün saat 09:00-da `summary` vərəqini oxuyur, plandan aşağı olan filialları süzür, bir siyahıya yığır və Gmail ilə bir e-poçt göndərir.
- **Qeyd:** Layihədəki bütün məlumatlar nümayiş üçün hazırlanmış sintetik nümunə datadır.
