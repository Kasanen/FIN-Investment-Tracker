---
name: "add-trade"
description: "Record a trade in the Investment tracker sheet. When started, first tell the user what details to send. Then add Transactions, Prices and Genres rows and verify the Dashboard. Use for /add-trade."
---

# /add-trade: record a trade

Sheet: "Investment tracker", spreadsheet ID YOUR_SPREADSHEET_ID (a placeholder: if it still says YOUR_SPREADSHEET_ID, ask the user once for the link to their Investment tracker, take the code between /d/ and /edit, and use that sheet for the whole chat; never use another sheet). This is a beta version that may contain bugs or errors: check numbers before the user acts on them. Use the Google Sheets connector. Read the "Plan for Claude" tab first.

## When the skill starts
If the user has not already given the trade details, start your reply with these instructions (short, as a list) and wait:

- Send one line per trade with: date, account (Nordnet, Trading 212 or Revolut), type (Buy, Sell or Dividend), ticker or ISIN, name, quantity, price in EUR, fees in EUR.
- For a trade in another currency, use the euro amount the bank booked.
- For a dividend: quantity is the number of shares and price is the dividend per share.
- You can paste several trades at once, or a screenshot or CSV row from the broker.
- Example: 2026-12-20, Trading 212, Buy, IE00B6R52259, iShares MSCI ACWI, 1.5, 106.80, 0.24
- If it is a new ticker, also tell me the genre (or say "suggest") and where its price comes from.

If some details are missing, ask for exactly those. Never guess.

## Steps
1. Read the last rows of Transactions. Append each new row at the bottom in columns A to H only. Never write column I: it is one spill formula from I2. Make sure dates become real dates and read back to check.
2. If the ticker or ISIN is new: add a row on Prices (A ticker or ISIN, B price, C date, E source: GOOGLEFINANCE <ticker> with a formula in B, or a URL for a fund) and a row on Genres (genre in column C from the dropdown list; ask the user if unsure). Mind the fi_FI locale: ; between formula arguments, no decimal points inside formulas.
3. Read back Dashboard A1:G20. Unmapped must be 0, Holdings without a price must be 0, and the holding's shares and cost must match the trade. For a sale, also check Realised.
4. Keep IBANs and account numbers out of the sheet.

Report what was written and where, and the result of the checks. For a sale, mention the year's realised result and the 31 Dec deadline.