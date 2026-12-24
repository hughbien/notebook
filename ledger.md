# Ledger

`ledger` is a minimalist, plain-text, command-line double-entry accounting tool. You keep your
financial data in a text file, and `ledger` reports on it (balances, registers, budgets, forecasts,
etc.).

## Double-Entry Accounting

- Every transaction moves money **from** one or more accounts **to** one or more other accounts.
  Nothing is created or destroyed — it just moves.
- Each entry must **balance to zero**: the amounts subtracted from source accounts must equal the
  amounts added to target accounts.
- Conventionally, all accounts fall under five top-level categories:
  - **Assets** - things you own that have value: cash, checking/savings balances, investments,
    property.
  - **Liabilities** - money you owe to others: credit card balances, loans, debts.
  - **Income** - money coming in from outside (salary, interest, gifts).
  - **Expenses** - money going out to pay for things (rent, food, bills).
  - **Equity** - your net worth, essentially "what you're worth." It's mainly used as the balancing
    entry when you first set up your ledger.
- Put together: `Assets − Liabilities = Net worth`, and `Income + Expenses = Cash flow`. Everything has to balance to zero across these five categories, since money
  never appears or disappears - it only moves between accounts.
- Signs can be confusing at first:
  - **Income** appears **negative** (money is drawn *from* "society" into your accounts).
  - **Expenses** appears **positive** (money leaves your accounts back to "society").
  - **Assets − Liabilities** = your net worth.
  - **Income + Expenses** = your cash flow (positive means you spent more than you earned).

## The Ledger File Format

A plain-text file where each entry starts with a date, optional status/code, and payee, followed by
indented account/amount lines:

```ledger
2004/09/29 * (100) Pacific Bell
    Expenses:Utilities:Phone    $23.00
    Assets:Checking             $-23.00
```

- `*` after the date = cleared; `!` = pending.
- `(CODE)` in parentheses = check/reference number.
- The last transaction's amount can be omitted - Ledger infers it so the entry balances.
- `(Account)` in parentheses = a **virtual** transaction (doesn't need to balance, for tracking money that
  hasn't moved yet).
- `[Account]` in brackets = a **balanced virtual** transaction (must balance with other bracketed lines).
- Other file directives: `= EXPR` (automated entry),
  `~ PERIOD` (recurring/budget entry),
  `!include`, `!account`/`!end`,
  `;` (comment),
`  Y` (default year),
  `P` (price history),
  `N` (skip pricing for a commodity),
  `D` (default commodity),
  `C` (commodity conversion).

## Basic Usage

```text
ledger [OPTIONS] COMMAND [REGEXPS...] [-- [REGEXPS...]]
```

- Options go before the command.
- Arguments after the command are regular expressions matched against **account names**.
- A `--` followed by more regexps matches against **payee names** instead.

### Common Commands

| Command | Purpose |
|---|---|
| `balance` (`bal`) | Summary totals per account |
| `register` (`reg`) | Line-by-line transaction listing with running total |
| `print` | Reformat/output entries as valid ledger text |
| `output` | Like `print`, but replicates a specific file exactly |
| `xml` | Output data as XML |
| `equity` | Print account balances as opening-balance entries (useful for archiving) |
| `prices` | Show commodity price history |
| `entry` | Quickly generate a new entry based on a similar past one |

## Common Examples

```sh
# Show top-level balances for all accounts
ledger bal

# Show balances excluding virtual transactions
ledger --real bal

# Show balances valued at cost basis instead of quantity
ledger --real -B bal

# Show all sub-account balances (not just top-level parents)
ledger --real -B -s bal

# Balance of one specific account (regex match)
ledger bal checking

# Balance of several accounts at once
ledger bal checking broker liab

# Full register (every transaction) for an account
ledger reg checking

# Register filtered by payee (everything after --)
ledger reg ^liab -- credit

# Net worth: assets vs. liabilities
ledger bal ^assets ^liab

# Cash flow: income vs. expenses
ledger bal ^exp ^inc

# Limit report to a date range
ledger -b 2004/10 -e 2005/01 bal

# Report using a named time period
ledger -p "last month" reg checking

# Monthly sub-totals of expenses, sorted by amount within each month
ledger -M --period-sort t reg ^expenses

# Only cleared transactions
ledger -C reg checking

# Show related (other side of) transactions
ledger -r reg ^expenses

# Compare actual spending against a budget (needs ~ period entries in file)
ledger --budget -M reg ^exp

# Show only unbudgeted expenses
ledger --unbudgeted -M reg ^exp

# Forecast future transactions using budget/period entries
ledger --forecast 'd<[2008]' -p yearly reg ^inc ^exp

# Running average (e.g., avg monthly food spend)
ledger -AM reg ^expenses:food

# Percentage of parent account (balance report only)
ledger -%s -S T bal ^expenses

# Sort balance report by absolute value of total, descending
ledger --sort -UT bal

# Only first/last N entries
ledger --tail 20 reg checking

# Custom output format string
ledger -F "%D %-20P %12t\n" reg checking

# Quick entry generation based on a similar past transaction
ledger entry 4/9 viva food 11.50 tips 2.50

# Export data as XML (for external tooling)
ledger xml > data.xml

# Archive old years: dump 2000-2001 entries to a separate file
ledger -f ledger.dat -b 2000 -e 2001 print > ledger-old.dat

# Convert archived years into an opening-balance entry for the current file
ledger -f ledger-old.dat equity > equity.dat
```

## Key Options Cheat Sheet

| Flag | Meaning |
|---|---|
| `-f FILE` | Use this ledger file (or set `LEDGER_FILE`) |
| `-b DATE` / `-e DATE` | Begin/end date filter (calculation) |
| `-p STR` | Report period (e.g. `monthly`, `"last oct"`) |
| `-c` | Only entries up to today |
| `-C` / `-U` | Cleared / uncleared only |
| `-R` | Real (non-virtual) transactions only |
| `-L` | Actual (non-automated) transactions only |
| `-r` | Show related transactions |
| `-s` | Show sub-account totals |
| `-n` | Collapse multi-line entries into one |
| `-B` / `-V` | Value by cost basis / current market value |
| `-A` / `-D` | Running average / deviation from average |
| `-S EXPR` | Sort by a value expression |
| `-d EXPR` | Display predicate (filters what's *shown*, not calculated) |
| `-l EXPR` | Limit predicate (filters what's *calculated*) |
| `-t EXPR` / `-T EXPR` | Custom value expression for amount/total columns |
| `-F STR` | Custom output format string |

Value expressions (used with `-t`, `-T`, `-l`, `-d`, `--sort`) support variables like `a` (amount),
`T`/`O` (totals), `d` (date), `l` (depth), regex matchers like `/account/`, `p/payee/`, `c/code/`,
and operators (`+ - * / & | ! < > = ?:`).
