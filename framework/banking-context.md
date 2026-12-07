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

## Embedded Business Learning (EBL) — cross-domain reinforcement of Domain 01

Every substantive banking case in any domain must include a compact business-context explanation, proportional to the topic and learner's familiarity. EBL is a teaching mechanism, not a new domain, topic, competency axis or parallel curriculum. Use the following five lenses as prompts; combine them in a short paragraph or table rather than forcing five headings:

| Lens | Question |
|---|---|
| Business Purpose | What customer or bank need does the product/process serve? |
| Business Lifecycle | What are the relevant actors, events, states and transitions? |
| Business Rules | What assumptions or rules determine valid behavior, scope, timing and amounts? |
| Business Data | Which entities, events, balances and relationships arise, and why? |
| Business Value | What revenue, cost, service, risk or control outcome matters? |

Cover the lenses relevant to the data problem, explicitly state important assumptions, and keep the main technical learning objective primary. For an unfamiliar product, give the minimum business primer needed to reason independently. For a familiar product, use a brief recap and focus on a new distinction or failure mode. Do not turn a technical lesson into a full banking-product chapter or require a separate exercise for every lens. Ad-hoc clarifications may remain brief.

### Canonical Domain 01 mapping

Link each substantive case to one or more relevant existing knowledge groups in [Domain 01](../knowledge/01-business-domain/README.md): 01.01 Business Model, 01.02 Business Processes, 01.03 Banking Products, 01.04 Financial Management, 01.05 Risk & Compliance, 01.06 Business Strategy. Use a registered topic ID only if confirmed in taxonomy; otherwise use the group ID and mark an unresolved topic as pending. Domain 01 owns canonical business concepts; the current domain owns its technical application. Do not duplicate canonical chapters or invent topic IDs.

At session handoff record the generic case area, business concepts reinforced, Domain 01 group/topic references and any unresolved business questions for future study. This is descriptive coverage, not evidence of Domain 01 mastery or completion. A technical exercise may reveal a business gap; route it to Domain 01 without modifying its progress, assessment or files. Actual personal gaps, evidence and check results belong only in authorized private records. Formal Domain 01 competency requires its own registered-topic assessment and owner confirmation.

### Worked example: credit card payment lifecycle (illustrative)

Purpose: a customer pays a merchant using a credit facility; the bank manages exposure, fees and repayment. Lifecycle: authorization may reserve capacity, clearing supplies financial details, posting records a balance movement, settlement transfers funds between parties, and subsequent reversals/refunds may change amounts. Actual sequence and rules depend on the issuer, scheme and implementation; do not treat authorization as proof of posting or assume a one-to-one relationship. Data: authorization event, clearing record, posting, settlement record, statement cycle and limit/balance snapshots. Value/control: reconcile financial movements and distinguish spending, outstanding exposure and available limit. Technical application: design event identity and idempotency (Domain 04) or define posted purchase metrics (Domain 06). Domain 01 links: 01.02, 01.03, 01.05. Unresolved product-specific rules are pending verification, not universal facts.

### Case diversity and progression

Use the existing catalogue as the shared pool rather than creating a second list. Rotate business areas and revisit a product from a different data or business lens when useful. A later Domain 01 session can use previous generic case references to consolidate concepts, compare products and target gaps; exposure in other domains does not automatically satisfy its CKR. For real Vietnamese regulatory, accounting or payment-scheme claims, verify authoritative current sources and effective dates or label the case as illustrative.
