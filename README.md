# Masafina ERP

Accounts and daily operations for the Masafina water plant: dashboard, daily sheet (suppliers K/P bottles, home delivery, cash), cash book, purchases, stock, parties (customers, suppliers, vendors) and reports (Profit & Loss, Sale, Purchase, Expenses, Receivables, Payables, Stock, Monthly summary).

- Runs on GitHub Pages; there is no server.
- Data is saved as `masafina-data.json` in the app's own Dropbox folder (`Apps/<app name>/`), with a daily copy in `backups/`.
- `config.js` holds the Dropbox connection and the Excel share link, locked with the password (AES-GCM). Without the password the code reveals nothing.
- The Excel history (`Monthly_Record.xlsx`) is imported from Setup and can be re-imported safely.

## First-time setup
1. Log in. The page shows the steps to create a Dropbox app (App folder access, `files.content.read` + `files.content.write`, redirect URI = this site's address) and asks for its App key.
2. After Dropbox approves, the page shows a new `config.js` code. Save it in this repo.
3. Log in again → Setup → Import Excel history → Load the start file (customers and suppliers).
