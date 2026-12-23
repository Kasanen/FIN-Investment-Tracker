---
name: "invest-vero"
description: "Show Finnish tax basics for investments and check this year's 1,000 EUR sales limit from the Investment tracker sheet. If the year is over the limit with a net gain, also suggest loss sales to offset it, with a tax-avoidance warning. Read-only, asks nothing. Use for /invest-vero."
---

# /invest-vero: Finnish tax basics, the 1,000 EUR yearly sales limit and offsetting a gain

Sheet: "Investment tracker", spreadsheet ID YOUR_SPREADSHEET_ID (a placeholder: if it still says YOUR_SPREADSHEET_ID, ask the user once for the link to their Investment tracker, take the code between /d/ and /edit, and use that sheet for the whole chat; never use another sheet). This is a beta version that may contain bugs or errors: check numbers before the user acts on them. Its tax figures have not been compared with a real Vero tax decision yet: say so in one line at the end. Use the Google Sheets connector. Read only: write nothing, record no trades and ask the user nothing. Claude is not a tax adviser: the user decides, and every tax point is checked with Vero (vero.fi).

Never answer from memory or from numbers earlier in the chat: always read the sheet now. The rules below were checked against Vero's pages on 21 Dec 2026. If the date is in a later year, say that the rates and limits may have changed and send the user to the Vero links.

## Step 1: read the sheet
1. Read the "Plan for Claude" tab: the tax notes and the User decisions rows (for example how often the owner sells, whether to stay at or under 1,000 EUR of sales, and whether to ever sell at a loss).
2. Read Realised A1:AA60 (date sold column A, proceeds after fees column E, real gain or loss column J, the per-year columns M to T: Q sale price before fees, R purchase price of sold shares, S room left under 1,000 EUR, T net result for tax, and per sale V saved by the deemed cost, W gain or loss for tax, X cost used for tax), Holdings A1:N40 (F price, G market value, H gain/loss EUR, I gain/loss %, N genre), Holdings by broker A1:L40 (sell fee, column J) and Dashboard A11:G19 (genre share against target).

