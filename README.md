# ClauseGuard

**An AI-powered legal contract risk analysis system.** ClauseGuard reads financial and corporate contracts, flags risky clauses by category and severity, and explains each one in plain language.

This repository holds the **frontend** — a single, self-contained `index.html` (HTML, CSS and vanilla JavaScript, no build step). Open it or serve the folder and it runs.

> Preliminary decision-support tool. ClauseGuard assists an initial review of U.S. English contracts (trained on the LEDGAR and CUAD datasets); it does not replace review by a qualified legal professional.

## Live demo

Once deployed on GitHub Pages (see below), the app is available at
`https://<your-username>.github.io/<repo-name>/`.

Sign in with the seeded demo account, or create a new one:

- **Email:** `hafsa.zaman@umt.edu.pk`
- **Password:** `clauseguard`

## Features

- **Sign in / create account.** Existing accounts sign in with the correct password; a new email creates an account. Registering an email that already exists does not create a duplicate — it signs that account in instead.
- **Role-aware.** The **Manage Users** area is visible only to Admin accounts and is hidden for regular users.
- **Legal-documents-only upload.** Files are validated in the browser before analysis. PDF text is read with pdf.js and TXT is read directly; a document must contain enough distinct legal terms (agreement, party, liability, indemnify, termination, and so on) to be accepted. Non-legal documents, unsupported types and files over 20 MB are rejected.
- **Risk report.** Contract text with clauses highlighted by severity, each with a plain-language explanation, category (Financial, Legal, Liability, Termination) and confidence score.
- **Dashboard and history.** Analysis metrics, risk distribution, and a record of every contract reviewed.

## Screens

Landing, Sign in / Create account, Dashboard, New Analysis (upload), Current Report, History, Manage Users.

## Run locally

Open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000    # then open http://localhost:8000
# or
npx serve .
```

## Deploy on GitHub Pages

1. Push this folder to a GitHub repository.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
4. Select the `main` branch and the `/ (root)` folder, then **Save**.
5. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Tech

HTML, CSS and vanilla JavaScript. pdf.js (loaded from CDN) extracts text from PDFs for the legal-document check. Accounts and analyses are held in memory as a frontend stand-in for the backend; connect the screens to the ClauseGuard API to make them live.

## Team

ClauseGuard — Final Year Project, University of Management and Technology, School of Systems and Technology, Spring 2026.
Hafsa Zaman, Anas Ali, Feroz Mahmood, Faris Nadeem.

## License

MIT. See [LICENSE](LICENSE).
