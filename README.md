# Public Company Filing Deadlines

When is a US public company's report due, and was it filed on time?

The forms and rules of the U.S. Securities and Exchange Commission set a deadline for each periodic and ownership filing: 60, 75 or 90 days after fiscal year end for a Form 10-K, depending on the filer category; 40 or 45 days after quarter end for a Form 10-Q; four months for a Form 20-F; 90 or 180 days after plan year end for a Form 11-K; four business days after the event for a Form 8-K; ten days for a Form 3, two business days after the trade for a Form 4, 45 days after fiscal year end for a Form 5. A company that cannot file a 10-K, 10-Q, 20-F or 11-K on time may file a Rule 12b-25 notice within one business day and gain 15 calendar days (5 for a 10-Q). Rule 0-3 moves a deadline that falls on a weekend or holiday to the next business day. This MCP server and HTTP API compute these dates from the official text, one route per question.

Each answer gives the due date and, where the rule counts calendar days, the unadjusted date; the days left; every filer-category scenario when the category is unknown, with the earliest deadline applied; both texts and both dates when two official texts disagree, with the earlier date applied; caveats; and the official text cited, with its address, capture date and SHA-256 fingerprint. Deadlines from 2025 through 2028 are covered. The service does not read the content of a filing and does not compute penalties.

<!-- genere:debut -->
## At a glance

