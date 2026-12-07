# Git Branching Rules — multi-agent workflow

Status: owner-approved, effective on merge. Canonical naming and concurrency contract for all agents, new and resumed sessions. Owner approves merges; agents may execute merge only with explicit authorization for the scoped PR.

| Purpose | Pattern | Example |
|---|---|---|
| Approved baseline | main | main |
| Topic study | study/DD.GG.TT-slug | study/03.03.01-grain-business-process |
| Domain curriculum | curriculum/DD-slug | curriculum/06-analytics-data-products |
| Shared framework / registration | framework/slug | framework/06.01-topic-registration |
| Group/topic clarification | clarification/DD.GG-slug or clarification/DD.GG.TT-slug | clarification/03.03-grain-vs-primary-key |
| Cross-domain clarification | clarification/cross-domain-slug | clarification/cross-domain-semantic-layer |
| Group/domain consolidation | consolidation/DD.GG-slug or consolidation/DD-slug | consolidation/03.03-dimensional-modeling |
| Targeted correction | fix/scope-slug | fix/03.03.01-broken-reference |

DD/GG/TT are zero-padded existing IDs; dots preserve hierarchy. Use lowercase ASCII kebab-case slugs, no agent names, spaces or diacritics. Slash separates work type from scope; avoid nested branch prefixes that collide with Git refs. For collisions append unique session suffix (e.g. -20261207-s02) after coordinating; suffix does not grant a second writer. Existing branches retain names; no retroactive rename/delete. Names do not register topics.

## Scope and lifecycle

1. Fetch latest main and record SHA; read AGENTS, taxonomy, assignments, tracks, collaboration, mastery, banking context, knowledge management and session protocol. Check relevant open PRs and active branches; branch existence alone does not prove an active writer.
2. Pick narrowest work type/scope. Study edits topic note, synthetic case and topic-local state/handoff. Clarification edits its own note or coordinated canonical target; consolidation edits derived group/domain artifacts, not topic state. Curriculum proposes topics; framework changes shared standards/registration; fix changes only specified corrections. Separate unrelated work.
3. On resuming unmerged branch inspect diff, owner/session and status; coordinate continuation and reconcile latest main. Otherwise branch from latest main. One writer per topic/shared artifact; different names do not remove file overlap risks.
4. Commit coherent public-safe batches. PR records scope, base SHA, artifact paths, validation, gaps and next action. Compare with latest main before opening/merging; review changed files, IDs, links, YAML where changed, privacy and unintended state changes. No force push, direct main writes, unattended auto-merge or unapproved branch deletion.
5. Owner reviews and merges or explicitly authorizes agent to merge this PR. Verify PR head SHA and current base/mergeability before merge; if head/base changes reconcile and re-review. Verify result and report PR link, merge SHA, persisted files and limitations. If access unavailable return patch/handoff.
6. After merge resume other sessions from latest main. Do not reuse merged branches for unrelated work; do not delete historical branches without approval. Unmerged work is not canonical.

A knowledge-group conversation may span topics but each formal study branch is topic-scoped. Reuse coordinated open branches for related work instead of a branch per message. Batch related clarifications; consolidate across topics on consolidation branches. Taxonomy/rubric changes require dedicated owner-approved framework PR. No branch type bypasses privacy or review.
