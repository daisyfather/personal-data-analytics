# Knowledge Management — learning outputs and knowledge capture

Status: owner-approved, effective on merge. Applies to all nine domains, new and resumed sessions, including cross-domain Q&A. Every substantive learning session leaves a reusable knowledge artifact. Git is the canonical store for public-safe knowledge, not the conversation transcript.

## Output types and canonical locations

| Output | Canonical location | Purpose |
|---|---|---|
| Knowledge Note | Existing taxonomy-linked topic lesson under knowledge/ | Living, consolidated concepts, principles, reasoning and examples; no duplicate notes file for the same topic. |
| Learning Journal / Session Handoff | learning/sessions/DD.GG.TT/YYYY-MM-DD-session-slug.md | Append-only public-safe summary, sources, coverage, decisions and next action. Personal reflection and results stay private. |
| Concept Clarification | learning/clarifications/YYYY-MM-DD-scope-slug.md when no coordinated canonical edit is appropriate | Durable question, distinction, answer, assumptions, source and routing status; integrate into canonical note when approved, then link rather than maintain two answers. |
| Practical Case | Inline in topic note by default; cases/topic-id-slug.md under its knowledge group when substantial or reusable | Synthetic worked scenario, inputs, reasoning, validation and failure modes; link from topic note. |
| Review Sheet / Knowledge Mindmap | review-sheet.md and mindmap.md in knowledge-group directory | Must Master retrieval prompts, distinctions, cross-topic map and canonical links; no personal scores. |
| Domain Knowledge Handbook | handbook.md under existing domain directory | Navigation, consolidated essentials, connections and review guidance; not a copy of all lessons. |

Use existing taxonomy paths and IDs; if a registered topic lacks a path, coordinate publication and taxonomy path update through owner-approved workflow. Do not invent IDs or duplicate authoritative definitions. Group/domain summaries are derived views. Create files only as needed. Public repo must not contain actual assessments, identifiable reflections, internal bank data or transcripts. Use an authorized private store for personal journals, evidence, outcomes and recall dates; if unavailable, deliver privately in chat without claiming persistence.

## Capture and consolidation

- During teaching: capture durable definitions, first principles, mental models, distinctions, corrections, trade-offs, counterexamples, synthetic Vietnamese banking cases and EBL links as they emerge. At a meaningful checkpoint or before changing topic, prepare/update the artifact; do not wait for an entire domain to finish. Batch related changes, not a PR for each message.
- At substantive session exit: create/update the canonical topic note with verified reusable content (or explicitly reference unchanged note with reason), plus a dated immutable handoff using the session template. Include CKR and retrieval prompts. Report what is committed, pending PR, merged, chat-only or not captured. If no write access, provide copyable Markdown/patch; do not claim persistence.
- At topic consolidation: ensure the note has definitions, principles, mechanisms, distinctions/misconceptions, practical cases, limitations, CKR, retrieval prompts and references. Separate worked answers from independent checks. Consolidation is not verified mastery.
- At group consolidation: create/update review sheet and compact knowledge map (Markdown or Mermaid); link registered topics, mark missing coverage, avoid repeating whole notes.
- At domain consolidation: create/update handbook with navigation, essential cross-group principles, practical applications and open coverage. Optional PDF/Word export on request; Markdown remains canonical.
- Periodic or owner-requested review: reconcile contradictions and duplicates, repair links, mark superseded content. Keep historical handoffs immutable. No scheduled automation implied.

## Ad-hoc clarification workflow

Answer directly without formal lesson/assessment. Capture material misconceptions, durable distinctions, principles and reusable design/case insights. Trivial questions need no artifact. Prefer canonical topic note when coordinated with its writer; otherwise create standalone clarification with existing topic/group links or pending mapping and scoped PR (batch related items). A clarification is not a registered topic and must not change progress/assessment. Once integrated retain a short redirect/status and historical question, link canonical answer rather than duplicate normative text. Never modify another agent's active topic without coordination.

## Definition of done

Use [topic template](../templates/knowledge-topic.md), [session handoff](../templates/learning-session.md), [clarification template](../templates/concept-clarification.md), [review sheet template](../templates/review-sheet.md) and [branching rules](git-branching-rules.md). Write Vietnamese with English technical terms, Markdown tables, code and Mermaid as useful. Distinguish sourced facts, assumptions, proposals and open questions. Link references; never invent evidence or inaccessible historical content. Exit includes verified artifact paths, branch/PR or fallback, privacy check, status and next action. Do not claim merge unless GitHub confirms.

## Legacy adoption

At next resume fetch latest main, read this standard, load lesson, progress, assessment and handoffs. Recover only useful content actually available in conversation/authorized sources; identify missing detail. Consolidate progressively on scoped branches; do not reset progress/competence, rewrite historical handoffs, bulk migrate unrelated topics or silently rename paths. Existing notes are the starting point.