- **MCP endpoint (streamable HTTP):** `https://filing-deadlines.amacunia.fr/mcp`
- Service version: 0.1.0
- **Official MCP Registry:** `fr.amacunia/10-k-10-q-8-k-form-4-filing-deadlines`
- **Free sample:** https://filing-deadlines.amacunia.fr/v1/exemple
- **Docs for agents:** https://filing-deadlines.amacunia.fr/llms.txt and https://filing-deadlines.amacunia.fr/openapi.json
- Paid with the [x402](https://x402.org) protocol, USDC on Base. No account, no API key, no subscription.

## Tools

20 paid tools, 1 free tool.

| Tool | Price | What it does |
|---|---|---|
| `form_10_k_due_date_example` | free | Free sample: a real answer of form_10_k_due_date, computed on 2026-11-21 for the question {"period_end": "2026-12-31", "filer_category": "accelerated_filer"}; same shape as the paid tool. |
| `form_10_k_due_date` | 0.01 USDC (x402) | Use this when you need the date by which an annual report on Form 10-K must reach the Commission. |
| `form_10_k_filed_on_time` | 0.01 USDC (x402) | Use this when an annual report already exists and the question is whether it arrived in time. |
| `form_10_k_late_notice_and_extension` | 0.01 USDC (x402) | Use this when a company expects to miss its 10-K date and wants the Rule 12b-25 timetable: the last day for the NT 10-K notice (one business day after the report date) and the extended report date, fifteen calendar days after the report due date. |
| `form_10_k_part_iii_deadline` | 0.01 USDC (x402) | Use this when Part III (directors, executive pay, ownership) was left out of the 10-K for incorporation from the proxy statement. |
| `form_10_q_due_date` | 0.01 USDC (x402) | Use this when you need the Form 10-Q due date for fiscal quarters 1 to 3: 40 days after quarter end for large accelerated and accelerated filers, 45 for others, moved past weekends and holidays. |
| `form_10_q_filed_on_time` | 0.01 USDC (x402) | Use this when checking a quarterly filing after the fact. |
| `form_10_q_late_notice_and_extension` | 0.01 USDC (x402) | Use this when planning a late quarterly report. |
| `form_20_f_due_date` | 0.01 USDC (x402) | Use this when the issuer is a foreign private issuer filing its annual report on Form 20-F rather than a 10-K. |
| `form_20_f_late_notice_and_extension` | 0.01 USDC (x402) | Use this when a foreign private issuer may file its 20-F late. |
| `form_11_k_due_date` | 0.005 USDC (x402) | Use this when an employee stock purchase, savings or similar plan must file its annual report on Form 11-K. |
| `form_11_k_late_notice_and_extension` | 0.005 USDC (x402) | Use this when a Form 11-K for an employee benefit plan will not be ready by its 90- or 180-day deadline. |
| `form_8_k_due_date` | 0.005 USDC (x402) | Use this when a reportable event has happened and a current report on Form 8-K must follow. |
| `form_3_due_date` | 0.005 USDC (x402) | Use this when someone has just become an officer, director or ten percent holder and the initial ownership statement on Form 3 is due. |
| `form_4_due_date` | 0.005 USDC (x402) | Use this when an insider trade changes beneficial ownership and you must know the Form 4 deadline. |
| `form_5_due_date` | 0.01 USDC (x402) | Use this when the annual statement of changes in beneficial ownership, Form 5, has to be scheduled. |
| `schedule_13d_due_date` | 0.005 USDC (x402) | Use this when an acquisition takes a holder above five percent of a registered equity class and you need the initial Schedule 13D date. |
| `schedule_13g_due_date` | 0.005 USDC (x402) | Use this when a holder above five percent reports on the short-form Schedule 13G and you need the initial date. filer_type picks the rule: qualified institution, 45 days after the calendar quarter, or five business days after a month-end above ten percent; passive investor, five business days after the acquisition; exempt investor, 45 days after the quarter. |
| `company_filing_status` | 0.02 USDC (x402) | Use this when you have a company's CIK and want to know if it is up to date on its 10-K, 10-Q or 20-F reports. |
| `issuer_dossier` | 0.05 USDC (x402) | Use this when you review an issuer by CIK and want one call: name, SIC, state, tickers and filer category from its EDGAR record, the status of each periodic report due in the past 365 days (on time, late, Rule 12b-25 grace period, missing), and its periodic deadlines of the next 90 days, with rules and sources. |
| `company_filing_deadlines` | 0.02 USDC (x402) | Use this when you have a company's CIK and want all its upcoming periodic filing deadlines in one call: 10-K, 10-K Part III, 10-Q, 20-F and 11-K, as far as its EDGAR record allows, over the 365 days from as_of (default today). |

## Inputs

| Tool | Required | Optional |
|---|---|---|
| `form_10_k_due_date` | none | `cik`, `period_end`, `filer_category`, `free_trial` |
| `form_10_k_filed_on_time` | `cik` | `accession_number`, `period_end`, `filer_category` |
| `form_10_k_late_notice_and_extension` | none | `cik`, `period_end`, `filer_category` |
| `form_10_k_part_iii_deadline` | none | `cik`, `period_end` |
| `form_10_q_due_date` | none | `cik`, `period_end`, `filer_category` |
| `form_10_q_filed_on_time` | `cik` | `accession_number`, `period_end`, `filer_category` |
| `form_10_q_late_notice_and_extension` | none | `cik`, `period_end`, `filer_category` |
| `form_20_f_due_date` | none | `cik`, `period_end` |
| `form_20_f_late_notice_and_extension` | none | `cik`, `period_end` |
| `form_11_k_due_date` | `period_end` | `erisa_plan`, `cik` |
| `form_11_k_late_notice_and_extension` | `period_end` | `erisa_plan`, `cik` |
| `form_8_k_due_date` | `event_date` | `item`, `cik` |
| `form_3_due_date` | `event_date` | `cik` |
| `form_4_due_date` | `transaction_date` | `cik` |
| `form_5_due_date` | none | `cik`, `period_end` |
| `schedule_13d_due_date` | `acquisition_date` | `cik` |
| `schedule_13g_due_date` | `filer_type`, `event_date` | `ten_percent_date`, `cik` |
| `company_filing_status` | `cik` | `as_of`, `filer_category` |
| `issuer_dossier` | `cik` | `as_of`, `filer_category` |
| `company_filing_deadlines` | `cik` | `as_of`, `filer_category` |

Full argument descriptions: https://filing-deadlines.amacunia.fr/openapi.json and the MCP `tools/list` answer.

## HTTP routes

Every route is paid with x402 (HTTP 402, then retry with the payment).

| Route | Price | What it returns |
|---|---|---|
| `GET /v1/form-10-k-due-date` | 0.01 USDC | Due date of the annual report on Form 10-K |
| `GET /v1/form-10-k-filed-on-time` | 0.01 USDC | Timeliness verdict for a Form 10-K already filed |
| `GET /v1/form-10-k-late-notice-and-extension` | 0.01 USDC | NT 10-K notice deadline and 15-day extended 10-K date |
| `GET /v1/form-10-k-part-iii-deadline` | 0.01 USDC | Last day to file Part III by proxy statement or 10-K/A |
| `GET /v1/form-10-q-due-date` | 0.01 USDC | Due date of a quarterly report on Form 10-Q |
| `GET /v1/form-10-q-filed-on-time` | 0.01 USDC | Timeliness verdict for a Form 10-Q already filed |
| `GET /v1/form-10-q-late-notice-and-extension` | 0.01 USDC | NT 10-Q notice deadline and five-day extended 10-Q date |
| `GET /v1/form-20-f-due-date` | 0.01 USDC | Due date of a foreign private issuer's annual report on Form 20-F |
| `GET /v1/form-20-f-late-notice-and-extension` | 0.01 USDC | NT 20-F notice deadline and 15-day extended 20-F date |
| `GET /v1/form-11-k-due-date` | 0.005 USDC | Due date of an employee plan's annual report on Form 11-K |
| `GET /v1/form-11-k-late-notice-and-extension` | 0.005 USDC | NT 11-K notice deadline and 15-day extended 11-K date |
| `GET /v1/form-8-k-due-date` | 0.005 USDC | Four-business-day due date of a current report on Form 8-K |
| `GET /v1/form-3-due-date` | 0.005 USDC | Due date of an insider's initial statement on Form 3 |
| `GET /v1/form-4-due-date` | 0.005 USDC | Second-business-day due date of an insider's Form 4 |
| `GET /v1/form-5-due-date` | 0.01 USDC | Due date of the annual statement on Form 5 |
| `GET /v1/schedule-13d-due-date` | 0.005 USDC | Five-business-day due date of an initial Schedule 13D |
| `GET /v1/schedule-13g-due-date` | 0.005 USDC | Initial Schedule 13G date for institutional, passive and exempt holders |
| `GET /v1/company-filing-status` | 0.02 USDC | Which periodic reports of one company were filed on time, late or not at all, by CIK |
| `GET /v1/issuer-dossier` | 0.05 USDC | Identity, periodic filing status and next 90 days of deadlines of one issuer, by CIK |
| `GET /v1/company-filing-deadlines` | 0.02 USDC | All upcoming periodic filing deadlines of one company, by CIK |
| `POST /v1/watch` | 1 USDC | Watch the 10-K and 10-Q due dates of up to 25 companies for 90 days |

Free trial: 3 calls per day per caller with `free_trial=1` on `GET /v1/form-10-k-due-date`.

## Connect

**Claude Code**

```bash
claude mcp add --transport http filing-deadlines https://filing-deadlines.amacunia.fr/mcp
```

**Claude Desktop / claude.ai:** Settings, Connectors, *Add custom connector*, URL `https://filing-deadlines.amacunia.fr/mcp`.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "filing-deadlines": { "url": "https://filing-deadlines.amacunia.fr/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "filing-deadlines": { "type": "http", "url": "https://filing-deadlines.amacunia.fr/mcp" } } }
```

## Paying with x402

The paid tools follow the x402 MCP convention: the first call returns the payment requirements (scheme `exact`, network Base `eip155:8453`, asset USDC); the client signs a payment, puts it in the request `_meta` under `x402/payment`, and calls again. The payment is settled only if the tool succeeds.

A minimal Python client is in [`examples/pay_mcp.py`](examples/pay_mcp.py):

```bash
PAYER_PRIVATE_KEY=... X402_NETWORK=eip155:8453 python examples/pay_mcp.py https://filing-deadlines.amacunia.fr/mcp form_10_k_due_date '{"period_end": "2026-12-31", "filer_category": "accelerated_filer"}'
```
<!-- genere:fin -->

## Disclaimer

Information only, not legal advice; it does not replace a securities lawyer. Not affiliated with or endorsed by the U.S. Securities and Exchange Commission or any U.S. government agency. The filer category that sets a deadline is the one determined at the end of the fiscal year, while EDGAR shows today's: pass `filer_category` when you know it. Always check the official rule text before acting. Terms of use: https://filing-deadlines.amacunia.fr/terms. Contact: contact@amacunia.fr