## Step 2: this year's 1,000 EUR check
Use sales dated in the current calendar year (take the year from today's date).
- Sale proceeds = sum of column E. Purchase price of what was sold = proceeds minus the sum of the gain or loss column. Gains = sum of positive results. Losses = sum of negative results. Net = gains plus losses.
- Net result for tax = column T for the year. It uses Vero's deemed acquisition cost for each purchase lot where that gives a smaller gain. Use T, not the real net, whenever the question is what is taxed. If T is empty or missing, say so and use the real net.
- Gains test: tax-free if the total sale price of everything sold in the year is at most 1,000 EUR. Use the sale price BEFORE fees (Realised column Q for the year): Vero tests the sale prices, and selling fees are deducted only when the gain is worked out. Show room left = 1,000 minus that figure (column S) and suggest keeping a small margin. Proceeds after fees (column E) are not the figure to test.
- Loss test (Vero guide 3.2): a loss is not deductible when both the total purchase price and the total sale price of everything sold in the year are at most 1,000 EUR. Show both totals. Vero's tax return instructions say the same: both totals must be at most 1,000 EUR.
- Verdict in one line: under the limit (gains tax-free), or over it (net gain taxed, losses deductible).
- If the user names a planned sale that is not recorded yet, show the check a second time with that sale included and label it as planned.
- What comes next: at or under 1,000 EUR, do Step 3 and skip Step 4. Over 1,000 EUR, skip Step 3 and do Step 4.

Show a small table:
| Item | EUR |
| Sale proceeds this year | |
| Room left under 1,000 EUR | |
| Purchase price of sales | |
| Gains / losses / net (real) | |
| Net result for tax | |
and the days left before 31 Dec.

Deemed cost line: if any sale this year has "Deemed" in column X, name it and show the real gain, the gain for tax and the amount saved. Otherwise check the holdings: read Lots A1:H500 and the shares held on Holdings, and look for shares still held (first-in first-out) whose cost per share is under 20 % of the current price, or under 40 % if they were bought at least 10 years ago. If there are any, name them and say that the deemed cost would give a smaller taxable gain if they were sold now. If there are none, say in a few words that the deemed cost does not help yet.

## Step 3: what could fit in the room (only if room left is over 20 EUR)
Respect the owner's decisions in the Plan tab. Default: only holdings in profit (Holdings gain/loss over 0), no loss sales, prefer positions with a 0 EUR sell fee (Nordnet funds) and genres over target on the Dashboard. List up to 3: Position, Genre, Gain/loss %, Sell fee, and the amount that fits (the smaller of the market value and the room left minus a 20 EUR margin). This is only what fits under the limit, not a recommendation. If there is no room, say so in one line.

## Step 4: offset (only when sales before fees are over 1,000 EUR)
Use the net result for tax (Realised column T). If it is zero or negative, say in one line that there is no taxable gain to offset and go to Step 5. Otherwise the net gain is taxable, so look for losses that could offset it.

First read Holdings column L (rule signal) and Transactions A1:I1000 (all buys and sells, for the avoidance check). If the Plan tab has a rule not to sell at a loss, repeat it in one line. Say that these are options to consider, not a plan.

List up to 3 holdings with a loss (market value below cost), biggest loss in EUR first:
| Position | Genre | Loss (EUR) | Loss % | Sell fee (EUR) | Tax saved (EUR) | Signal | Avoidance risk | Note |
- Tax saved is about 30 % of the part of the loss that matches the net gain. The rest of the loss is carried forward 5 years.
- Show a holding only if the tax saved is larger than the sell fee. If none qualifies, say so in one line.
- Avoidance risk is an estimate, because there is no fixed rule. Give the reason in a few words:
  - High: the signal is Buy, or Transactions shows a buy of the same security in the 30 days before or after the planned sale, or the user said they plan to rebuy it.
  - Medium: a very similar holding exists (same index or same theme) and the signal is Buy, or Hold at a deep loss.
  - Low: the signal is Hold, there is no recent buy and no near-identical holding.
- For High, say clearly: do not buy it back soon after selling. A planned sell and rebuy of the same security can be treated as tax avoidance by Vero. Never suggest a rebuy as part of the plan.
- Close the step with one line: a loss sale must be done before 31 Dec to count for this year, and /invest-add-trade records it afterwards.

## Step 5: basics (short, one line each)
- Gains from selling are capital income: 30 % up to 30,000 EUR of capital income a year and 34 % above that (Vero, capital income).
- Small sales: gains are tax-free if everything sold in the year adds up to 1,000 EUR or less in sale prices (Vero guide, section 3.2). Over the limit, the owner's understanding is that the whole net gain of the year is taxed, not only the part above the limit, so the limit works like a cliff. Say this clearly, and remind the user to confirm it with Vero.
- Losses are deducted from capital income in the tax year and the next 5 years (sheet note), subject to the small-sale rule above.
- Deemed acquisition cost: 20 % of the sale price (owned under 10 years) or 40 % (10 years or more) can be used instead of the real purchase price and all fees when it gives a smaller gain. Realised applies it for each purchase lot (columns T to X). It never creates a loss, and it matters only when the year's sales are over 1,000 EUR.
- Realised matches sales to purchases first-in first-out.
- Check in OmaVero that the pre-filled return includes the sales from Trading 212 and Revolut as well as Nordnet, and add any that are missing (form 9, luovutusvoitto tai -tappio).
- A pre-arranged sell and rebuy to create a loss can be treated as tax avoidance.
- Trades for the tax year must be done before 31 Dec.

## Step 6: close
Links (Finnish): Vero guide on securities sales, section 3.2: https://www.vero.fi/syventavat-vero-ohjeet/ohje-hakusivu/48262/arvopaperien-luovutusten-verotus4/#3.2-pienet-luovutukset. Capital income rates: https://vero.fi/en/individuals/tax-cards-and-tax-returns/income/capital-income/. Selling shares: https://vero.fi/en/individuals/property/investments/selling-shares/.
End with one line: this is not tax advice, check the open points with Vero.
