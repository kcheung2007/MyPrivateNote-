# Auto EHRMs T&M — daily time-and-material tag routine

A scheduled Claude Code task that keeps two time-and-material (T&M) construction jobs billable. It runs on one laptop every weekday afternoon, finds payroll hours that have no signed T&M tag, and prepares everything a person needs to close the gap.

> Status (2026-12-17): the task is **paused**. The version described here runs without the office file share and has been tested, but has not yet run on a live day.

## Summary

| | |
|---|---|
| **Type** | Claude Code scheduled task (desktop app) |
| **Schedule** | Monday–Friday, 2:00 pm local time |
| **Jobs covered** | Two T&M-only jobs for one general contractor: "PA" and "SF" |
| **Why it exists** | On a T&M job, signed tags are the only income. Every payroll hour needs a tag signed by the client. |
| **Output** | Filed tags, an updated register, a payroll-vs-tags comparison, pre-filled draft tags, draft emails to foremen, a run summary |
| **Sends email?** | **No.** Every email is saved as a draft for a person to review and send. |

## What it does

1. Takes a fresh timesheet export from the payroll system (Miter).
2. Files signed T&M tags that arrived by email.
3. Reloads the T&M logs from the payroll export.
4. Compares payroll hours with hours on signed tags.
5. Pre-fills a draft tag for every day that has payroll hours and no tag.
6. Drafts one email per foreman listing what is missing.
7. Writes a summary of the day.

## What it never does

- Send an email, or send anything marked DRAFT or AI-generated to the client.
- Log in to the payroll system, click a sign-in link, or type credentials.
- Read pay rates or HR data (the payroll *expenses* export is never opened).
- Put prices or payroll hours into the shared job library.
- Delete or overwrite a filed document.
- Touch any job other than the two it covers.

## Flowcharts

### The daily run

The run is one straight line of eight steps with a single early exit.

```mermaid
flowchart TD
    A["1. Pre-flight<br/>Sync check, skip rule"] -->|library not syncing| X["Write a skipped report<br/>and stop"]
    A --> B["2. Miter export<br/>Fresh timesheets, 56 days"]
    B --> C["3. Mail watch<br/>File emailed signed tags"]
    C --> D["4. Payroll update<br/>Backup, reload, five checks"]
    D --> E["5. Compare<br/>Payroll hours vs tags"]
    E --> F["6. Draft tags<br/>Missing days, 2-day lag"]
    F --> G["7. Foreman emails<br/>Drafts only, never sent"]
    G --> H["8. Summary<br/>Report, cloud copy"]

    classDef gather fill:#E1F5EE,stroke:#0F6E56,color:#085041
    classDef output fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    class B,C gather
    class F,G,H output
```

Green steps gather data, plain steps check and process it, and purple steps produce output for a person.

### How one emailed tag is filed

Every emailed document ends up in exactly one of three places, depending on its signature and whether it carries a price.

```mermaid
flowchart TD
    A["Find mail<br/>Since the last run"] --> B["Save original<br/>Untouched, with the message"]
    B --> C["Read the tag<br/>Date, crew, hours, signer"]
    C --> D{"What is it?"}
    D -->|client signed,<br/>either signature box| E["02_Signed<br/>By month and day"]
    D -->|blank, or<br/>contractor only| F["01_Out for Signature<br/>Named with DRAFT"]
    D -->|has a price| G["Vault queue<br/>Local only, never in the cloud"]
    E --> H["Add register rows, then move the email<br/>Hours only, no prices"]
    F --> H
```

### How a foreman email is built

```mermaid
flowchart TD
    A["Open days for this crew?<br/>Missing or incomplete tags"] -->|none, but tags came in| R["Receipt only<br/>Thank-you for tags received"]
    A -->|yes| B{"Any signed tag from this crew<br/>in the last 5 working days?"}
    B -->|yes| C["Plain reminder<br/>No attachments"]
    B -->|no| D["Reminder with<br/>pre-filled draft tags attached"]
    C --> E["Saved as a draft<br/>A person reviews and sends"]
    D --> E
    R --> E
```

Notes on the charts:

- A foreman email lists recent open days first (today and the last 5 working days), then older ones. Tags received since the last run get a thank-you line at the top.
- The vault queue is emptied by a separate monthly task. That task has not been created yet, so queued documents stay on the laptop until it exists.

## Step-by-step workflow

### 0. Pre-flight

1. **Sync check.** Confirm the shared job library is mounted and syncing. If not, write a one-paragraph "SKIPPED" report and stop. Filing into a folder that is not syncing strands the files.
2. **Skip rule.** If today's run log already ends with `RESULT: OK`, do the mail watch only and stop.

### 1. Afternoon payroll export

The crews finish about 1:30 pm, so a 2:00 pm export has today's hours in it.

1. Open the payroll system's timesheets page in the browser, using the session that is already signed in.
2. Select the **All** view, with a start date 56 days back and an end date of today.
3. Export to CSV and file the export with a helper script.
4. If the site is not signed in, wait once, reload once, then give up on this step and use the morning export. The summary then says that today's crew is not in the data.

Time limit: 15 minutes.

### 2. Mail watch

Mailbox access is through Microsoft Graph with an app registration owned by the company.

