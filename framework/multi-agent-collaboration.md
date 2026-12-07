# Multi-Agent Collaboration — Domain Ownership / Topic-based Learning

## Operating model
The learner owns direction, priorities, approval and evidence. A lead mentor is assigned to a whole domain, not a permanent exclusive owner. A conversation may cover a knowledge group; each learning session focuses on one registered topic. Agents are replaceable: Git, not conversation memory, is the canonical state.

Read [assignments](agent-assignments.yaml) and [tracks](../learning/tracks.yaml). Start with Domain 03 and 06. Domains 02 and 09 are planned, not activated. All other domains remain unassigned.

## Responsibilities
- Domain lead: discover the field, propose a detailed knowledge map, domain/group Core Knowledge Requirements, prerequisites and curriculum, teach and challenge, document topic progress, propose evidence-based assessment and review cross-domain links.
- Cross-domain reviewer: identify gaps, conflicting definitions and prerequisite risks; propose changes without overwriting another domain's work.
- Project owner: approve framework changes, topic registrations, merges, learning priorities and competency confirmation.
- Any authorized agent can take over from the latest merged state. Changing mentor does not reset topic progress.

## Canonical boundaries
| Shared concept | Canonical home / existing reference | Complementary perspective |
|---|---|---|
| Business process, physical fact grain | 03.03.01 | 06.01 logical grain and source selection |
| Fact and dimension | 03.03.02 | 06.01 semantic measures and dimension exposure |
| Star and snowflake | 03.03.03 | 06.01 logical relationships |
| Conformed dimensions | 03.03.04 | 06.01 cross-subject analysis |
| Fact additivity and aggregation | 03.03.05 | 06.01 semantic aggregation and 06.02 metric calculation |
| Analytical question and hypothesis | 02.01 / 02.02 | 06.02 reusable KPI definition; 06.06 product needs |
| Transformation patterns | 04.02 | 06.05 analytics development and testing |
| Access control and governance | 07.05 / 07.01 | 06.04 governed consumption |

These are boundaries for collaboration, not newly registered topics. Some referenced topics have no lesson yet. Link to a group or registered ID and mark missing material as pending; never invent a completed prerequisite. Explain the minimum needed in a lesson, then link the canonical topic instead of duplicating a full chapter. Where domain boundaries are ambiguous, record the question and propose a framework PR.

### Agreed ownership decisions (Domain 03 / 06, 2026-12-06)
Proposed by the Domain 03 lead in the PR #3 review and accepted by the owner with curriculum v0.2.

| Topic area | Domain 03 owns | Domain 06 owns |
|---|---|---|
| Grain | Stored fact grain (physical/business grain) | Logical grain |
| Dimensional design | Fact, dimension, star schema, conformed dimension | Exposure of dimensions and relationships in the semantic model |
| Aggregation | Measure additivity at fact level | Semantic aggregation rules, query resolution |
| Aggregates | Physical aggregate design | Aggregate navigation |
| Metrics | — | Business metric implementation |
| Specifications | Fact specification declares physical/business grain ([fact-design](../templates/fact-design.md)) | Semantic model specification declares logical grain and references the fact design ([semantic-model-spec](../templates/semantic-model-spec.md)) |

Aggregate design requires coordination: 03 decides what is stored, 06 decides how it is declared and navigated, and both confirm which queries may use it. Other domains: 06 owns semantic contracts for AI consumption, 08 owns AI application implementation, query generation, guardrails and AI evaluation. Regulatory business definitions stay in 01 (01.05); reporting implementation and correctness stay in 06. Open (not a blocker): how a semantic layer should handle partially conformed dimensions, revisited when 03.03.04 has a lesson.

## Git workflow and concurrency
Follow [Git Branching Rules](git-branching-rules.md) for all work types and [Knowledge Management](knowledge-management.md) for output locations and consolidation.
1. Fetch latest main; record its commit SHA. Read AGENTS, taxonomy, rubric, knowledge mastery, banking context, knowledge management, branching rules, assignments, tracks, and session protocol.
2. Domain discovery uses curriculum/DD-slug. Topic registration uses a dedicated framework PR; owner approves IDs before official lesson/progress files are created. Do not silently change existing IDs or top-level groups.
3. For study work use study/DD.GG.TT-slug (suffix only after coordination); use clarification, consolidation or fix branches for their scopes. One writer per topic at a time. Check open PRs before starting.
4. Keep changes scoped to the assigned domain/topic; cross-domain changes require a separate proposal or coordinated review. Do not change 03.03.01 when onboarding Domain 06.
5. Persist lesson material, topic-local progress, dated handoff and blank public assessment placeholder if appropriate. Never overwrite other proposals or historical handoffs. Use unique session IDs in filenames if several sessions occur on one day.
6. Review diff against latest main; reconcile changes, validate IDs, parent references, relative links, YAML syntax, CKR and practical case coverage for changed lessons, and absence of sensitive material. Open PR with scope, source notes, test results, known gaps and next action. No force push or auto-merge.
7. Owner merges or explicitly authorizes an agent to merge the scoped PR; next session resumes from the merged state. Until then, explicitly reference the unmerged branch/PR if needed.

## Privacy and capability boundaries
The public repository stores general knowledge, synthetic cases and non-sensitive learning state only. Private professional evidence and actual personal ratings remain in a separate authorized workspace. Never include bank internal materials, customer information, credentials or personal CV. A mentor assignment does not grant repository access; the owner must configure the relevant client's GitHub permissions. If an agent cannot write, it returns a proposed diff and handoff, not a false commit claim.

## Session exit
See [session protocol](../learning/session-protocol.md). Every substantive session leaves a canonical note update/reference and dated handoff; capture durable clarifications and milestone summaries per Knowledge Management. Report committed versus merged status. No session is considered persisted until a commit or handoff artifact is verified. No competence is confirmed merely because a lesson was studied. Use cross-domain references and explicit unresolved questions to preserve independent continuity.

## Shared pedagogical contract
All mentors load [knowledge mastery](knowledge-mastery.md) and [banking context](banking-context.md) from the latest merged main. Domain briefs may add domain-specific guidance but cannot override these standards. For a legacy lesson, apply the standard at next resume and migrate on a coordinated topic branch. Preserve existing IDs, historical handoffs and confirmed ratings. Ad-hoc cross-domain Q&A is allowed without creating topic state; route material gaps to the appropriate topic. Review coverage and vary banking products across sessions; do not duplicate canonical chapters. Embedded Business Learning (EBL), defined in the banking guide, is shared across all domains. Domain 01 owns canonical business knowledge; technical domains teach only relevant business context and retain generic case links. No cross-domain progress or competency updates from exposure. Route unresolved business questions to Domain 01 through handoff and future scoped work.
