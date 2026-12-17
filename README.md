# Ledger — Personal Finance Web App

A React + TypeScript + Vite web replacement for the supplied LedgerWin MAUI shell.

## Requirements
- Node.js 20.19+ or 22.12+
- npm

## Run on Windows
1. Extract this ZIP.
2. Open the extracted `ledger-webapp` folder in VS Code.
3. Open Terminal in that folder.
4. Run:

```powershell
npm install
npm run dev
```

5. Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
```powershell
npm run build
npm run preview
```

## Included
- Dashboard with summary cards, cash-flow chart and spending breakdown
- Expenses / income transaction list, search, filtering and CSV export
- Add transaction flow with category, date, account, notes and items carried/purchased
- Accounts with add-account flow
- Budgets with progress tracking and add/remove budget
- Savings goals with contributions and progress
- Responsive desktop/mobile navigation
- Dark iOS-inspired design
- Local browser persistence via localStorage

## Data notes
The supplied MAUI files define the app shell and theme but do not include the original page implementations, database schema or SQLite services. This web app therefore starts with illustrative sample data. It stores changes in the current browser profile using localStorage. It does not import an existing SQLite database or sync between devices. Export transactions to CSV for backup.

## Next migration step
If you provide the original MAUI `Views`, `Models`, `Services`, and SQLite database files, their actual workflows and records can be mapped into this web app.
