# Knowledge mastery and practical learning standard

Status: owner-approved direction, effective on merge. Applies to all nine domains, curriculum proposals, new/revised lessons, assessment and session handoffs. This is a pedagogical standard, not a taxonomy change or a new competency scale.

## Learning design

Teach in Vietnamese, preserve English technical terms. Start with a concrete problem or question when useful, then explain the concept and why it matters, principles, mechanism/mental model, application and judgment. Distinguish definition, fundamental principle, design rule, mechanism, best practice, trade-off, anti-pattern and implementation; do not present a convention or vendor behavior as a universal law. Cite reliable references for consequential definitions; mark assumptions, disputes and limitations. Connect to canonical topics rather than duplicating chapters.

Be principle-driven and practice-oriented. Scale depth to importance and baseline. Do not lecture on every heading or impose a fixed theory/practice ratio. Use a worked example and an independent exercise or scenario for a substantive topic; a compact clarification may need only a direct explanation and example. For foundational topics, favor conceptual clarity; for implementation topics, favor design, execution, validation and troubleshooting. Use [Vietnamese banking cases](banking-context.md) by default, not only lending. Preserve transferability with a contrasting context when useful. Apply Embedded Business Learning (EBL) from the banking case guide: explain relevant business context, link canonical Domain 01 groups, and keep the technical learning objective primary. Business exposure is not Domain 01 mastery.

## Core Knowledge Requirements (CKR)

At domain and knowledge-group level, identify the small set of enduring concepts and principles, key dependencies and desired practical capabilities. Topic-level CKR must be explicit, measurable and classified before teaching or at session initialization for legacy lessons. The levels are importance categories, NOT L0–L5 proficiency ratings.

| Tier | Requirement | Expected evidence |
|---|---|---|
| Must Master | Retain and independently explain, distinguish, apply and reason about essential concepts/principles. Errors here materially undermine downstream work. | Unaided explanation and a realistic unseen case; counterexample/trade-off where applicable; delayed recall. |
| Must Understand | Understand purpose, mechanism, applicability and limitations; consult details when needed. | Explain and select a suitable approach in a familiar case. |
| Should Know | Recognize purpose and when to investigate. | Identify relevance and a path to learn more. |
| Reference Knowledge | Look up syntax, API, settings, vendor details, etc. | Locate and correctly use references when needed. |

Limit Must Master to truly indispensable items. Do not classify every detail as mandatory. For each Must Master item specify an observable mastery check, not merely a reading or memorization task. At domain/group level summarize and link topic requirements rather than copying them or claiming mastery from coverage.

## Mastery and evidence

Learning completion and mastery are distinct. Keep the existing four-axis rubric: Knowledge, Practical Skill, Ownership, Impact. Do not infer conceptual mastery from practical experience, job title or tool fluency; conversely, theory alone does not prove practice or ownership. Elicit baseline before teaching when assessing; target gaps instead of repeating mastered material. Check unaided explanation (what/why), distinctions, mechanisms and assumptions, examples/counterexamples, novel application, error diagnosis and trade-offs as relevant to each item. A polished answer after hints is coached evidence, not an independent pass. Mark untested items unverified, and record gaps rather than assign zero by default. An unresolved foundational gap blocks confirmation of Knowledge L3+ at that topic until independently checked; retain any existing confirmed rating until owner reviews new evidence. No automatic overall level or promotion.

Use item-level states: unverified, developing, demonstrated (independent check), retained (delayed independent check). A later failed check reopens the item as developing; preserve history. No self-rating checklist alone proves mastery. Record date, prompt/case, independence, outcome, gaps and next check in an authorized private record; public repo holds blank structures and generic requirements only. Owner confirms official assessments. A topic can remain studying/reviewed/consolidated independently of mastery status.

## Retention and reinforcement

For Must Master, default retrieval practice at approximately +1, +7, +30 and +90 days after independent demonstration (adapt to performance and schedule; not a mandated automation). Use short unaided questions, changed banking contexts and error diagnosis; avoid rereading-only reviews. If a check fails, reteach the gap and schedule a nearer check. At handoff note generic review actions and dependencies; keep actual personal outcomes and dates in authorized private records. Do not claim a review was scheduled or passed unless verified.

## Lesson readiness and legacy migration

Use [topic template](../templates/knowledge-topic.md), [session protocol](../learning/session-protocol.md) and [rubric](assessment-rubric.md). A new/revised lesson needs explicit CKR, clear principles, relevant worked case and exercise/check, limitations and references, with cross-domain links as appropriate. Curriculum proposals should identify domain/group essentials, realistic coverage and prerequisites. A short ad-hoc Q&A does not require a full lesson, assessment or progress change; capture durable clarifications according to [Knowledge Management](knowledge-management.md). Trivial Q&A does not require a repo write.

For existing lessons and active sessions, load this standard on next resume, declare provisional CKR and checks from existing content, use diverse cases, then update the lesson on its coordinated topic branch. Do not invalidate prior progress, retroactively rewrite historical handoffs or change official assessments without owner review. No new taxonomy IDs required for this standard.
