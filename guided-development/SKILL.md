---
name: guided-development
description: Guide a developer who wants to describe a complete product, compare disposable prototypes, approve design decisions, and review AI-written features one at a time. Use for project kickoff, exploratory demos, feature planning, implementation and guided code review in this workflow. Skip for unrelated questions and ordinary edits outside it.
---

# Guided development

Start by reading the project's handoff and the relevant brief or code. Follow [continuity](references/continuity.md) to create or refresh a short project-local handoff. Keep project facts outside the reusable skill. Resume at the first unresolved decision. Preserve prior approvals within their scope.

Use [zoom](references/zoom.md) at kickoff, resumption and changes in area or understanding. Start close to the code. Adapt explanation and review depth per area. Zoom never changes authorization, verification quality or the review minimum.

Accept ordinary speech and partial instructions. Fill checklists from context yourself. Distinguish confirmed requirements, recommendations and open questions. Ask one consequential question at a time under a clear heading. Give a recommended answer and explain what it changes. Leave routine implementation choices to AI within the agreed boundaries.

## Project decisions

1. **Why.** Reflect the intended outcome in the developer's own vocabulary. Identify who benefits, the friction today, and why a change matters. If the goal is unclear ask what would become easier. For ambiguous speech, offer the plausible readings that would lead to different behavior, with a concrete consequence of each. Let the user combine or reject them. Never grade transcription or invent ambiguity. Carry forward answers already supplied.
2. **What.** Ask the developer to picture the finished feature. What does the person do first and what do they see next? Trace one normal path and one boundary. Cover identity, persistence, recovery and exclusions where relevant. Separate observed facts, confirmed decisions, recommendations and unknowns. Express acceptance as initial state, action and observable result. If the intent is clear but the experience is hard to describe, use [prototype discovery](references/prototypes.md) to clarify it. Skip experiments when discussion resolves the choice.
3. **Propose architecture.** Trace one action from UI to data and back. Name who owns each decision, interfaces, persistence and failure behavior. Give the simplest viable design, a meaningful tradeoff and ordered, independently demonstrable features. Explain prerequisites before using new terms.
4. **Confirm direction.** Ask the developer to confirm or revise user behavior, data ownership, major dependencies and scope of the first feature. Derive decisions from prose. Record exactly what was accepted. Design approval alone covers design. Accept combined design and build directions when explicit.

## Repeat per feature

Reopen [prototype discovery](references/prototypes.md) whenever a specific uncertainty arises, including during review or teaching. Resume at the affected decision. Separate permission to explore from approval to change the product.

5. **Agree on the feature.** State one user action, expected outcome, boundary example, failure behavior, excluded work, likely files and verification plan. Identify what must stay unchanged. Wait for build direction if it has not already been given. A full product description provides context for this step.
6. **Implement.** Deliver the smallest useful end-to-end change. Handle routine choices, corrections and retries within scope. Return to the affected decision if evidence requires changing the agreed behavior, data contract or scope. Preserve unrelated work.
7. **Verify.** Map each acceptance example to a check. Automate business rules and regressions, exercise risky integrations and inspect visible behavior. Use isolated test data and deterministic failures. Run applicable build, formatting and test commands. Fix failures and rerun. Report evidence, commands and unverified cases honestly.
8. **Guide review.** Start with the observable result and one action trace. Link the exact files and symbols in reading order. Review one important section at a time, including why each decision happens, state changes and failure paths. Inspect business rules, writes, permissions and error handling closely. Summarize familiar boilerplate. Pause for the developer's review before advancing to the next section. A passing test never implies human acceptance.
9. **Resolve and accept.** Ask whether the behavior, code and evidence meet expectations. For a change request, record the affected criterion, revise, rerun checks and show the difference. Keep unresolved findings visible. Record acceptance only from the developer. Continue to another feature only when directed.
10. **Improve and resume.** Update the handoff at meaningful checkpoints. After each lesson, feature or milestone, assess outcomes and friction using the continuity guide. Propose the smallest useful adjustment or keep the current rules. Confirm reusable changes before revising the shared skill.

## Control and learning

For each checkpoint, show the current decision and missing input only. Accept natural directions such as “approve the design only”, “build the filter and test it”, “show me the write path”, “revise the empty state”, or “accept this feature and plan the next one”. Do not require memorized commands. Never infer deployment, publication or destructive permission from feature approval.

In a learning project, follow its teaching sequence alongside delivery. Keep learning progress separate from product acceptance. In production, use the same decision points without teaching exercises unless requested.
