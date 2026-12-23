# Changelog

All notable changes to this project are listed here. The project follows [semantic versioning](https://semver.org/): while the version starts with 0, anything can change between versions.

## 0.3.0-beta (2026-12-23)

- New: Realised applies Vero's deemed acquisition cost (20 %, or 40 % after 10 years) for each purchase lot when it gives a smaller gain than the real cost. New columns: net result for tax per year (T), and per sale the amount saved (V), the gain or loss for tax (W) and which cost was used (X). The rates are inputs in AA2 to AA4.
- The real gains and losses and their yearly totals (columns J and N to P) are unchanged, because the Returns tab reads them.
- Changed: `/invest-vero` uses the net result for tax, and points out when the deemed cost was used or would help.

## 0.2.0-beta (2026-12-23)

All commands now start with `/invest`. The old names no longer exist, so delete the 0.1.0-beta skills before you add the new ones.

| 0.1.0-beta | 0.2.0-beta |
|---|---|
| `/get-started` | `/invest-get-started` |
| `/start-invest` | `/invest-start` |
| `/give-money` | `/invest-give-money` |
| `/add-trade` | `/invest-add-trade` |
| `/import-trades` | `/invest-import-trades` |
| `/vero` | `/invest-vero` |
| `/offset-loss` | part of `/invest-vero` |

- New: `/invest-help` lists the commands and explains when to use each one.
- Changed: `/invest-vero` includes the offset check. It suggests loss sales only when the year's sales are over 1,000 EUR with a net gain.
- Changed: `/invest-add-trade` also adds the trade to the Export tab when the tab holds an export from the same broker.
- Changed: `/invest-import-trades` treats different labels for one broker as the same account, and lists near matches as possible duplicates instead of adding them.
- Template: Guide, Commands, Investment plan and Plan for Claude use the new names. Two rows on Plan for Claude that held the wrong text are fixed ("How to answer" and "Same-day sell and rebuy").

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
3. Commit, then tag it: `git tag v0.3.0-beta` and push the tag.
