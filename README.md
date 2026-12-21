# Investment tracker template (Google Sheets and Claude skills)

A Google Sheets investment tracker for a Finnish investor, with seven Claude commands that read and update it. The sheet works from your own broker exports (Trading 212, Revolut, Nordnet). It tracks holdings, first-in first-out cost, realised gains and losses, a split of monthly money across genres, and the yearly 1,000 EUR small-sales limit for Finnish capital gains tax.

This repository holds no personal data. The template sheet is empty and the skills point to a placeholder spreadsheet ID.

## Not advice

This is a calculator and a set of prompts, not tax or investment advice. The buy and sell signals are example rules, not recommendations. Tax rules change and some points are open (see below). Check everything with Vero and your own adviser before you act. The software is provided as is, without warranty (see LICENSE).

## What is in the package

- `skills/` : seven skills, one folder each with a `SKILL.md`: `get-started`, `start-invest`, `give-money`, `add-trade`, `import-trades`, `offset-loss`, `vero`.
- The template sheet: tabs Dashboard, Guide, Investment plan, Holdings, Holdings by broker, Lots, Transactions, Realised, Prices, Strategy rules, Commissions, Genres, Plan for Claude, Commands and an empty Export tab. Link: see the repository description.

## Set up

1. Open the template sheet and choose File, Make a copy. Keep the sheet locale as Finland: the formulas use `;` between arguments.
2. Copy the long code from your copy's URL (between `/d/` and `/edit`). In each `skills/*/SKILL.md`, replace `YOUR_SPREADSHEET_ID` with it.
3. Add the six skills to your Claude account, if your organization's settings allow it. Without the skills, a Claude that has the Google Sheets connector can follow the plain-text steps on the Commands tab instead.
4. Turn on the Google Sheets connector in your chat.
5. On the Commissions and Holdings by broker tabs, enter your brokers' fees. Then add your holdings: first with `/add-trade` or by pasting a broker export into the Export tab and running `/import-trades`.
6. Run `/get-started` in a Claude chat: it checks what is set up and walks you through the rest, including genres, strategy rules and your own decisions.

## Commands

| Command | What it does |
|---|---|
| `/get-started` | Beginner guide: walks you through setup tasks one at a time (genres, fees, trades or exports, prices, strategy rules, decisions). |
| `/start-invest` | Refreshes prices and shows what could be sold or bought. Asks nothing. |
| `/give-money` | Asks how much to invest and shows which genres to buy. |
| `/add-trade` | Records one trade you have made. |
| `/import-trades` | Compares the Export tab with Transactions and adds the new trades. |
| `/offset-loss` | After a sale with a gain, suggests a loss sale to offset it, with a tax-avoidance warning. |
| `/vero` | Shows Finnish tax basics and checks this year's 1,000 EUR sales limit. |

## Tax assumptions and open questions

The Finnish rules in the sheet and skills were checked against Vero's pages on 20 Dec 2026: capital income is taxed at 30 % up to 30,000 EUR and 34 % above, and gains are tax-free if everything sold in the year totals 1,000 EUR or less in sale prices. Open points, to confirm with Vero:

- Whether fees count in the sale price for the 1,000 EUR test. The sheet shows proceeds after fees.
- Whether the whole gain or only the part above the limit is taxed once you pass 1,000 EUR.
- The loss rule: the detailed Vero guide (section 3.2) says a loss is not deductible only when both the purchase and sale totals are at most 1,000 EUR. A shorter Vero page mentions only the purchase price. The sheet follows the detailed guide.
- The deemed acquisition cost (20 % or 40 %) is not applied in the Realised tab.
- Stock splits and other corporate actions are ignored, and dividends are not part of the Realised tab.

## Price sources

`/start-invest` reads fund prices from the web pages listed in column E of the Prices tab. Check each site's terms before you rely on this. Listed instruments use `GOOGLEFINANCE`, which exists only in Google Sheets.

## Privacy

Never commit your real sheet, broker exports, account numbers or IBANs. Keep the repository to the template and the skills.
