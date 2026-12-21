---
name: "offset-loss"
description: "After a sale with a gain, suggest a loss-making holding to sell as an offset, with a tax-avoidance warning, from the Investment tracker sheet. Use for /offset-loss."
---

# /offset-loss: suggest a loss sale to offset gains, and warn about tax avoidance

Sheet: "Investment tracker", spreadsheet ID YOUR_SPREADSHEET_ID (a placeholder: if it still says YOUR_SPREADSHEET_ID, ask the user once for the link to their Investment tracker, take the code between /d/ and /edit, and use that sheet for the whole chat; never use another sheet). This is a beta version that may contain bugs or errors: check numbers before the user acts on them. Use the Google Sheets connector. Read only: write nothing, record no trades (that is /add-trade) and ask the user nothing. Claude is not a financial or tax adviser: the user decides, tax points go to Vero.

The user's flow: first they sell a holding with a gain and record it with /add-trade, then they run this command to get a suggestion for a loss-making holding to sell as an offset, with a warning if the sale could look like tax avoidance. If the winning sale is not recorded yet, say so in one line and use the Sell rows of Holdings (column L) that the user names or that /start-invest showed as planned; otherwise use only Realised.

Never answer from memory or from numbers earlier in the chat: always read the sheet now.

## Step 1: read
1. Read the "Plan for Claude" tab (the Start here rows and the tax notes).
2. Read Realised A1:S60 (date sold in column A, proceeds in column E, gain or loss in the gain column; cost of a sale = proceeds minus gain), Holdings A1:N40 (F price, G market value, H gain/loss EUR, I gain/loss %, L signal, N genre), Holdings by broker A1:L40 (sell fee per position) and Transactions (all buys and sells, for the avoidance check).

## Step 2: the year's tax position (sales dated this year)
- Proceeds = sum of sale proceeds. Purchase price of what was sold = sum of (proceeds minus gain). Gains = sum of positive results. Losses = sum of negative results. Net = gains plus losses.
- Gains rule: if the year's sale price before fees (Realised column Q) is at most 1,000 EUR, gains are tax-free. Show the room left (column S).
- Losses rule (Vero): losses are not deducted at all if both the total purchase price (Realised column R) and the total sale price before fees (column Q) of everything sold in the calendar year are at most 1,000 EUR. Show both totals.
- Over 1,000 EUR of sale prices, the whole net gain is taxed (about 30 %), not only the part above the limit. A net loss is carried forward 5 years.
- If proceeds are at most 1,000 and the net gain is therefore tax-free, say that no offset is needed and stop after Step 2 (add the numbers). If the net is zero or negative, say so and stop.

## Step 3: offset candidates (only when a taxable net gain exists)
List up to 3 holdings with a loss (market value below cost), biggest loss in EUR first. For each:
| Position | Genre | Loss (EUR) | Loss % | Sell fee (EUR) | Tax saved (EUR) | Signal | Avoidance risk | Note |
Tax saved is about 30 % of the part of the loss that matches the net gain (the rest is carried forward). Show the candidate only if tax saved is larger than the fee. Include in the Note that selling it adds its purchase price to this year's total, and say whether that pushes the sale total over 1,000 EUR (a loss counts once either the purchase total or the sale total is over 1,000 EUR).

## Step 4: tax-avoidance warning (every candidate)
Rate each as High, Medium or Low and give the reason in a few words. There is no fixed rule, so this is only an estimate:
- High: the signal is Buy (the strategy would buy it back), or Transactions shows a buy of the same security in the 30 days before or after the planned sale, or the user said they plan to rebuy it.
- Medium: a very similar holding exists (same index or same genre theme, for example another S&P 500 fund) and the signal is Buy or Hold at a deep loss.
- Low: the signal is Hold, there is no recent buy and no near-identical holding.
For High, say clearly: do not buy it back soon after selling; a planned sell and rebuy of the same security can be treated as tax avoidance by Vero. Never suggest a rebuy as part of the plan.

## Step 5: close
One short line: trades must be done before 31 Dec, then record them with /add-trade. Tax rules are from the sheet notes: check them with Vero.