# Session protocol

1. Initialize from main and record commit SHA. Read AGENTS, taxonomy, rubric.
2. Choose topic ID, load lesson, previous handoff, progress, assessment; check prerequisites.
3. Elicit baseline understanding before teaching where possible. Teach concept → principle → trade-off → synthetic example → discussion.
4. Practice; record reasoning, test cases, feedback.
5. Assess four axes independently; unknown remains null. Record private evidence outside public repo.
6. Consolidate knowledge; distinguish sources and inferences.
7. Write a dated handoff with open questions and concrete next action.
8. Update topic-local progress (not_started, exploring, studying, reviewed, consolidated), propose assessment, open PR. Consolidated is not equivalent to mastery.

A new agent can resume using the ID, latest merged commit and handoff. Sessions may run independently on different topics, but no competing writes to the same topic without reconciliation.

## Multi-agent scope and onboarding
A domain lead begins with a curriculum proposal when the domain has not been decomposed; this is discovery, not a completed learning session. For normal study, choose one registered topic per session within a knowledge-group conversation. Read assignments, tracks and the collaboration rules. Check open PRs and active topic branches; record baseline commit and unique session ID. Do not edit another session's topic-local state. At exit, record cross-domain dependencies and references; preserve immutable historical handoffs. Owner approves merge; next agent resumes from merged state, or explicitly names an unmerged PR when necessary. Claude starts Domain 06 discovery without changing the Domain 03 pilot.
