> **This project has moved.** It now lives in
> [qzhlmka/big-caring-group-assessment](https://github.com/qzhlmka/big-caring-group-assessment/tree/main/npra-monitor)
> together with the other part of the assessment, served as one site with a tab for each
> (`./run.sh`). This repository is kept for reference and is no longer updated.

# NPRA new-product monitor

Collects the monthly "Senarai Produk" PDFs from NPRA's
[new products approved page](https://www.npra.gov.my/index.php/en/informationen/new-products-indication/new-products-approved-quest3.html),
parses each product table, and stores the rows in SQLite. Safe to run repeatedly:
only documents not yet stored are processed.

## Setup

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m playwright install chromium
```

## Usage

```bash
.venv/bin/python -m npra run        # backfill from DCA404, then only new documents
.venv/bin/python -m npra stats      # per-document counts, data-quality checks, run history
.venv/bin/python -m npra export     # data/approvals.csv
.venv/bin/python -m npra reparse    # re-apply the parser to stored PDFs, no network
.venv/bin/python -m npra snapshot   # data/db-overview.html + .png: one-page view of the DB
.venv/bin/python -m npra report     # summary of the latest run
.venv/bin/python -m pytest -q
```

`run --force 426` reprocesses a specific document. `--min-dca` changes the cut-off.

### Dashboard

```bash
.venv/bin/python -m npra web        # http://127.0.0.1:8050, opens in your browser
```

A local, read-only website over the database (FastAPI + one static page). It can stay
open while the scheduled job runs.

- **Overview:** health (healthy / needs attention / no recent run), totals, the next
  scheduled run, recent runs and recent warnings or errors.
- **Runs:** the extraction history. Each run shows its duration, what it found, the
  documents it stored or failed, and its full log, including tracebacks.
- **Documents:** every PDF with meeting date, row count, hash, a link to the stored
  PDF and to NPRA, a breakdown by status and category, and its extracted rows.
- **Approvals:** search and filter all rows (registration no., product, holder,
  manufacturer, document, status, category). Click a row for the text as it appeared
  in the PDF and the page it came from.
- **Logs:** everything the monitor logged across runs, filterable by level, plus the
  tail of `data/monitor.log` for failures that happen before Python starts.

Each run's log lines are saved in the `run_logs` table. A crash closes the run with
its error and full traceback, so it shows on the dashboard instead of only in a
terminal. Runs from before this was added kept counts only.

### Scheduling

NPRA has no feed or webhook and publishes roughly monthly with no fixed date, so
the monitor polls daily. Because `run` is idempotent, a quiet day costs one page
load and changes nothing.

It runs locally on a Mac, scheduled with **launchd** (macOS's scheduler):

```bash
scripts/schedule.sh install     # daily at 08:17 (NPRA_HOUR / NPRA_MINUTE to change)
scripts/schedule.sh run-now     # trigger it immediately
scripts/schedule.sh status      # loaded? last exit code?
scripts/schedule.sh uninstall
```

Each run calls [`scripts/run-monitor.sh`](scripts/run-monitor.sh), which:

1. runs `npra run` (checks the listing, stores only new documents);
2. reads the result with `npra report`;
3. if a new document was stored: refreshes `data/approvals.csv` and the snapshot, and
   shows a macOS notification such as *"New NPRA approvals: DCA427: 512 rows stored"*;
4. if the run failed (site down, page redesigned, a parse check failed): shows a
   *"NPRA monitor failed"* notification. The failed document is retried next run.

Everything is appended to `data/monitor.log`. launchd is used rather than cron because
a run missed while the Mac was asleep happens once on wake.

## Limitations

- **Runs only while this Mac is on.** A missed time during sleep is caught up on wake,
  but nothing runs while the Mac is shut down, and alerts are desktop notifications
  on this machine only. With hosting resources, the same `npra run` could be moved to
  the cloud unchanged: a scheduled job (e.g. GitHub Actions, a cloud scheduler with a
  container, or cron on a small VM) with the database on persistent storage or a
  managed database, and alerts by email/Slack. A GitHub Actions version was built and
  tested end to end (see commits `69836f6`–`6b03dcd`), then disabled in favour of
  running locally.
- **Polling, not push.** NPRA offers no feed or webhook, so new documents are found
  within a day of publication, not instantly.
- **Tied to the page structure.** Discovery relies on PDF links whose text contains
  `DCA<number>`. A redesign breaks discovery, but the run fails loudly rather than
  reporting "nothing new".
- **Known table layout.** Parsing maps columns by their Malay headers and validates
  row numbering. A new layout fails validation and is not stored, rather than being
  stored wrong; it would need a parser update.
- **Categories are matched against an observed list.** A new category is stored as
  published and flagged by `npra stats`, so the canonical list needs occasional review.

## Result of the first backfill (5 Dec 2026)

23 documents, DCA404 (16 Jan 2025) to DCA426 (5 Nov 2026), 12,214 approval rows,
11,863 distinct registration numbers, 0 failures. A second run processed nothing;
removing DCA426 and re-running processed only DCA426 and restored the same totals.

## Design

**Discovery.** Playwright loads the page and reads every PDF link. The DCA number
comes from the link text (`DCA426`), not the URL: folders and file names on the
site are inconsistent (`/1047/` vs `/1153/`, `PBKD416-` vs `PBKD-426-`). If no
DCA links are found at all, the run fails loudly instead of reporting "nothing new".

**Storage.** Three tables plus a view:

| table | key | purpose |
|---|---|---|
| `documents` | `dca_no` | one row per PDF: URL, meeting date, SHA-256, status (`ok`/`failed`) |
| `approvals` | `UNIQUE(dca_no, row_no)` | one row per line in a PDF table |
| `runs` | `id` | history of each monitor run, with the error if it crashed |
| `run_logs` | `id` | every log line from a run, with tracebacks |
| `products_latest` (view) | `reg_no` | most recent approval per registration number |

**Why registration number is not the key.** Each table row is an approval
*event*. The same `MAL...` number can appear twice in one issue (e.g. DCA426:
`MAL10012473AZ` as both "COS - Approved" and "Renewal") and again in later issues
(Brintellix: renewal in DCA404, change of holder in DCA426). A unique constraint on
`reg_no` would silently drop real records.

**Idempotency.** A document is skipped once its `documents.status` is `ok`.
Each document is written in one transaction (delete its rows, insert all rows),
so re-processing replaces, never duplicates. A failed document is recorded as
`failed` and retried on the next run; a failure never overwrites an `ok` document.

**Validation before commit.** Row numbers must run 1..N with no gaps or
duplicates, and every registration number must match `MAL\d{8}[A-Z]*`.
Otherwise nothing from that PDF is stored.

## Parsing quirks found in the real data

Found by running the full backfill and inspecting distinct values, not visible
in the first three samples checked:

- **Column drift.** DCA404 has an extra "No. Rujukan" column. Columns are mapped
  by header text, not position.
- **Mid-word line breaks.** Narrow columns split words: `BIOSIMILAR` appeared in 7
  spellings (`BIOS IMILAR`, `BIOSIMILA R`, ...). Categories are matched on a
  whitespace-free key against a canonical list; the original text is kept in
  `category_raw`. `stats` reports any category not on the list.
- **Excel serial dates.** DCA418 row 21 has `45784` / `47610` instead of dates
  (spreadsheet leakage). Converted from the Excel epoch to 2025-05-07 / 2030-05-07,
  consistent with a 5-year registration.
- **Mixed date formats.** `31-01-2025` and `30/9/2023` both occur.
- **Status wording drift.** `RE-REGISTRATION (RENEWAL)` became
  `RENEWAL (RE-REGISTRATION)`; DCA418 has `PRODUCT APPROVED`. Mapped to
  `RENEWAL`, `NEW_PRODUCT`, `CHANGE_OF_HOLDER`, `CHANGE_OF_SITE`; raw text kept in
  `status_raw`.
- **PDF glyph artefacts.** `(cid:9)` stripped from cells.

Registration periods are 5 years for 12,170 rows; 44 are 1–2 years. Those were
checked against the raw cell text and are as published, not parse errors.
