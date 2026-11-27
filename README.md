# Masafina Accounts

Password-protected monthly accounts page for the Masafina partners. It reads `Monthly_Record.xlsx` straight from Dropbox each time it opens, so updating the Excel file in Dropbox updates the page.

## Setup (once)
1. In Dropbox, open `Monthly_Record.xlsx` → Share → Copy link.
2. Open the site with `#setup` at the end of the address, paste the link and choose a partners password, then press **Make config**.
3. Replace the contents of `config.js` in this repo with the code it shows.
4. Settings → Pages → Deploy from branch `main`, folder `/ (root)`.

The Dropbox link is stored encrypted with the password, so the public code does not reveal the file. Anyone who has the password can see the accounts. To change the password, repeat steps 2–3.
