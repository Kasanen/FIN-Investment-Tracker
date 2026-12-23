# Investment tracker template (Google Sheets and Claude skills)

**Version 0.4.0-beta**

> **Beta: under construction.** This is an early version. It may contain bugs, errors or wrong numbers, and it changes between versions. Check every figure against your broker and your tax return before you act on it. See the Changelog for what changed.
>
> **The tax figures are not verified yet.** They follow Vero's published rules, but they have not been compared with a real Vero tax decision. Do not use them for your tax return without checking them yourself. The first full release (1.0.0) is planned for 2027, after that comparison.

A Google Sheets investment tracker for a Finnish investor, with seven Claude commands that read and update it. The sheet works from your own broker exports (Trading 212, Revolut, Nordnet). It tracks holdings, first-in first-out cost, realised gains and losses, returns over time, a split of monthly money across genres, and the yearly 1,000 EUR small-sales limit for Finnish capital gains tax.

This repository holds no personal data. The template sheet is empty and the skills point to a placeholder spreadsheet ID.

## Made for Finland

The tax rules in the sheet and skills are Finnish (Vero), amounts are in euros, and the formulas use the Finnish locale (`;` between arguments). To use it in another country you would have to change the tax logic, the currency handling and the formula syntax yourself.

## Not advice

This is a calculator and a set of prompts, not tax or investment advice. The buy and sell signals are example rules, not recommendations. Tax rules change (see below). Check everything with Vero and your own adviser before you act. The software is provided as is, without warranty (see LICENSE).

## What is in the repository

- `Investment tracker template.xlsx`: the empty template with all tabs: Dashboard, Returns, Guide, Investment plan, Holdings, Holdings by broker, Lots, Transactions, Realised, Prices, Strategy rules, Commissions, Genres, Plan for Claude, Commands and an empty Export tab.
- `skills/`: seven skills, one folder each with a `SKILL.md`: `invest-get-started`, `invest-start`, `invest-give-money`, `invest-add-trade`, `invest-import-trades`, `invest-vero`, `invest-help`.
- `VERSION` and `CHANGELOG.md`.
- `LICENSE`.

## Set up

1. Download `Investment tracker template.xlsx`. Upload it to Google Drive and open it with Google Sheets (right-click, Open with, Google Sheets). Keep the sheet locale as Finland. The Excel file is an export, so check that the Holdings, Realised and Returns tabs fill in once you add trades (see "Using the Excel file").
2. Add the seven skills to your Claude account, if your organization's settings allow it. Without the skills, a Claude that has the Google Sheets connector can follow the plain-text steps on the Commands tab instead.
3. Turn on the Google Sheets connector in your chat.
4. Run `/invest-get-started` in a Claude chat. The first time, it asks for the link to your sheet and uses it for that chat. It checks what is set up and walks you through the rest: genres, broker fees, your first trades or export, prices, strategy rules and your own decisions.

You do not need to edit the skill files. If you prefer to fix the spreadsheet ID in them, replace `YOUR_SPREADSHEET_ID` with the long code in your sheet's URL (between `/d/` and `/edit`).

## Commands

All commands start with `/invest`, so they show up together when you type it. If you used 0.1.0-beta, delete the old skills first (see the Changelog for the new names).

| Command | What it does |
|---|---|
| `/invest-get-started` | Beginner guide: walks you through setup tasks one at a time (genres, fees, trades or exports, prices, strategy rules, decisions). |
| `/invest-start` | Refreshes prices and shows what could be sold or bought. Asks nothing. |
| `/invest-give-money` | Asks how much to invest and shows which genres to buy. |
| `/invest-add-trade` | Records one trade, dividend or account fee on Transactions, and in the Export tab when it holds that broker's export. |
| `/invest-import-trades` | Compares the Export tab with Transactions and adds the new trades and account fees after you confirm. |
| `/invest-vero` | Shows Finnish tax basics and checks this year's 1,000 EUR sales limit. If the year is over the limit with a net gain, it also suggests loss sales to offset it, with a tax-avoidance warning. |
| `/invest-help` | Lists the commands and explains when to use each one. |

## Tax assumptions

The Finnish rules in the sheet and skills were checked against Vero's pages on 21 Dec 2026. Rules change, so check them again each January.

- Capital income is taxed at 30 % up to 30,000 EUR and 34 % above.
- Gains are tax-free if everything sold in the year totals 1,000 EUR or less in sale prices. The sale price is the amount before fees: selling fees are deducted only when the gain is worked out. Realised columns Q to S show the figures.
- Once the year's sales pass 1,000 EUR, the whole net gain is taxed, not only the part above the limit (the limit works like a cliff).
- The deemed acquisition cost is 20 % of the sale price (owned under 10 years) or 40 % (10 years or more). It can be used instead of the real purchase price and all fees. Realised works it out for each purchase lot and uses it for the tax result (columns T to X) when it gives a smaller gain. The rates are inputs in AA2 to AA4. This rule was checked on 23 Dec 2026.
- A loss is not deductible only when both the total purchase price and the total sale price of everything sold in the year are 1,000 EUR or less.

## Prices

Prices come from `GOOGLEFINANCE` for listed instruments and from the price you or `/invest-start` enter for funds. Prices can be late or wrong, so recheck them against your broker before you act. `GOOGLEFINANCE` exists only in Google Sheets.

## Using the Excel file

The `.xlsx` is exported from Google Sheets. It is the template, but Google Sheets is the version that works fully:

- The tracker is built on Google Sheets spill formulas (Holdings, Holdings by broker, Lots, Realised, Returns). The export stores them in a form that Excel may not recalculate, so numbers can stay empty or stale when you add trades. Open the file in Google Sheets to get the formulas working.
- `GOOGLEFINANCE` prices exist only in Google Sheets. In Excel, type prices into the Prices tab by hand.
- The Claude commands and skills need the Google Sheets connector, so they work on the Google Sheet and not on the Excel file.
- The Excel file is exported by hand and may lag behind the newest version of the template. The version number is in `VERSION` and on the Guide tab.

## Known limits

- Stock splits and other corporate actions are ignored, and dividends are not part of the Realised tab.
- There is no value history: the sheet keeps only today's price, so Returns shows return since your first trade but not a curve of past values.

## Planned for a future version

- 1.0.0, planned for 2027: compare the tax figures with a real Vero tax decision, and fix anything that differs, before the beta label is removed.
- Stock splits, other corporate actions and dividends in Realised.
- A dividend check: look up announced dividends, multiply them by the shares you held and flag any that are missing from Transactions.
- Screenshots of the main tabs in this README.
- A contribution guide.
- Possibly: a monthly value log for a value-over-time curve, and an account dropdown on Transactions.

## Privacy

Never commit your real sheet, broker exports, account numbers or IBANs. Keep the repository to the template and the skills.
