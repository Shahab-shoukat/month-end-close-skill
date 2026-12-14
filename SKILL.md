---
name: month-end-close
description: Use to plan and run a 5-day month-end close: cut-off, accruals, prepayments, depreciation, reconciliations and review, with progress tracking and a blockers list.
---

# Month-end close

## 1. Purpose
Run the close as a dated checklist so nothing is missed, every task has an owner and evidence, and blockers surface early. Use it from the last working day of the month until the management accounts are approved.

## 2. Inputs
- Period being closed and the working-day calendar (day 1 = first working day after month end).
- Prior month's close checklist and trial balance.
- Access to: trial balance, bank statements, supplier statements, fixed asset register, payroll summary, prepayment and accrual schedules.
- Names of the preparer and reviewer for each task (use initials, no personal data in the file).

## 3. Steps
Create the tracker, then work through the days. Tick a task only when its evidence is attached.

**Day 1: cut-off**
1. Confirm all sales invoices, supplier invoices, payroll and expenses dated up to month end are entered.
2. Check goods received not invoiced and deliveries made not invoiced at the cut-off date.
3. Lock the period for new postings (or note who may still post).

**Day 2: accruals and prepayments**
4. Accruals: list expenses incurred but not invoiced (utilities, professional fees, bonuses). Draft the journal and reverse next month.
5. Prepayments: roll the schedule forward, release this month's portion, check the closing balance equals the schedule.

**Day 3: depreciation and other journals**
6. Depreciation: run from the fixed asset register, check additions and disposals, draft the journal.
7. Payroll: tie the journal to the payroll summary; check PAYE/NI control to what is due.
8. Other recurring journals (loans, interest, intercompany).

**Day 4: reconciliations**
9. Bank (use `bank-reconciliation`), debtors and creditors control to ledgers, VAT control to the VAT return, PAYE control, stock if held.
10. Any balance sheet account without a reconciliation is listed as a blocker.

**Day 5: review**
11. Run the trial balance: debits equal credits.
12. Variance review (use `variance-commentary`) and flag unusual balances (negative debtors, old creditors).
13. Reviewer signs off the checklist; then produce the pack (`management-accounts-pack`).

## 4. Checks
- Trial balance balances to £0.00.
- Each control account agrees to its subledger or schedule; difference is zero or explained.
- Accrual and prepayment closing balances agree to schedules.
- Depreciation charge agrees to the register.
- Opening balances equal last month's closing balances.

## 5. Flags
Keep a live blockers list:

| Item | Amount | Reason | Suggested action |
|---|---:|---|---|
| Task / account | £ at risk | Missing document, unreconciled difference, late approval | Owner, chase date, who decides |

Also report a progress line each day: tasks done / total, and any task running more than one day late.

## 6. Sign-off point
Two stops: (a) before any journal is posted, the user approves the journal list; (b) before the period is locked or the pack issued, the user confirms the checklist is complete. Never lock a period or post journals on your own.

## 7. Output
- `close_tracker.md` (or `.xlsx`): task, day, owner, status, evidence, reviewer.
- `blockers.md`: the flags table above.
- `journals_draft.md`: proposed journals marked "draft, not posted".
