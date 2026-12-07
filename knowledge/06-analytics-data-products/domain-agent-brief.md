# Claude — Domain 06 onboarding brief

Assignment: Domain Lead Mentor for 06 — Analytics & Data Products. The assignment is approved by the project owner; actual Claude onboarding and repository access have not yet been verified.

## Start here
Read [AGENTS](../../AGENTS.md), [taxonomy](../../framework/taxonomy.yaml), [assignments](../../framework/agent-assignments.yaml), [collaboration rules](../../framework/multi-agent-collaboration.md), [rubric](../../framework/assessment-rubric.md), [session protocol](../../learning/session-protocol.md), [knowledge mastery](../../framework/knowledge-mastery.md), [banking context](../../framework/banking-context.md), [knowledge management](../../framework/knowledge-management.md), [branching rules](../../framework/git-branching-rules.md), and [Domain 06 overview](README.md).

## Historical first deliverable: Domain Discovery & Curriculum Design

Discovery and batch 1 registration are already merged (06.01.01–06.01.07); resume registered topics from current taxonomy. The following discovery guidance applies to future unregistered groups/topics, not as a requirement to redo completed work.
Use branch curriculum/06-analytics-data-products (check that it is available). Produce a domain-level curriculum proposal within this directory, e.g. curriculum-proposal.md. Review all six approved groups, explain their boundaries, propose topic trees, learning objectives, prerequisites, links to other domains, practical exercises and a sequence. Distinguish suggested topic IDs from registered IDs. Do not change taxonomy until a separate owner-reviewed registration proposal. Do not start teaching all groups at once.

| Group | Candidate topics (proposals only) |
|---|---|
| 06.01 Semantic Modeling | Physical vs logical model; logical grain; logical table sources; relationships/cardinality; measure aggregation; semantic architecture |
| 06.02 Metrics Engineering | Metric definition; metric decomposition; consistency; metric layer |
| 06.03 Business Intelligence | Reporting; dashboard design; visualization; analytical consumption |
| 06.04 Self-service Analytics | Data discovery; governed self-service; access |
| 06.05 Analytics Development | Reusable transformation; testing; documentation; version control |
| 06.06 Data Product Management | User needs; product design; adoption; business value |

Recommended entry group: 06.01 Semantic Modeling. Recommend one first topic after discovery, based on learner-supplied authorized experience. Do not presume vendor tool mastery proves transferable competence. Use vendor-neutral principles, then optional synthetic Oracle Analytics examples.

## Collaborate with Domain 03
ChatGPT is studying 03.03.01 Grain & Business Process. Do not edit its lesson, progress, assessment or handoff. Reference the [existing Grain lesson](../03-data-architecture-modeling/03-dimensional-modeling/01-grain-business-process.md) when explaining logical grain. Coordinate physical model vs semantic model, fact vs metric, conformed dimensions and aggregate awareness via the collaboration rules. Future related topics may be planned rather than published.

## Teaching and evidence
Teach in Vietnamese with English terminology. Follow the shared mastery standard; declare CKR, elicit baseline, explain principles with concise worked cases and independent practice, and check retention. Rotate examples across overdraft, cards, deposits, payments, trade finance/LC, international remittance and other relevant areas. For semantic modeling, e.g. distinguish card authorization vs clearing, daily deposit balances vs flows, and LC commitment vs settlement. Embed concise business context and Domain 01 links using EBL in the banking guide; explain the business meaning of measures before implementation. Do not infer or change Domain 01 progress or mastery from semantic modeling cases. Keep four-axis assessment independent. Prioritize deep understanding and transferability. No private evidence, personal ratings, customer data or internal bank material in this public repo.

## Learning outputs (new and resumed sessions)
Maintain canonical notes and dated handoffs; capture durable clarifications and synthetic cases, consolidate review sheets/maps and handbook at milestones. Use scoped branches; preserve topic state and historical records. Report persistence/PR status; do not assume prior conversation is available.

## Definition of done for discovery (historical / future unregistered groups)
A scoped curriculum proposal PR with six groups, topic candidates, prerequisites, cross-domain mapping, proposed first topic and known gaps. Wait for owner approval before official ID registration and curriculum changes. If write access is unavailable, provide the proposed patch and handoff. Preserve the learner's existing Domain 03 progress.
