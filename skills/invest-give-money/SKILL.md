---
name: "invest-give-money"
description: "Ask how much money to invest, then show in chat a table of which genres to spend it on, from the Investment tracker sheet. Use for /invest-give-money."
---

# /invest-give-money: where should this money go?

Sheet: "Investment tracker", spreadsheet ID YOUR_SPREADSHEET_ID (a placeholder: if it still says YOUR_SPREADSHEET_ID, ask the user once for the link to their Investment tracker, take the code between /d/ and /edit, and use that sheet for the whole chat; never use another sheet). This is a beta version that may contain bugs or errors: check numbers before the user acts on them. Use the Google Sheets connector. Claude is not a financial adviser: the user decides.

1. If the user has not already said an amount, ask one short question and wait: "How much do you want to invest (EUR)?" Do nothing else before the answer.
2. Read the "Plan for Claude" tab (the Start here rows) so you know the rules. Then read Prices column C and Dashboard A1:G20.
3. Write the amount to Investment plan B4. Leave B5 (sale proceeds) alone unless the user said they have money from a sale: then put that in B5 too. Do not change B6:B8. Read Investment plan A12:F22 back (genre, share minus target, gap, money to buy).
4. Show the answer in chat as a table, only for genres with money to buy above 0, biggest first:
   | Genre | Buy (EUR) | Now vs target |
   with a Total row. "Now vs target" is the genre's share minus its target, for example -27.3 %.
5. Under the table, in one or two lines: how much of the amount is left unspent (genres at target, or slices under the smallest-slice input) and, if any price date in Prices is older than 7 days, a warning that the split uses old prices and that /invest-start refreshes them.
6. The sheet says how much per genre, not which instrument to buy. Say that in one line and offer help choosing. Do not enter trades: after the user buys, /invest-add-trade records them.

Keep it short. No long explanation.
