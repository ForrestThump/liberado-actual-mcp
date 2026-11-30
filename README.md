# liberado-actual-mcp

A Rust MCP server for [Actual Budget](https://actualbudget.org), built with [turbomcp](https://crates.io/crates/turbomcp).

Exposes your budget data as MCP tools so Claude (or any MCP client) can query accounts, transactions, categories, spending patterns, and more.

---

## Tools

### Read tools

| Tool | Description |
|---|---|
| `list_accounts` | All accounts with current balances from `ACTUAL_DB_PATH` (may lag) |
| `list_live_accounts` | Live account balances from Liberado Budget REST |
| `get_transactions` | Transaction history from `ACTUAL_DB_PATH` with optional filters (see below) |
| `get_live_transactions` | Live transactions from Liberado Budget REST for one account or one category. For totals across categories use `live_spending`; for rows across categories use `budget_api_transactions_by_category` |
| `list_categories` | Category groups and categories |
| `list_payees` | Payee lookup. `search` (substring) and `prefix` are case-insensitive. `compact=true` returns id and name (`compact=1`). `limit` defaults to 100 (max 1000) and `offset` pages. `exclude_empty` defaults to true (`exclude_empty=1`) and drops empty-name transfer payees. Result is `{payees, total, returned, offset, limit, truncated, omitted_empty, compact, exclude_empty, applied}`. Live REST when configured, otherwise `ACTUAL_DB_PATH`. Params are forwarded on `GET /api/v1/payees`; an older server that ignores them or returns 400 is filtered here (`applied` is `client`) |
| `get_budget_month` | Budgeted vs. actual spending by category for a month, from `ACTUAL_DB_PATH` (allocation and carry are combined) |
| `get_live_budget_month` | Live month from Liberado Budget REST: allocation, carry, spent, and total budget kept separate |
| `monthly_summary` | Income, expenses, net savings per month over a range |
| `spending_by_category` | Expense totals grouped by category for a date range |
| `spending_by_payee` | Expense totals grouped by payee for a date range |
| `uncategorized_transactions` | Transactions with no category or reserved Uncategorized (excludes split parents) |
| `transactions_by_category` | Newest transactions whose category name matches a regex |
| `budget_api_uncategorized` | Same as uncategorized_transactions, live from Liberado Budget REST |
| `budget_api_transactions_by_category` | Rows for many categories in one call. `category_regex` is a regex, so `^(Rent\|Groceries\|Utilities)$` matches several categories. Prefer this over one `get_live_transactions` per category |
| `get_summary` | Coaching snapshot from Liberado Budget REST: on-budget cash, credit, loans, `next_target`, cashflow (`month`, `extra_cents`, `strategy`) |
| `list_loans` | Registered loans (balances, APR bps, min payments) from Liberado Budget REST |
| `loan_projection` | Avalanche/snowball payoff projection (`strategy`, `extra_cents`) |
| `live_spending` | Spending totals for many categories in one call (omit `categories` for every category, or pass a `categories` array). Prefer this over one `get_live_transactions` per category. Optional `category_group` and `group_by` (`category` default, `week`, or `day`). Excludes transfers and income. Includes the category group and a SimpleFIN `sync` object |
| `simplefin_status` | SimpleFIN link status from live REST (authoritative): configured, linked account names, `cursor_epoch`, and sync timestamps when the server sends them. Does not call sync or claim |
| `list_schedule_overrides` | Saved upcoming schedule rows, including hidden dismissals (`GET /api/v1/upcoming/schedules`). A cleared id is absent because clear deletes the row. Pure detections are not listed. Requires liberado-budget#44 |
| `upcoming` | Predicted bills and paydays from live REST. `expand=true` sends `expand=1` and returns every occurrence of every cadence in the horizon (`schedule_id`, `occurrence`; the row `id` is `schedule_id#date`). Omit `expand` and monthly or longer stays one next date, while weekly and biweekly still list every date in the horizon. Sum `mean_amount_cents` across rows, or read `horizon_amount_cents` once per `schedule_id`. If expand was requested and the server cannot expand, `expanded` is false and `expand_note` says to infer later dates of one-row schedules. `source` is `detected`, `override`, or `manual`. `confidence` is 0..1 for detections and 1 for overrides. Schedules key on `payee_id`. `stale`, `possible_duplicate_of`, and `duplicate_reason` come from the budget API when present; otherwise the same rename-twin rule is applied here (names match after ACH and transfer noise, same cadence, close due day, 15% amount, newer `last_date`). A missing `due_day` is not a pair. `schedule_warnings` lists those pairs. Hide a saved schedule with `dismiss_schedule_override`; delete one with `clear_schedule_override` |
| `get_credit_terms` | Credit terms for one account (id or name) from live REST (authoritative): `apr_bps` and `min_payment_cents` |
| `balance_history` | Month-by-month running account balance |
| `net_worth` | Total balance across all on-budget accounts |
| `get_rules` | Auto-categorisation rules with parsed conditions and actions. Edit one with `update_rule`; remove one with `delete_rule` |
| `refresh` | Re-download latest budget data from server (server mode only) |

### Write tools

Write tools require `LIBERADO_BUDGET_API_URL` pointing at a running [Liberado Budget](https://github.com/ForrestThump/liberado-budget) server. They modify budget data via REST rather than writing to the SQLite file directly.

Live REST tools (`list_live_accounts`, `get_live_transactions`, `get_live_budget_month`, `live_spending`, `simplefin_status`, `upcoming`, `get_summary`, `list_loans`, `loan_projection`, budget_api_*) are authoritative; ACTUAL_DB_PATH SQLite tools can lag; writes go through REST only.

That sentence is the MCP server description (`initialize` → `serverInfo.description`). When `LIBERADO_BUDGET_API_KEY` is set, every REST request sends it as `X-API-Key`. The key is not logged. A 401 names that variable.

| Tool | Description |
|---|---|
| `create_category` | Create an envelope category |
| `update_category` | Rename or hide a category |
| `create_payee` | Create a payee by display name |
| `rename_payee` | Rename a payee. Keeps the same payee id, so that payee's schedule stays put. A second payee id is a second schedule. Does not merge payees. Hide a leftover schedule with `dismiss_schedule_override`; let detection return with `clear_schedule_override` |
| `dismiss_schedule_override` | Hide a saved upcoming schedule (`DELETE /api/v1/upcoming/schedules/{schedule_id}`). Pass `schedule_id`, not an occurrence id (`schedule_id#date`). Detection stays suppressed. Requires liberado-budget#44 |
| `clear_schedule_override` | Delete a saved upcoming schedule (`POST /api/v1/upcoming/schedules/{schedule_id}/clear`) so detection can return. `removed` is false only when the row is already gone and detection still emits that id. A second clear of a manual-only schedule, and an unknown id, are 404. Requires liberado-budget#44 |
| `set_transaction_category` | Set one transaction's category |
| `set_transaction_payee` | Set one transaction's payee |
| `categorize_transactions` | Bulk-assign category; optional learn-from-payees |
| `create_payee_rule` | Create a payee-regex auto-categorisation rule. To change an existing rule, use `update_rule` |
| `update_rule` | Change one rule by id: optional new payee pattern, notes pattern, and/or category (id or name). Omitted fields stay |
| `delete_rule` | Delete one rule by id. Does not recategorize transactions already assigned |
| `apply_rules` | Re-run rules on uncategorized transactions |
| `set_budget_amount` | Set one category's monthly envelope allocation (`month`, `category` id or name, `amount_cents`) |
| `set_budget_allocations` | Set many allocations for a month (`[{category, amount_cents}, ...]`) |
| `copy_budget` | Copy allocations from `from_month` into `month` |
| `rollover_budget` | Carry leftover envelope balances from `from_month` into `month` |
| `import_csv` | Import a bank/card CSV (`account`, `format`, `csv` text or `inbox_file`) |
| `create_transfer` | Linked transfer between two accounts (`amount_cents`) |
| `pin_balance` | Back-adjust starting balance so ledger equals `balance_cents` |
| `set_credit_terms` | Write credit terms via live REST (authoritative). `apr_bps` is 0..=10000. Optional `min_payment_cents` must be >= 0; omit it to store no minimum |

Rules use `regex` by default (plain text matches as case-insensitive substring). Imports with no matching rule are assigned to the reserved **Uncategorized** category.

`update_rule` edits one rule by id from `get_rules`. Pass only what should change: `payee_regex`, `notes_regex`, and `category` (id or name, resolved the same way as `create_payee_rule`). `delete_rule` removes a rule by id. Category actions written by `create_payee_rule` and `update_rule` are `{"field":"category","op":"set","value":"<category id>"}`. A 400 (for example an invalid regex) or 404 from the budget API is returned as a tool error.

### Live reads vs the SQLite mirror

`list_accounts`, `get_transactions`, and `get_budget_month` read `ACTUAL_DB_PATH`. That file is often a lagging Syncthing mirror: it can omit writes the live server already has, and it can still list accounts the live server has removed. Live REST tools (`list_live_accounts`, `get_live_transactions`, `get_live_budget_month`, `live_spending`, `simplefin_status`, `upcoming`, `get_summary`, `list_loans`, `loan_projection`, budget_api_*) are authoritative; ACTUAL_DB_PATH SQLite tools can lag; writes go through REST only.

`get_live_transactions` sends `start_date` and `end_date` on `GET /api/v1/transactions`. Liberado Budget applies those bounds in SQL (`t.date >= start AND t.date <= end`). This server does not download an unfiltered page and filter it locally.

`get_live_budget_month` returns, per category:

| Field | Meaning |
|---|---|
| `allocation_cents` | This month's envelope assignment (`zero_budgets` only) |
| `carry_cents` | Rollover from prior months (`reflect_budgets` only) |
| `spent_cents` | Activity in the month (expenses are negative) |
| `budget_cents` | `allocation_cents + carry_cents` |

`set_budget_allocations` and `set_budget_amount` write `amount_cents` to the zero-budget row only. Reflect/carry rows are left alone. Pass the allocation. Folding leftover carry into `amount_cents` leaves the reflect row in place and double-counts it.

**Gap in ForrestThump/liberado-budget:** `GET /api/v1/budgets/{month}` does not return allocation and carry separately today. `categories[].budgeted_cents` and `envelopes[].allocated_cents` are `SUM(zero_budgets.amount) + SUM(reflect_budgets.amount)` (see `get_budget_month_sums_zero_and_reflect_allocations` in that repo's `src/domain/read.rs`). October 2026 Tithing was a $570.28 allocation plus $282.64 of September carry, and that endpoint reported $852.92. `get_summary` cashflow is one combined month figure and does not split them either. `get_live_budget_month` refuses that payload so the sum is not labeled as the allocation. It succeeds once the budget API adds `allocation_cents` and `carry_cents` on each category, or top-level `zero_budgets` and `reflect_budgets` arrays (`category_id` + `amount_cents`). Until then, do not copy `budgeted_cents` into `set_budget_allocations`.

Envelope amounts are integer cents. **Income categories store their target as a
negative value on the backend** (so `balance = budgeted + actual` holds with
Actual's sign convention). Pass a *positive* `amount_cents` to these tools; a
later readback via `get_budget_month` shows the negative target. Backend
rejections (e.g. unknown category, invalid month) are returned as MCP
invalid-params errors. Examples:

```json
{ "month": "2026-09", "category": "Groceries", "amount_cents": 50000 }
```

```json
{
  "month": "2026-09",
  "allocations": [
    { "category": "Groceries", "amount_cents": 50000 },
    { "category_id": "c-rent", "amount_cents": 150000 }
  ]
}
```

```json
{ "month": "2026-10", "from_month": "2026-09" }
```

Debt, coaching, and import tools also go through REST (`get_summary`,
`list_loans`, and `loan_projection` are live API reads). Account balances,
dated transactions, and the envelope month use `list_live_accounts`,
`get_live_transactions`, and `get_live_budget_month`. Money is integer cents.

`live_spending` totals a date range from `GET /api/v1/spending/by-category` or paged `GET /api/v1/transactions`. Weeks are Monday-start ISO weeks of the stored America/Chicago dates. Transfers and income are excluded, and the result includes a SimpleFIN `sync` object. `simplefin_status` reads `GET /api/v1/simplefin/status` and `GET /api/v1/simplefin/links` and does not call sync or claim. `upcoming` is `GET /api/v1/upcoming`. `expand=1` projects every cadence through the horizon. Without it, weekly and biweekly rows are already every date in the horizon, and monthly or longer stays one next date. `list_schedule_overrides`, `dismiss_schedule_override`, and `clear_schedule_override` are `GET`, `DELETE` (hide, the row stays), and `POST .../clear` (delete the row) on `/api/v1/upcoming/schedules`. Those three need the budget API from liberado-budget#44. `get_credit_terms` reads, and `set_credit_terms` writes, `/api/v1/accounts/{id}/credit-terms`.

`get_summary` is `GET /api/v1/summary` — the coaching snapshot agents should
use instead of curling accounts + loans + ranking rules. Optional `month`
(`YYYY-MM`; omitted → server current month), `extra_cents` (extra monthly
payment; default 0), and `strategy` (`avalanche` default, or `snowball`).
`on_budget_cash_cents` is open on-budget checking + savings. Credit cards stay
accounts (ledger-signed) and are **not** in `next_target` unless registered as
loans. Do not treat `net_worth` as cash. Cashflow is one month of income and
expenses; envelope allocation versus rollover carry is `get_live_budget_month`.

```json
{ "month": "2026-09", "extra_cents": 10000, "strategy": "avalanche" }
```

`loan_projection` takes `strategy` (`avalanche` default, or `snowball`) and
optional `extra_cents` (extra monthly payment; default 0). Full payoff schedule
stays there; `get_summary` only returns the first extra-cash target.

`import_csv` posts raw CSV — the REST API is `POST /api/v1/import/csv?account_id=&format=`
with a `text/csv` body, which is awkward as a JSON file upload, so the MCP
parameter is the CSV text itself (`csv`). `account` is id or name. `format` is
`auto` (default), `discover-card`, `discover-bank`, or `generic`. To import a
file already in the Liberado Budget import inbox, pass `inbox_file` (basename
only) instead of `csv`. After a Discover bank import, `statement_balance_cents`
is the suggested `pin_balance` target.

```json
{
  "account": "Checking",
  "format": "generic",
  "csv": "Date,Description,Amount\n2026-09-01,Coffee,-4.50\n"
}
```

```json
{ "account": "Checking", "inbox_file": "stmt.csv" }
```

```json
{
  "from_account": "Checking",
  "to_account": "Savings",
  "date": "2026-09-01",
  "amount_cents": 25000
}
```

```json
{ "account": "Checking", "balance_cents": 105000 }
```

### `get_transactions` parameters

| Parameter | Type | Description |
|---|---|---|
| `account_id` | string? | Filter to one account (omit for all) |
| `start_date` | string? | Earliest date, `YYYY-MM-DD` |
| `end_date` | string? | Latest date, `YYYY-MM-DD` |
| `limit` | integer? | Max rows returned (default 500, max 2000) |
| `min_amount_cents` | integer? | Minimum amount in cents, inclusive (negative = expense; e.g. `-5000` = -$50.00) |
| `max_amount_cents` | integer? | Maximum amount in cents, inclusive |
| `category` | string? | Exact match by category name or id (case-insensitive) |
| `payee` | string? | Partial match on payee name (case-insensitive) |
| `notes` | string? | Partial match on memo/notes text (case-insensitive) |

---

## Access modes

### Local mode (recommended)

Point directly at the `db.sqlite` file that Actual Budget maintains locally.

```bash
ACTUAL_DB_PATH=~/.actual/<budget-sync-id>/db.sqlite
```

The file path depends on how you run Actual Budget:

| Client | Default location |
|---|---|
| Desktop app (Linux) | `~/.config/Actual/<sync-id>/db.sqlite` |
| Desktop app (macOS) | `~/Library/Application Support/Actual/<sync-id>/db.sqlite` |
| `@actual-app/api` | `$ACTUAL_DATA_DIR/<sync-id>/db.sqlite` (default `~/.actual/`) |

Run the Actual Budget desktop app or `@actual-app/api` at least once to sync the budget locally, then point `ACTUAL_DB_PATH` at the resulting file.

### Server download mode

Downloads the budget file directly from your Actual Budget server.

> **Limitation**: only works if your budget uses *simple sync* (unencrypted, legacy storage format). Most modern Actual Budget installations use the CRDT full-sync format — see [ROADMAP.md](ROADMAP.md) for v2/v4 plans.

```bash
ACTUAL_SERVER_URL=http://your-actual-server:5006
ACTUAL_PASSWORD=yourpassword
ACTUAL_BUDGET_ID=your-budget-sync-id   # optional; uses first budget if omitted
```

---

## Running

### From source

```bash
cargo build --release
ACTUAL_DB_PATH=~/.actual/<sync-id>/db.sqlite \
BIND_ADDR=0.0.0.0:8000 \
./target/release/liberado-actual-mcp
```

### Docker

```bash
docker build -t liberado-actual-mcp .
docker run -p 8000:8000 \
  -e ACTUAL_DB_PATH=/data/db.sqlite \
  -v ~/.actual/<sync-id>:/data:ro \
  liberado-actual-mcp
```

---

## Claude Desktop configuration

```json
{
  "mcpServers": {
    "actual-budget": {
      "command": "/path/to/liberado-actual-mcp",
      "env": {
        "ACTUAL_DB_PATH": "/home/you/.actual/<sync-id>/db.sqlite"
      }
    }
  }
}
```

Or for a running HTTP server:

```json
{
  "mcpServers": {
    "actual-budget": {
      "url": "http://localhost:8000/mcp"
    }
  }
}
```

---

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `ACTUAL_DB_PATH` | Local mode | Direct path to the budget SQLite file |
| `ACTUAL_SERVER_URL` | Server mode | URL of your Actual Budget server |
| `ACTUAL_PASSWORD` | Server mode | Server password |
| `ACTUAL_BUDGET_ID` | Server mode | Budget sync ID (uses first if omitted) |
| `LIBERADO_BUDGET_API_URL` | Write tools and live REST reads | Base URL of Liberado Budget REST API (e.g. `http://127.0.0.1:8675`) |
| `LIBERADO_BUDGET_API_KEY` | No | When set, sent as `X-API-Key` on every Liberado Budget REST request. Not logged. A 401 says to check this variable |
| `BIND_ADDR` | No | Enables HTTP transport on this address; binary defaults to STDIO when unset (Docker image sets `0.0.0.0:8000`) |

---

## License

MIT
