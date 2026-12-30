# ERP Migration Validator

Validates and reconciles ERP customer data after a migration. It compares a **source** file (legacy ERP) with a **target** file (migrated ERP), finds errors, explains them with AI, and reports the results on a dashboard, by email and in Google Sheets.

Built with **n8n**, **Google Gemini**, **Gmail**, **Google Sheets** and a single-file **HTML, CSS and JavaScript** dashboard.

> Sample data only. No real customer data or credentials are included.


## What it does

- **Validation (rules):** missing mandatory fields, duplicate customer IDs, invalid email format, invalid phone format
- **Reconciliation (rules):** records not migrated, extra records, and values that differ from the source
- **Unexpected values:** learns what is normal for each column from the source and flags values that fit no pattern (for example `Xyz` in a status column, or `abc` in a number column)
- **Schema check:** reports unknown columns and missing required columns
- **Severity and health score:** every issue is Critical, High, Medium or Low, and each run gets a score and grade
- **AI (suggestions only):** explains the results, reviews flagged values with a verdict, a suggested value and a confidence, and suggests column mappings. A person approves every change.

The rules decide what counts as an error. The AI never changes data.

## Dashboard pages

| Page | Purpose |
|---|---|
| Upload and run | Choose the two CSV files, map columns, run the check |
| Profiling | Statistics for each file before any rule runs |
| Overview | Verdict, score, severity, charts, and items no rule defines |
| Charts | Issues by type and field, heat maps |
| All issues | Search, filter, customer drill-down, CSV download |
| AI insights | Root-cause groups and the AI analysis |
| Corrections | Proposed fixes, AI suggestions, corrected CSV download |
| Sign-off | Checklist and approval states (Validated, Under review, Approved, Rejected) |
| Reports | PDF (through print) and Excel |
| Run history | Past runs with score, verdict and sign-off |

## How it works

```
Dashboard (index.html)
   |  sends source and target as JSON
   v
n8n webhook
   -> Validate -> Reconcile -> Unexpected Values -> Schema Check
   -> Summary -> AI Insights (Gemini) -> Build Email
   -> Respond to Webhook (back to the dashboard)
   -> Send Email (Gmail)
   -> Split Errors -> Save to Google Sheet
```

Separate workflows handle optional AI features, so an AI failure never stops a validation run:

- **ERP AI Suggestions:** verdicts and suggested values for flagged values
- **ERP AI Helper:** AI column mapping

## Setup

1. Install and start n8n: `npx n8n`, then open http://localhost:5678.
2. Import the files in `workflows/` (Workflow menu, then Import from File).
3. Create credentials: Gmail and Google Sheets (OAuth), and a Google Gemini API key.
4. In the Send Email node, set your email address. In the Save to Google Sheet node, set your Sheet ID. The sheet needs an `Error_Report` tab with the headers `run_date, sheet_row, customer_id, error_type, field, detail`.
5. Open each workflow's Webhook node and copy its URL.
6. In `index.html`, set `WEBHOOK_URL`, and optionally `AI_URL` and `AI2_URL`, near the top of the script.
7. Open `index.html` in Chrome, choose files from `test-data/`, and click **Run validation**.

For the test URLs, click **Execute** in n8n before each run. Publish the workflow to use the production URL.

## Test data

| Source | Target | Expected result |
|---|---|---|
| source_erp_customers.csv | target_erp_customers.csv | 15 issues (validation and reconciliation only) |
| source_erp_customers_500.csv | target_erp_customers_500_pass.csv | 0 issues, PASS |
| source_erp_customers_500.csv | target_erp_customers_500_warnings.csv | 8 issues, PASS WITH WARNINGS |
| source_erp_customers_2000.csv | target_erp_customers_2000.csv | 240 issues (validation and reconciliation only) |
Expected counts come from my own simulation of the rules. Confirm them on your run.

## Limitations

- Only the target file is checked for bad emails, phones and mandatory fields.
- A bad value that appears in both files is only caught if it is placeholder text.
- Tested on files of up to 5,000 rows. For lakhs of rows, the checks should run as SQL in a database.
- The dashboard keeps results and history in the browser only. It has no login.
- The AI sees only a small sample of flagged values, and it can be wrong. With real customer data, use an approved AI service or mask personal fields first.

## Future work

- Source file validation
- Rule configuration sheet, so rules can be edited without code
- Scheduled runs and a shared run history
- Database checks in SQL, using the company's mapping table
- AI duplicate detection and a chat assistant

## Author

Lakshmipriya M, Chainsys (Internship), December 2026