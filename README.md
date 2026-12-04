# Project Margin Tracker

A Google Sheets workbook that reconciles project hours, budgets and invoices for a small consulting firm, then reports budget burn, margin and billing gaps by project.

![Summary tab with Budget vs. Logged Hours chart](screenshots/summary.png)

## The business problem

A services firm needs to know, every week, whether each client project is on budget, profitable and fully billed. That means tying together three sources that are usually kept apart: time entries, staff costs and invoices. This project builds that weekly report and uses it to catch problems before they cost money.

## The data

Sample data for 4 client projects, 4 staff members and Sept–Nov 2026 (all company and client names are fictional):

| Tab | What it holds |
|---|---|
| Projects | Client, bill rate, budget hours, budget \$, due date, status |
| Staff | Role and hourly cost rate for each employee |
| Time | 40 weekly timesheet entries (date, employee, project, hours) |
| Invoices | 10 invoices (project, date, hours billed, amount) |

## How it works

| Tab | What it does | Key formulas |
|---|---|---|
| Time | Adds each entry's cost rate, labor cost and month | `XLOOKUP`, `TEXT` |
| Invoices | Calculates invoice amount from the project's bill rate | `XLOOKUP` |
| **Summary** | Hours logged vs. budget, labor cost, hours billed vs. logged, invoiced \$, margin % and an action flag per project | `SUMIFS`, `XLOOKUP`, nested `IF` |
| **Hours by Month** | Pivot table of hours by project and month | Pivot table |
| **Findings** | What the numbers mean and what to do next | — |

- **Margin %** = (Invoiced \$ − Labor Cost) ÷ Invoiced \$
- **Budget Burn %** = Hours Logged ÷ Budget Hours
- **Flag** = "Check billing" if logged ≠ billed hours, "Over budget" if burn > 100%, "Near budget" if burn > 90%, otherwise "OK"

Conditional formatting highlights burn over 90% (yellow) and 100% (red), and shows any flag other than "OK" in red.

## Validation

- Time tab total (517 hours) matches the pivot table grand total, so `SUMIFS` and the pivot agree.
- Invoice total (\$81,675) matches the Summary tab's "Invoiced \$" total.
- The 10-hour gap between hours logged (517) and hours billed (507) traces to a single invoice.

## Key findings

1. **P-103 is under-billed by 10 hours (\$1,400).** November logged 14 hours, but INV-1009 billed only 4. Correcting the invoice raises P-103's margin from 50.8% to 57.8%.
2. **P-102 ran 15 hours (7.5%) over budget.** It still earned a 61.0% margin because the extra hours were billed. Review scope with the client before future phases.
3. **P-104 is at risk on schedule, not budget.** It has used 75% of its hours with 40 hours left before the 12/15 due date. Follow up with the project owner on delivery.
4. **Overall:** 92.3% of budgeted hours used, with a 60.5% margin across all 4 projects.

![Hours by Month pivot table](screenshots/hours-by-month.png)

## Skills shown

Google Sheets / Excel · XLOOKUP · SUMIFS · pivot tables · conditional formatting · charts · data reconciliation · budget vs. actual reporting · margin analysis

## Files

- `Project_Margin_Tracker.xlsx`: the full workbook (open in Excel or upload to Google Sheets)
- `screenshots/`: images used in this README

## Author

Christopher Barber · [LinkedIn](https://www.linkedin.com/in/chrisbarber-analyst) · [GitHub](https://github.com/Dcb7305)
