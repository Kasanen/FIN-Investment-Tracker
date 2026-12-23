---
name: "invest-import-trades"
description: "Compare the Export tab in the Investment tracker with Transactions and add the new trades and account fees. Use for /invest-import-trades."
---

# /invest-import-trades: add new trades from the export tabs

Sheet: "Investment tracker", spreadsheet ID YOUR_SPREADSHEET_ID (a placeholder: if it still says YOUR_SPREADSHEET_ID, ask the user once for the link to their Investment tracker, take the code between /d/ and /edit, and use that sheet for the whole chat; never use another sheet). This is a beta version that may contain bugs or errors: check numbers before the user acts on them. Use the Google Sheets connector. Read the "Plan for Claude" tab first. Claude is not a financial or tax adviser.

How it works: the user pastes a fresh export from one broker into the "Export" tab (clearing the old one first), then runs this skill. Nothing else reads those tabs. A trade counts only once it is a row in Transactions. Exports are cumulative, so most rows are already in Transactions: never add a row that is already there. This skill asks nothing before it has compared the tabs.

## 1. Read
Read Transactions!A1:H1000 and the used range of the Export tab. If the user also attached a CSV, treat it as the export. If the tab is empty and nothing is attached, tell the user in two lines to paste one broker's export into the Export tab starting at A1, and stop.

## 2. Recognise the broker and columns
Work out the broker from the header row and show the user your column mapping (date, security, ISIN, type, quantity, price, fees, currency, account) before writing anything. Known layouts:
- Trading 212: Action, Time (UTC), ISIN, Ticker, Name, No. of shares, Price / share, Gross Total, Currency conversion fee, with ID in column G. Numbers may use decimal commas. 
- Revolut: Date, Ticker, Type, Quantity, Price per share, Total Amount, Currency, FX Rate. Types like BUY - MARKET, SELL - MARKET, DIVIDEND.
- Nordnet: Finnish or English headers, decimal commas.
- Any other broker: map the columns by the header and ask if unsure.
Keep only buys, sells, dividends and account or service fees that are not part of a trade (at Nordnet the type contains PALVELUMAKSU). Ignore deposits, top-ups, withdrawals, interest and currency exchanges. If a tab holds IBANs or account numbers, tell the user to remove those columns; never copy them into Transactions.

## 3. Convert to Transactions rows
Columns: Date (yyyy-mm-dd), Account, Type (Buy, Sell, Dividend or Fee), Ticker or ISIN, Name, Quantity, Price (EUR), Fees (EUR).
- Fee: Date is the booking date (Kirjauspäivä at Nordnet), Ticker or ISIN stays empty, Name says what the fee is (for example "ETF monthly savings service fee" for ETF_KK SÄÄSTÖN PALVELUMAKSU), Quantity 1, Price 0 and the amount as a positive number in Fees. A fee needs no row on Prices or Genres.
- Account: use the labels already in Transactions (Trading 212, Revolut, and the Nordnet account labels). For a Nordnet account that is not there yet, ask the user which label to use.
- Ticker or ISIN: the ISIN. Trading 212 gives it. Revolut gives only a ticker: find the ISIN from existing Transactions or Prices rows with the same ticker or name (for example VUAA is IE00BFMXXD54, TSLA is US88160R1014). If you cannot match a ticker, list it and ask.
- Name: reuse the name already used for that ISIN in Transactions.
- Price (EUR) per share is a euro price. Trading 212: the euro amount of the trade (Gross Total, minus the conversion fee for a buy) divided by the shares, with the conversion fee in Fees. Revolut: a USD price divided by the FX Rate column (a EUR price stays as is), Fees 0.00 like the existing Revolut rows. Check that quantity times price plus or minus the fee equals the euro amount in the export, within a cent.
- Dividend: Revolut gives no share count, so use Quantity 1 and Price as the euro amount, like the existing Revolut dividend rows. Trading 212 and Nordnet: shares in Quantity and the dividend per share in Price.

## 4. Skip what is already there
A row from an export is already imported if Transactions has a row with the same date, account, type, ISIN, quantity (4 decimals) and price (2 decimals). If an export has two identical rows on one day, count them against the same number of identical rows in the sheet (two real trades can look the same). For Trading 212 the ID in column G also identifies a row.
- Account labels: if one broker has more than one label in Transactions (for example "Nordnet" and a longer Nordnet label), treat them as the same account when comparing.
- Rows written by /invest-add-trade (marked "Added by /invest-add-trade", or a Revolut type that ends in MANUAL) are normally already in Transactions. Compare them like any other row.
- Fees: a fee is already there if Transactions has a Fee row with the same date, account and amount. Count identical fees on one day, because two on the same day can both be real. The possible duplicate rule below does not apply to fees.
- Possible duplicate: if account, type, ISIN and quantity match but the date is up to 5 days apart or the price differs by up to 1 %, do not count the row as new. List it separately and ask.

## 5. Show and confirm
Show in the chat, per broker: how many export rows were read, how many are already in Transactions, and a table of the new rows (Date, Account, Type, Ticker or ISIN, Name, Quantity, Price EUR, Fees EUR). List any rows you could not convert. If nothing is new, say "Transactions is up to date" and stop. Otherwise ask one confirmation question: "Add these N rows to Transactions?" and wait.

## 6. Write and check
1. Append the confirmed rows at the bottom of Transactions in columns A to H only. Never write column I (one spill formula from I2). Make sure dates become real dates and read back to check.
2. New ISIN: add a row on Prices (A, B price, C date, E source: GOOGLEFINANCE <ticker> with a formula in B, or a URL for a fund) and a row on Genres (genre in column C; ask the user if unsure). Locale is fi_FI: ; between formula arguments, no decimal points inside formulas.
3. Read back Dashboard A1:G20: Unmapped = 0 and Holdings without a price = 0. Check the shares of the changed holdings in Holdings, and Realised for sales.
4. Do not change the Export tab.

Report: rows added per broker, rows skipped, new holdings, check results. Then suggest /invest-start to refresh prices and signals.
