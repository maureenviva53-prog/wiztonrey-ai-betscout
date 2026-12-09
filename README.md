# Wiztonrey AI BetScout

A responsive football research and paper-tracking workspace hosted with GitHub Pages.

## Features
- Optional live fixture lookup through football-data.org API v4.
- Date-range and competition filters; the interface limits queries to 14 days to conserve API quota.
- Manual odds/probability assessment, implied probability and expected-value arithmetic.
- Accumulator calculator, local prediction journal, outcome tracking and CSV export.
- Research checklist and transparent provider/error status.

## Live website
https://maureenviva53-prog.github.io/wiztonrey-ai-betscout/

## Enable live fixtures
1. Create your own API token at https://www.football-data.org/client/register.
2. Open the live website over HTTPS.
3. Paste your token into the Live football fixtures panel and select Test connection.
4. Choose a date range and competition, then select Load fixtures.
5. Select Use fixture to transfer a fixture into the assessment panel.
6. Enter current bookmaker odds manually. This fixture provider does not provide SportyBet odds in this app.

The token is held in browser session storage and sent directly from your browser to football-data.org. It is not committed to this public repository. This is suitable for an individual testing workflow, not a multi-user production backend. Do not use a shared device or share your token. A public multi-user product should move API calls behind a server-side proxy and keep credentials in server secrets.

## Local development
Open index.html in a modern browser or serve the folder using any static HTTP server. No build step or third-party JavaScript package is required. Live fixture calls require a valid provider token and browser access to the provider.

## GitHub Pages deployment
The repository includes .github/workflows/deploy.yml. In GitHub, open Settings → Pages and choose GitHub Actions as the deployment source if prompted. Pushes to the default branch trigger deployment.

## Limitations and responsible use
- Fixture coverage depends on the provider's plan and current availability.
- This app does not ingest SportyBet prices, verified injuries, confirmed lineups or every global league.
- The included Poisson baseline is exploratory only; it has not been calibrated or backtested. A production-grade model, historical backtesting pipeline, cloud accounts and synchronized journals are still outstanding.
- No model can guarantee wins or honestly promise 90–95% certainty for ordinary football selections.
- Expected value is only as credible as the probability estimate entered; it is not proof of a profitable edge.
- The app does not place bets or request payment details.

## Privacy
Prediction records are stored in browser local storage. The optional provider token uses browser session storage. Neither is synced to a server. Anyone with access to the same browser profile may be able to inspect local browser data.

Use paper tracking and out-of-sample validation before making decisions. Never stake money you cannot afford to lose.