1. **Window.** From the end time recorded in the last report to now.
2. **Find.** List every message with attachments in the inbox and the two job tag folders. Mark candidates by sender or subject, download each attachment, and hash-check it against what is already filed.
3. **Original first.** Save the untouched attachments and the whole message (`.eml`) into a receipt folder named by the received time.
4. **Read each tag.** Job, work date (from the tag's own handwritten date, never the email date or page order), trade, names, time in and out, hours, work done, and who signed.
5. **Decide signed or not.** One genuine client signature in *either* signature box counts as signed. Client staff often sign the contractor's box.
6. **File a copy.** Signed tags go to `02_Signed/YYYY-MM/YYYY-MM-DD/`; unsigned ones go to `01_Out for Signature/` with a `DRAFT` prefix. Copy, never move; verify the hash after copying.
7. **Register rows.** One row per person per tag day, hours exactly as written, no prices. Rows are appended by a script to a local copy of the workbook and copied back.
8. **Priced documents.** Anything with a dollar amount goes to a local queue for the cost vault, never into the job library.
9. **Move the email** into the job's tag folder, after the copy is verified.
10. **Report.** A dated markdown report listing every candidate, including the ones skipped, and the time the next run starts from.

Time limit: 30 minutes.

### 3. Payroll update

One orchestrator script (`Run-WeeklyTM.ps1`) does this step and steps 4 to 7.

1. Build a payroll file for the two jobs only from the company-wide export.
2. Take a lock, back up the three T&M logs, then run the reload pipeline.
3. Run five invariant checks (row counts and hour totals must agree across tabs). Any failure stops the run.
4. Write a run marker with the export used, row count and hours.

If a person was renamed in the register, a guard stops the reload. A resolver script adds a key remap only when the register's own change note documents the rename, then retries once.

### 4. Comparison

Write a payroll-vs-tags workbook from the fixed start date to the latest payroll date. The headline per job: payroll hours, hours on signed tags and the percentage, hours with no tag.

### 5. Draft tags

For each person-day with payroll hours and no tag, up to **2 working days before today**, fill a draft tag on the price-free form and save it as `DRAFT … -AI.pdf`. The lag gives foremen time to send the real tag first. A draft is never made for a day where a real tag is on file.

### 6. Crew on site

For each job, list who the payroll system shows on site today and for the last 5 working days, with hours and tag status. Flag a day with nobody clocked in, and a tag that names someone payroll does not show.

### 7. Foreman emails (drafts only)

One email per job and trade, to the foreman, copied to the project managers and office staff.

- **Top of the email:** today and the last 5 working days with no signed tag, in bold.
- **Below:** older open days.
- **Incomplete tags** are listed with the reason: no client signature in either box, or a clocked-in person missing from the tag.
- **Pre-filled tags are attached** only when the crew has sent no signed tag in the last 5 working days.
- **Receipts:** a thank-you line for each tag received since the last run.
- Each run replaces that foreman's unsent draft from the day before.

### 8. Cloud copy

Copy the working folder to cloud storage (adds and updates only). The priced-document queue is left out.

### 9. Run summary

A markdown summary with, in order:

1. Crew on site, today and the last 5 working days.
2. Missing signed tags per foreman.
3. Whether the export ran and the date the payroll data ends.
4. Tags filed and register rows added.
5. The comparison headline per job.
6. Draft tags and draft emails made.
7. A short list of what needs a person.

## Folder layout

```
<working folder>/
  T&M Log/
    Scripts/                 PowerShell scripts (Paths.ps1 holds every path)
    Working/                 payroll extracts, intermediate CSVs, lock, run marker
    *.xlsx                   the three T&M logs
  Run folders/<yyyy-MM-dd>/  run log, comparison workbook, draft tags, summary
  Mail watch reports/        one report per run
  Vault queue/               priced documents waiting to be filed

<job library>/<job>/Field Work Orders/
  00_Drop Here/
  01_Out for Signature/
  02_Signed/YYYY-MM/YYYY-MM-DD/
  03_Disputed-Void/
  09_Originals/YYYY-MM/<received time> EMAIL/
  T&M Time Log.xlsx          the register
```

## Running without the office file share

The task was first built on the office file share. It now runs from a local folder so that it works off the network.

- Scripts, logs, working data and reports live in the local working folder.
- Work that needs the file share is queued: filing priced documents into the cost vault, and copying reports back.
- A separate monthly task is planned to clear that queue and prepare the pay applications. **It has not been created yet.**

## Lessons learned

- **Never open a workbook in a synced folder with Excel automation.** Hidden Excel can stop at a sign-in window nobody can see. Copy the file to a temp folder, read or edit the copy, and copy it back with a hash check.
- **A blank client box is not a missing tag.** A received but unsigned tag must not trigger a "no tag" reminder.
- **Check the mailbox again just before drafting.** A foreman who sent a tag an hour ago should not get a reminder for it.
- **Drafts, not sends.** Automatic sending was turned off after the first live day and stays off.
- **Windows PowerShell 5.1:** variable names are case-insensitive; one-letter function names collide with built-in aliases; `Get-Content | Out-File` corrupts UTF-8.

## Requirements

- Claude Code desktop app with scheduled tasks, on a machine that is awake at the scheduled time
- Windows PowerShell 5.1
- Microsoft Excel (COM automation)
- Microsoft Graph PowerShell, with an app registration that has mail read and write access to the mailbox
- A browser session already signed in to the payroll system
- Node.js with `pdf-lib`, for filling the tag form
