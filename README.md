# Public Company Filing Deadlines

When is a US public company's report due, and was it filed on time?

The forms and rules of the U.S. Securities and Exchange Commission set a deadline for each periodic and ownership filing: 60, 75 or 90 days after fiscal year end for a Form 10-K, depending on the filer category; 40 or 45 days after quarter end for a Form 10-Q; four months for a Form 20-F; 90 or 180 days after plan year end for a Form 11-K; four business days after the event for a Form 8-K; ten days for a Form 3, two business days after the trade for a Form 4, 45 days after fiscal year end for a Form 5. A company that cannot file a 10-K, 10-Q, 20-F or 11-K on time may file a Rule 12b-25 notice within one business day and gain 15 calendar days (5 for a 10-Q). Rule 0-3 moves a deadline that falls on a weekend or holiday to the next business day. This MCP server and HTTP API compute these dates from the official text, one route per question.

Each answer gives the due date and, where the rule counts calendar days, the unadjusted date; the days left; every filer-category scenario when the category is unknown, with the earliest deadline applied; both texts and both dates when two official texts disagree, with the earlier date applied; caveats; and the official text cited, with its address, capture date and SHA-256 fingerprint. Deadlines from 2025 through 2028 are covered. The service does not read the content of a filing and does not compute penalties.

## Routes

| Route | Question |
|---|---|
| `form-10-k-due-date` | Due date of the annual report on Form 10-K |
| `form-10-k-filed-on-time` | Was a Form 10-K already on record filed on time? |
| `form-10-k-late-notice-and-extension` | NT 10-K notice deadline and 15-day extended 10-K date |
| `form-10-k-part-iii-deadline` | Last day to file Part III by proxy statement or 10-K/A (120 days) |
| `form-10-q-due-date` | Due date of a quarterly report on Form 10-Q |
| `form-10-q-filed-on-time` | Was a Form 10-Q already on record filed on time? |
| `form-10-q-late-notice-and-extension` | NT 10-Q notice deadline and five-day extended 10-Q date |
| `form-20-f-due-date` | Due date of a foreign private issuer's annual report on Form 20-F |
| `form-20-f-late-notice-and-extension` | NT 20-F notice deadline and 15-day extended 20-F date |
| `form-11-k-due-date` | Due date of an employee plan's annual report on Form 11-K |
| `form-11-k-late-notice-and-extension` | NT 11-K notice deadline and 15-day extended 11-K date |
| `form-8-k-due-date` | Four-business-day due date of a current report on Form 8-K |
| `form-3-due-date` | Due date of an insider's initial statement on Form 3 |
| `form-4-due-date` | Second-business-day due date of an insider's Form 4 |
| `form-5-due-date` | Due date of the annual statement on Form 5 |

Inputs are the dates you know (`period_end`, `event_date` or `transaction_date`) and, depending on the route, `cik`, `filer_category`, `erisa_plan`, `item` or `accession_number`. When a CIK is given and the route needs it, the service reads the company's recent EDGAR filings (form type, period, filing date and accession number only) to project a period end, read the filer category or judge a filing; otherwise it never calls EDGAR. The Form 3, 4 and 5 routes take a date given by the caller and never read or return the name or the filings of a person.

## How to call it

- MCP (streamable HTTP): `https://filing-deadlines.amacunia.fr/mcp`, fifteen paid tools named after the routes (`form_10_k_due_date`, `form_10_q_filed_on_time`, …; 0.005 or 0.01 USDC per call via x402 on Base) and `form_10_k_due_date_example` (free).
- HTTP: `GET https://filing-deadlines.amacunia.fr/v1/form-10-k-due-date?period_end=2026-12-31&filer_category=accelerated_filer` (x402, 0.01 USDC; free trial on this route: 3 calls per day). Every route is `GET /v1/<route>`.
- Free sample: `https://filing-deadlines.amacunia.fr/v1/exemple`.
- Machine-readable: `/llms.txt`, `/.well-known/x402`, `/openapi.json`, `/rules`, `/terms`.
- Paying client example: [`examples/pay_mcp.py`](examples/pay_mcp.py).

No account, no API key. Invalid input returns 400 and is never charged. No personal data is collected or returned.

## Disclaimer

Information only, not legal advice; it does not replace a securities lawyer. Not affiliated with or endorsed by the U.S. Securities and Exchange Commission or any U.S. government agency. The filer category that sets a deadline is the one determined at the end of the fiscal year, while EDGAR shows today's: pass `filer_category` when you know it. Always check the official rule text before acting. Terms of use: https://filing-deadlines.amacunia.fr/terms. Contact: contact@amacunia.fr
