# BROCK BANKING — Educational Demo

A responsive, dark-navy banking and market-dashboard interface for a college project.

## Features
- 14 sample client logins and a demo administrator login.
- Fictional ₹250 crore starting balance displayed for each client.
- Overview dashboard, account profile, activity history and portfolio placeholder.
- Embedded TradingView charts for equities, NIFTY 50, SENSEX, Bitcoin and Ethereum.
- Simulated withdrawal request and fictional KYC declaration form.
- 74-day countdown saved in browser local storage and continuing after logout/browser close.
- Admin console with client directory, demo request status updates and CSV export.

## Important limitations
This is a **front-end educational simulation**, not a bank, broker, exchange or payment provider.
- All balances are fictional display values. No deposits, withdrawals, transfers or trades take place.
- The KYC form is only a classroom workflow. Do not enter real Aadhaar, PAN, bank, identity or personal information.
- Credentials are embedded in `app.js` for demonstration and are visible to anyone who can inspect the site. This is not production authentication.
- Data is stored in the current browser using `localStorage`; clearing browser data removes it.
- TradingView widgets require internet access and are subject to third-party availability, symbol coverage and possible data delays.
- GitHub Pages hosts static files only. A real multi-user financial application would require a properly secured backend, regulated integrations, privacy controls and professional security review.

## Demo client logins

| Client | Client ID | Password |
|---|---|---|
| Shreyas | BRCLT-45871293 | SHR129 |
| Rana | BRCLT-58392147 | RAN129 |
| Gani | BRCLT-76120438 | GAN129 |
| Nadeem | BRCLT-84931572 | NAD129 |
| Dhanush | BRCLT-62481735 | DHA129 |
| Shabana | BRCLT-91746380 | SHA129 |
| Devraj | BRCLT-53829461 | DEV129 |
| Bharth | BRCLT-67291543 | BHA129 |
| Yashvantha | BRCLT-38572614 | YAS129 |
| Adarsh | BRCLT-74163825 | ADA129 |
| Prashanth | BRCLT-29641583 | PRA129 |
| Zain | BRCLT-797555 | ZAI129 |
| Nancy | BRCLT-81469257 | NAN129 |
| Samay | BRCLT-93617524 | SAM129 |

### Demo administrator
- ID: `BROCK-ADMIN`
- Password: `ADMIN129`

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. Sign in using one of the demo client accounts.
4. To use the market charts, connect to the internet.

## Publish with GitHub Pages
1. Sign in to GitHub and create a new public repository, for example `brock-banking-demo`.
2. Extract this ZIP on your computer.
3. Upload `index.html`, `style.css`, `app.js` and `README.md` to the repository root.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then Save.
7. Wait for GitHub Pages to publish and open the URL shown in the Pages section.

For an actual multi-user login system or persistent shared admin data, do not use GitHub Pages/localStorage alone; add a secure backend and database.
