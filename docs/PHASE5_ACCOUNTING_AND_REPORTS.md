# Phase 5 — Accounting and Financial Reports

## Implemented prototype features
- Record simulated income and expenses in whole INR amounts.
- Expense categories include fuel, driver/staff salaries, maintenance, insurance, toll/parking and office costs.
- Income categories include passenger fares, goods transport and other income.
- Cash balance updates when a manual entry is recorded.
- Daily simulation creates corresponding income and expense ledger entries.
- Profit/loss summary and recent transaction ledger.
- Entries persist in the current browser profile using local browser storage.

## Accounting rules in this prototype
- Income increases simulated cash and revenue.
- Expense reduces simulated cash and increases expenses.
- Expenses larger than available simulated cash are rejected.
- Daily simulation example: ₹18,500 revenue and ₹15,500 expenses (fuel ₹8,000; driver wages ₹4,000; maintenance ₹2,500; other ₹1,000), producing a ₹3,000 simulated daily surplus.

## Important limitations
This is a learning prototype, not a compliant accounting package or official book of accounts. It has no server database, secure user roles, bank reconciliation, GST, TDS, invoice numbering, depreciation, statutory audit trail, tax filing, backup, or multi-user synchronisation. Data is stored locally in the browser and can be lost if browser data is cleared. Do not enter real financial or personal information.
