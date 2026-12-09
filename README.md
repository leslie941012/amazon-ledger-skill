# amazon-ledger-skill

Build a monthly Amazon ledger for the accountant, from the store's backend data.

## What it does

- Builds the ledger from the template workbook (three sheets: sales, settlements, fees), keeping its sheets and headers exactly as they are.
- Pulls orders, Finances events, fulfilled shipments and settlements through Amazon's backend APIs (SP-API).
- Applies the commission, refund and net-return rules, exchange-rate and settlement rules, and reconciles the fee sheet against the monthly summary report by basis.
- Records every change in a change log and requires an independent review before delivery.

## Basis rules

- Sales book by ship date, refunds by refund date, fees by fee date — all in site local time.
- Backend data governs; your ERP is reference only.
- No amount movement or transaction may be omitted.
- The refund column holds net product refunds only; tax and shipping refunds are Amazon pass-through, not company money.
- Quarterly and annual ledgers use one consolidated workbook covering the whole period.

## Files

- `amazon-ledger-skill/SKILL.md` — the skill.

## How to use

Copy `SKILL.md` into your agent's skills folder. If your agent needs frontmatter (for example, DSH), add a header with `name: amazon-ledger-skill` and a `description:` at the top; the body stays as-is.

## Scope

This skill builds the ledger. It is read-only unless the user approves an exact change, and it never uses an Amazon write API. Fields the backend cannot supply are left blank for the user to fill from their ERP.
