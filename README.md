# CreditBondhu

A frontend-only hackathon prototype that helps small businesses turn everyday cash flow into a financial identity they can share with lenders.

**Everything is demo data. Loan decisions are simulated and are not a real bank commitment.**

## Features

- Home page with hero slider and scroll animations
- English and Bangla language switching
- Site search, menus and FAQ
- Demo login (use "Fill demo details")
- Business Owner dashboard: six-month cash flow chart, financial health score, transactions, profile sharing
- Apply for Loan: ৳5,000 to ৳250,000, AI assessment steps, approved or rejected result
- Lender dashboard: shared business profiles plus Loan Applications

## Loan rule (prototype)

The average monthly net cash flow over six months is calculated from the dashboard data.
Approved if it is **৳15,000 or more**, rejected if lower.

## Run it

No build step or dependencies. Open `index.html` in a browser.

## Publish on GitHub Pages

1. Create a new repository and upload `index.html`, `README.md` and `.nojekyll`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site appears at `https://<your-username>.github.io/<repository-name>/` after a minute or two.

## Notes

- Data lives in memory and resets when the page is reloaded.
- Fonts load from Google Fonts, so they need an internet connection.
