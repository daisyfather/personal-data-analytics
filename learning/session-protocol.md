# Session protocol

1. Initialize from main and record commit SHA. Read AGENTS, taxonomy, rubric, [knowledge mastery](../framework/knowledge-mastery.md) and [banking context](../framework/banking-context.md).
2. Choose topic ID, load lesson, previous handoff, progress, assessment; check prerequisites.
3. Elicit baseline understanding before teaching where possible. Declare topic CKR and checks (provisional for legacy lessons). Teach concept and principle → mechanism → worked synthetic Vietnamese banking case → trade-off/failure mode; adapt sequence and depth, avoid unnecessary theory. Rotate product areas.
4. Practice with an independent case or exercise; record reasoning, test cases, feedback and coaching vs independent evidence.
5. Assess four axes independently; unknown remains null. Record private evidence outside public repo.
6. Consolidate knowledge; distinguish sources and inferences. Identify Must Master gaps and retention checks (+1/+7/+30/+90 days by default, adaptive). Store actual personal check outcomes/dates privately.
7. Write a dated handoff with CKR coverage, case areas, open questions, generic review actions and concrete next action. No personal mastery outcomes in the public repo.
8. Update topic-local progress (not_started, exploring, studying, reviewed, consolidated), propose assessment, open PR. Consolidated is not equivalent to mastery.

A new agent can resume using the ID, latest merged commit and handoff. Sessions may run independently on different topics, but no competing writes to the same topic without reconciliation.

## Multi-agent scope and onboarding
A domain lead begins with a curriculum proposal when the domain has not been decomposed; this is discovery, not a completed learning session. For normal study, choose one registered topic per session within a knowledge-group conversation. Read assignments, tracks and the collaboration rules. Check open PRs and active topic branches; record baseline commit and unique session ID. Do not edit another session's topic-local state. At exit, record cross-domain dependencies and references; preserve immutable historical handoffs. Owner approves merge; next agent resumes from merged state, or explicitly names an unmerged PR when necessary. Claude starts Domain 06 discovery without changing the Domain 03 pilot.

## Ad-hoc clarification
Cross-domain questions may be answered directly without formal lesson structure, progress changes or assessment. Use practical examples as helpful, distinguish unresolved misconceptions and link to the canonical topic. Resume registered learning separately.
