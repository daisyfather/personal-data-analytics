# 01 — Source-to-Datamart Engineering

Status: initialized, not started.

## Objective

Build independent competency in turning source data into reliable banking datamarts using fictional examples. Work may run alongside PDA-BoK learning; no requirement to finish a domain first.

## Scope

- Business context and lifecycle (Domain 01).
- Two input patterns: ODS current-state tables and replicated change journals from operational systems. Validate actual source semantics, keys, timestamps, I/U/D, ordering and completeness rather than assuming a full CDC contract (Domain 04).
- State reconstruction, historical processing, deduplication, late changes, incremental loads and replay (Domain 04).
- Grain, business keys, fact/dimension, snapshots and temporal modeling (Domain 03).
- Metric definitions and semantic consumption (Domain 06).
- Reconciliation, idempotency, backfill and data quality checks.

## First session

Read the parent [Practice README](../README.md) and repository operating rules. Choose one synthetic Vietnamese banking case, define the business question and source contracts, then identify the smallest end-to-end deliverable. Ask the learner to reason about design before supplying implementation. Add artifacts only as needed; document assumptions, validation and next action. Refer back to canonical knowledge when gaps emerge; do not change PDA-BoK topic state automatically.

No production schemas, data, internal code or personal evidence may be committed. No implementation or assessment has been completed yet.
