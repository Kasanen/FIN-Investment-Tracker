---
name: "invest-add-trade"
description: "Record a trade, dividend or account fee in the Investment tracker sheet. When started, first tell the user what details to send. Then add Transactions, Export tab, Prices and Genres rows and verify the Dashboard. Use for /invest-add-trade."
---

# /invest-add-trade: record a trade

Sheet: "Investment tracker", spreadsheet ID YOUR_SPREADSHEET_ID (a placeholder: if it still says YOUR_SPREADSHEET_ID, ask the user once for the link to their Investment tracker, take the code between /d/ and /edit, and use that sheet for the whole chat; never use another sheet). This is a beta version that may contain bugs or errors: check numbers before the user acts on them. Use the Google Sheets connector. Read the "Plan for Claude" tab first.

## When the skill starts
If the user has not already given the trade details, start your reply with these instructions (short, as a list) and wait:

- Send one line per trade with: date, account (Nordnet, Trading 212 or Revolut), type (Buy, Sell or Dividend), ticker or ISIN, name, quantity, price in EUR, fees in EUR.
- For a trade in another currency, use the euro amount the bank booked.
- For a dividend: quantity is the number of shares and price is the dividend per share.
- For an account fee that is not part of a trade (for example Nordnet's monthly savings fee): only the date, account, what it is for and the amount.
- You can paste several trades at once, or a screenshot or CSV row from the broker.
- Example: 2026-12-20, Trading 212, Buy, IE00B6R52259, iShares MSCI ACWI, 1.5, 106.80, 0.24
- If it is a new ticker, also tell me the genre (or say "suggest") and where its price comes from.

If some details are missing, ask for exactly those. Never guess.

## Steps
1. Read the last rows of Transactions. Append each new row at the bottom in columns A to H only. Never write column I: it is one spill formula from I2. Make sure dates become real dates and read back to check.
   For an account fee: type Fee, column D empty, the reason as the name, quantity 1, price 0 and the amount in Fees. Skip steps 2 and 3, then check that Returns shows it under account fees and that the Dashboard did not change.
2. If the Export tab holds an export from the same broker, add the trade there too (see "Export tab row" below).
3. If the ticker or ISIN is new: add a row on Prices (A ticker or ISIN, B price, C date, E source: GOOGLEFINANCE <ticker> with a formula in B, or a URL for a fund) and a row on Genres (genre in column C from the dropdown list; ask the user if unsure). Mind the fi_FI locale: ; between formula arguments, no decimal points inside formulas.
4. Read back Dashboard A1:G20. Unmapped must be 0, Holdings without a price must be 0, and the holding's shares and cost must match the trade. For a sale, also check Realised.
5. Keep IBANs and account numbers out of the sheet, also in the Account column of Transactions.

## Export tab row
The template has one Export tab, and it holds one broker at a time. Read its header row and its last rows first. If the tab is empty, or its header belongs to another broker, write nothing there and say so in the report. Otherwise write in the first empty row under the data. If the tab already has this trade (same date, ISIN or ticker, type and quantity), do not add it again. Find each column by its header, fill only what the user gave you, leave the rest empty and never invent an ID, account number or exchange rate. Amounts are in EUR. Read the row back.

- **Nordnet (Finnish headers):** Kauppapäivä trade date, Tapahtumatyyppi OSTO, MYYNTI or OSINKO, Arvopaperi name, ISIN, Määrä quantity, Kurssi price, Kokonaiskulut fees with EUR in the Valuutta after it, Summa total (negative for a buy, after fees) with EUR in the Valuutta after it, Tapahtumateksti "Added by /invest-add-trade". For a dividend, use Maksupäivä (payment date) instead of Kauppapäivä and put the amount before tax in Summa. If tax was withheld, add a second row with type ENNAKKOPIDÄTYS, price 0 and the tax as a negative amount.
- **Trading 212:** Action (Market buy, Market sell or Dividend), Time (UTC) as text, for example '2026-12-20 00:00:00+00:00, ISIN, Ticker if known, Name, Notes "Added by /invest-add-trade", No. of shares, Price / share, Gross Total (total booked, always positive), Currency conversion fee, and EUR in the currency columns.
- **Revolut (all text, decimal points, start each number with an apostrophe):** Date as text, for example '2026-12-20T00:00:00Z, Ticker (not the ISIN; ask if unknown), Type (BUY - MANUAL, SELL - MANUAL or DIVIDEND), Quantity, Price per share as EUR 19.01, Total Amount as EUR 223.20, Currency EUR, FX Rate '1. For a dividend, leave Quantity and Price per share empty.
- **Any other broker:** match the columns by header. If it is unclear which column is which, write nothing there and say so.

Clearing the tab and pasting a fresh export later removes these rows. That is fine: Transactions is the record that counts.

Report what was written and where (Transactions row, and Export tab row or why there is none), and the result of the checks. For a sale, mention the year's realised result and the 31 Dec deadline.
