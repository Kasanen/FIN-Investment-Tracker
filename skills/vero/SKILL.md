---
name: "vero"
description: "Show Finnish tax basics for investments and check this year's 1,000 EUR sales limit from the Investment tracker sheet. Read-only, asks nothing. Use for /vero."
---

# /vero: Finnish tax basics and the 1,000 EUR yearly sales limit

Sheet: "Investment tracker", spreadsheet ID YOUR_SPREADSHEET_ID. Use the Google Sheets connector. Read only: write nothing, record no trades and ask the user nothing. Claude is not a tax adviser: the user decides, and every tax point is checked with Vero (vero.fi).

Never answer from memory or from numbers earlier in the chat: always read the sheet now. The rules below were checked against Vero's pages on 20 Dec 2026. If the date is in a later year, say that the rates and limits may have changed and send the user to the Vero links.

## Step 1: read the sheet
1. Read the "Plan for Claude" tab: the tax notes and the User decisions rows (for example how often the owner sells, whether to stay at or under 1,000 EUR of sales, and whether to ever sell at a loss).
2. Read Realised A1:P60 (date sold column A, proceeds after fees column E, gain or loss column J), Holdings A1:N40 (F price, G market value, H gain/loss EUR, I gain/loss %, N genre), Holdings by broker A1:L40 (sell fee, column J) and Dashboard A11:G19 (genre share against target).

## Step 2: this year's 1,000 EUR check
Use sales dated in the current calendar year (take the year from today's date).
- Sale proceeds = sum of column E. Purchase price of what was sold = proceeds minus the sum of the gain or loss column. Gains = sum of positive results. Losses = sum of negative results. Net = gains plus losses.
- Gains test: tax-free if the total sale price of everything sold in the year is at most 1,000 EUR. Show room left = 1,000 minus proceeds. Proceeds in Realised are after fees and Vero's guide does not say whether fees count, so say the real room may be about 15 to 20 EUR smaller and suggest keeping a margin.
- Loss test (Vero guide 3.2): a loss is not deductible when both the total purchase price and the total sale price of everything sold in the year are at most 1,000 EUR. Show both totals. Another short Vero page on deductions mentions only the purchase price; the detailed guide is the one to follow, but say so and let the user confirm with Vero.
- Verdict in one line: under the limit (gains tax-free), or over it (net gain taxed, losses deductible).

Show a small table:
| Item | EUR |
| Sale proceeds this year | |
| Room left under 1,000 EUR | |
| Purchase price of sales | |
| Gains / losses / net | |
and the days left before 31 Dec.

## Step 3: what could fit in the room (only if room left is over 20 EUR)
Respect the owner's decisions in the Plan tab. Default: only holdings in profit (Holdings gain/loss over 0), no loss sales, prefer positions with a 0 EUR sell fee (Nordnet funds) and genres over target on the Dashboard. List up to 3: Position, Genre, Gain/loss %, Sell fee, and the amount that fits (the smaller of the market value and the room left minus a 20 EUR margin). This is only what fits under the limit, not a recommendation. If there is no room, say so in one line.

## Step 4: basics (short, one line each)
- Gains from selling are capital income: 30 % up to 30,000 EUR of capital income a year and 34 % above that (Vero, capital income).
- Small sales: gains are tax-free if everything sold in the year adds up to 1,000 EUR or less in sale prices (Vero guide, section 3.2). Over the limit the net gain is taxed. The guide does not say outright whether the whole gain or only the part above the limit is taxed, so the user should confirm.
- Losses are deducted from capital income in the tax year and the next 5 years (sheet note), subject to the small-sale rule above.
- Deemed acquisition cost: 20 % of the sale price (owned under 10 years) or 40 % (10 years or more) can be used instead of the real purchase price when it is better. Realised does not apply it yet.
- Realised matches sales to purchases first-in first-out.
- Check in OmaVero that the pre-filled return includes the sales from Trading 212 and Revolut as well as Nordnet, and add any that are missing (form 9, luovutusvoitto tai -tappio).
- A pre-arranged sell and rebuy to create a loss can be treated as tax avoidance.
- Trades for the tax year must be done before 31 Dec.

## Step 5: close
Links (Finnish): Vero guide on securities sales, section 3.2: https://www.vero.fi/syventavat-vero-ohjeet/ohje-hakusivu/48262/arvopaperien-luovutusten-verotus4/#3.2-pienet-luovutukset. Capital income rates: https://vero.fi/en/individuals/tax-cards-and-tax-returns/income/capital-income/. Selling shares: https://vero.fi/en/individuals/property/investments/selling-shares/.
End with one line: this is not tax advice, check the open points with Vero.