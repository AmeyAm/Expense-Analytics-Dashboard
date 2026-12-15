# Personal Expense Analytics Dashboard

A single-file, offline-friendly expense tracker. Open `index.html` in a browser. No server, no build step.

## Features
- Quick-add transactions, ledger with filters, category/payment/daily charts
- Balance tracker for deposits and obligations
- Editable category, sub-category and payment-method lists
- CSV export, JSON backup/import
- Optional save-to-file: link a local `.json` file so data survives clearing browser data (Chrome, Edge, Brave)

## Usage
1. Open `index.html`.
2. Click **Link data file → Create new file…** and keep the file outside this repo (or leave it in; it is git-ignored).
3. Add transactions. Every change is written to that file.

## Data and privacy
All data stays on your machine (browser localStorage plus the file you link). Nothing is sent anywhere.
Tailwind, Chart.js, Lucide and Google Fonts load from CDNs, so charts and styling need an internet connection.

## Roadmap
- [ ] Vendor the CDN libraries for fully offline use
- [ ] Budgets per category with progress bars
- [ ] Recurring transactions
- [ ] Multi-currency support
