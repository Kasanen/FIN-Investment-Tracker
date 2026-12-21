# Changelog

All notable changes to this project are listed here. The project follows [semantic versioning](https://semver.org/): while the version starts with 0, anything can change between versions.

## 0.1.0-beta (2026-12-21)

First public beta. Under construction: it may contain bugs or errors.

- Google Sheets template with tabs for Dashboard, Returns, Guide, Investment plan, Holdings, Holdings by broker, Lots, Transactions, Realised, Prices, Strategy rules, Commissions, Genres, Plan for Claude, Commands and an Export tab.
- Seven Claude skills: `/get-started`, `/start-invest`, `/give-money`, `/add-trade`, `/import-trades`, `/offset-loss`, `/vero`.
- Finnish tax logic checked against Vero on 21 Dec 2026: the 1,000 EUR small-sales limit uses the sale price before fees, the whole net gain is taxed over the limit, and a loss is not deductible only when both purchase and sale totals are 1,000 EUR or less.
- Returns tab: total return, yearly return (XIRR) and a by-year table.
- Excel export of the empty template.

### How to release a new version

1. Change `VERSION`, the version line in `README.md` and the Guide tab, and add an entry here.
2. Re-export `Investment tracker template.xlsx` from the Google Sheet.
3. Commit, then tag it: `git tag v0.1.0-beta` and push the tag.
