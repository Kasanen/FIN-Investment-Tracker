---
name: "invest-help"
description: "Show a short list of the Investment tracker commands, what each one does and when to use it, or explain one command. Read-only. Use for /invest-help."
---

# /invest-help: which command does what

This is a beta version that may contain bugs or errors. This skill only explains. Do not read or write the sheet, do not start another command, and ask the user nothing. Answer in plain words and keep it short.

## If the user typed only /invest-help
Show this table, then the two short parts under it.

| Command | What it does | When to use it |
|---|---|---|
| /invest-start | Refreshes prices and shows what could be sold or bought | Start of each month |
| /invest-give-money | Asks how much you want to invest and shows which genres to buy | When you have money to invest |
| /invest-add-trade | Records a trade you tell it about, on Transactions, and in the Export tab when it holds that broker's export | Right after a trade |
| /invest-import-trades | Compares the broker export you pasted with Transactions and adds what is missing, after you say yes | Every few months, for example to catch dividends |
| /invest-vero | Checks the yearly 1,000 EUR sales limit and shows tax basics. Over the limit with a net gain, it also suggests loss sales to offset it | Before and after a sale, and in December |
| /invest-get-started | Walks through the setup one task at a time | First time, or when something in the setup is missing |
| /invest-help | Shows this list | Any time |

**Typical month:** /invest-start, then /invest-give-money, then buy at your broker, then /invest-add-trade.

**Add or import?** /invest-add-trade is for trades you type in yourself. /invest-import-trades is for a whole export file pasted into the Export tab, one broker at a time. Using both is fine: the import skips trades that are already there and asks about near matches.

## If the user asked about something specific
- A command name: explain that command in 2 to 4 sentences: what it does, what it needs from the user, and what it changes in the sheet. /invest-start updates prices, /invest-give-money writes the amount on Investment plan, /invest-add-trade and /invest-import-trades add rows, /invest-get-started writes the setup answers, and /invest-vero and /invest-help change nothing.
- A goal (for example "I sold something" or "I got a dividend"): name the one command that fits and say in one sentence why.
- If a loaded command's own description differs from this list, trust the command's description and say that this list is out of date.

If the question is about what to buy or sell, or about tax, name the command that helps. Claude is not a financial or tax adviser: the user decides, and tax points go to Vero.
