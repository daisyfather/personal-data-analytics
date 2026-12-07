# Session protocol

1. Initialize from main and record commit SHA. Read AGENTS, taxonomy, rubric, [knowledge mastery](../framework/knowledge-mastery.md) [banking context](../framework/banking-context.md), [knowledge management](../framework/knowledge-management.md) and [branching rules](../framework/git-branching-rules.md).
2. Choose topic ID, load lesson, previous handoff, progress, assessment; check prerequisites.
3. Elicit baseline understanding before teaching where possible. Declare topic CKR and checks (provisional for legacy lessons). Teach concept and principle → mechanism → worked synthetic Vietnamese banking case → trade-off/failure mode; adapt sequence and depth, avoid unnecessary theory. Rotate product areas. Embed a concise business primer using EBL from the banking guide, link relevant Domain 01 groups, and keep the current topic primary.
4. Practice with an independent case or exercise; record reasoning, test cases, feedback and coaching vs independent evidence.
5. Assess four axes independently; unknown remains null. Record private evidence outside public repo.
6. At meaningful checkpoints and exit capture reusable insights, corrections and cases in canonical note (or reference unchanged note with reason). Consolidate knowledge; distinguish sources and inferences. Identify Must Master gaps and retention checks (+1/+7/+30/+90 days by default, adaptive). Store actual personal check outcomes/dates privately.
7. Write a dated handoff with CKR coverage, case areas, generic business concepts reinforced and Domain 01 references/pending business questions, open questions, generic review actions and concrete next action, artifact paths, branch/PR and capture status. No personal mastery outcomes in the public repo.
8. Never update Domain 01 state merely because a case covered business concepts. Update topic-local progress (not_started, exploring, studying, reviewed, consolidated), propose assessment, open scoped PR. Report committed/merged/chat-only outputs and blockers. At topic/group/domain milestones update note, review sheet/map or handbook per Knowledge Management. Consolidated is not equivalent to mastery.

A new agent can resume using the ID, latest merged commit and handoff. Sessions may run independently on different topics, but no competing writes to the same topic without reconciliation.

## Multi-agent scope and onboarding
A domain lead begins with a curriculum proposal when the domain has not been decomposed; this is discovery, not a completed learning session. For normal study, choose one registered topic per session within a knowledge-group conversation. Read assignments, tracks and the collaboration rules. Check open PRs and active topic branches; record baseline commit and unique session ID. Do not edit another session's topic-local state. At exit, record cross-domain dependencies and references; preserve immutable historical handoffs. Owner approves merge; next agent resumes from merged state, or explicitly names an unmerged PR when necessary. Claude resumes registered Domain 06 topics from main; discovery applies only to unregistered topics. Do not change the Domain 03 pilot during Domain 06 work.

## Ad-hoc clarification
Cross-domain questions may be answered directly without formal lesson structure, progress changes or assessment. Use practical examples as helpful, distinguish unresolved misconceptions and link to the canonical topic. Capture durable clarifications per Knowledge Management, with canonical links or pending mapping; no automatic topic-state edits. Resume registered learning separately.

## Resume and migration
For old sessions load latest main and existing artifacts before teaching; recover useful prior content only when available, preserve historical handoffs and official ratings, and disclose gaps. Do not reset or bulk migrate.
