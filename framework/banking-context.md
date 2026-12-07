# Vietnamese banking context — teaching case guide

Use realistic, fictional or synthetic banking scenarios across PDA-BoK. Prioritize Vietnamese commercial banking practices, but teach transferable data principles. Examples illustrate plausible processes, not the actual design or policy of a named bank. Do not expose customer data, internal schemas, systems, source code, pricing, thresholds or confidential rules. Explain terminology, assumptions, grain, time and currency semantics only as relevant. Regulatory or scheme-specific claims require current authoritative verification and effective dates; otherwise label the case illustrative and avoid claiming legal requirements.

## Case catalogue (rotate across topics and reviews)

| Business area | Plausible process / data entities | Useful analytical or engineering questions |
|---|---|---|
| Lending (retail/SME/corporate) | Application, facility, loan account, disbursement, repayment, collateral, daily outstanding | Process vs grain, delinquency, limits vs utilized amount, history, reconciliation |
| Overdraft | Current account, credit limit, utilization, daily balance, interest accrual | Available limit vs balance, intraday vs EOD, effective-dated limit, stock vs flow |
| Debit/prepaid cards | Card lifecycle, authorization, clearing, settlement, reversals, ATM/POS | Event deduplication, authorization vs posting, late events, channel analysis |
| Credit cards | Credit account, card, statement cycle, purchase, repayment, fees, installment | Statement vs transaction grain, billing vs posting dates, exposure, revolving balance |
| Letters of credit (LC) | Issuance, amendment, presentation, settlement, outstanding commitment | Lifecycle snapshots, amendments/history, contingent vs funded amounts, FX |
| Trade finance | Guarantee, documentary collection, import/export financing, fees, maturity | Document/process lineage, status transitions, fee metrics, reconciliation |
| International remittance | Payment instruction, messages, correspondent/beneficiary, FX, fees, settlement | Instruction vs message vs ledger entry; currency conversion, retries, timestamps |
| Domestic payments | Internal transfer, interbank transfer, QR, clearing, settlement, reversal | Idempotency, event-time vs business date, settlement reconciliation, fraud signals |
| Deposits/savings | Current account (CASA), demand savings, term deposits, rollover, early withdrawal | Balance vs transaction, maturity buckets, interest accrual, liquidity, historical product terms |
| Treasury/FX | FX trade, position, revaluation, settlement, rate snapshot | Multi-currency, valuation date/rate, market vs book measure |
| Customer/channel | CIF, segment, branch, digital onboarding, relationship, activity | Identity resolution, SCD, consent, cohort and attribution, governed self-service |
| Finance, risk and operations | GL entries, reconciliation, risk exposure, quality incident, batch SLA, access approval | Control totals, lineage, point-in-time data, monitoring, ownership, auditability |

## Selection rules

- For a substantive topic choose one primary case naturally suited to the concept; add a short contrasting case or an independent exercise from another business area when it clarifies transferability. Do not force irrelevant cases or every product into each lesson.
- Across a knowledge group, deliberately vary products, processes and perspectives; check recent cases before selecting the next one. Do not default to credit/loans repeatedly. Cover both retail and corporate banking, transactional and balance data, operational and management perspectives as relevant.
- State the business question, realistic source events/entities, minimal fictional data when useful, assumptions (business/booking/value date, currency, status, reversal, scope), and expected output or control. Include a failure mode and validation check when applicable.
- For unfamiliar banking products, briefly explain the business lifecycle before data design; do not assume all banks implement it identically. Distinguish authorization, settlement and accounting; funded and contingent exposure; balance and movement; amount and count; rates and money.
- Illustrate the same principle in a non-banking setting occasionally if useful for transfer. Vendor-specific examples are optional and must remain synthetic.
- For exercises, change product/context rather than repeating the worked answer. Use simplified numbers and label the simplification. No private evidence in public materials.

## Example: grain transfer across products

A loan disbursement is an event; a savings account EOD balance is a snapshot; a card authorization is not necessarily a posted purchase; an LC amendment is not a new LC issuance. A payment instruction can have multiple messages and ledger entries. Identify the business process first, declare the grain in business language, then select dimensions/measures and check duplicate/aggregation risk. This tests the same data principle without treating all products as loans.
