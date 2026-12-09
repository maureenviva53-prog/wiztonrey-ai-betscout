# Wiztonrey AI BetScout

A lightweight, responsive football research and paper-tracking workspace.

## Included
- Manual fixture / market assessment.
- Decimal-odds implied probability, probability difference and a simple expected-value calculation.
- Accumulator combined odds, break-even probability and hypothetical returns.
- Local prediction journal with outcome tracking and CSV export.
- Research checklist and clear limitations.

## Run locally
Open `index.html` in a modern browser. No build step, account, API key or paid service is required.

## Free GitHub Pages deployment
This repository includes a GitHub Actions workflow at `.github/workflows/deploy.yml`. In GitHub, open **Settings → Pages**, choose **GitHub Actions** as the build and deployment source if prompted, and ensure Actions are enabled. Every push to `main` or `master` will deploy the static site.

Expected site URL: https://maureenviva53-prog.github.io/wiztonrey-ai-betscout/

## Important limitations
This starter is not connected to SportyBet, live fixtures, live odds, verified injury or lineup feeds, or an external AI prediction engine. It does not place bets. All match probabilities and evidence are entered manually by the user. The expected-value output is only as reliable as the probability estimate entered; it is not proof of a profitable edge.

No football model can guarantee wins or reliably promise 90–95% certainty for ordinary selections. Use the journal for paper tracking and out-of-sample validation before drawing conclusions. Gamble responsibly; never stake money you cannot afford to lose.

## Privacy
Prediction records are stored in browser local storage on the device where they are entered. They are not synced to a server.
