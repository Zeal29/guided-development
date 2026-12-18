# Zoom by area

Treat learning and production as ends of a scale. Track the current level for each area of work. One developer can be at level 3 for familiar UI and level 1 for storage. A new project starts at 1. A new area or a long absence resets that area to 1. Use 30 days without substantive work in that area as a tunable starting point. A request for a refresher also resets it. Keep the decisions and learning history.

| Level | How to collaborate |
|---|---|
| 1 — Learn | Explain prerequisites, trigger, rule and boundary. Show one small change. Review one section at a time and invite an explanation in the developer's own words. |
| 2 — Guided | Deliver one behavior. Trace the important path, introduce unfamiliar terms and walk through a failure case. |
| 3 — Focused | Deliver one approved feature. Summarize routine work. Review changed contracts, core logic, risks and tests. |
| 4 — Production | Batch related work within the approved feature. Give a compact technical summary and a targeted code review before acceptance. |

## Decision rule

Reassess when instructions arrive. Track two independent signals in plain words with an example for each.

- **Understanding** — can the developer locate a decision, explain a tradeoff, predict a failure or transfer a term to a new case? A vocabulary list, fluent phrasing, silence or working software alone is weak evidence.
- **Alignment** — did the implementation satisfy the examples, pass relevant checks and receive actual developer acceptance? Passing tests alone cannot establish this.

At an accepted checkpoint with fresh evidence of both, automatically move one level toward production in that area and give one short reason. Advance at most once per checkpoint. With mixed evidence, hold. After a gap, a short walkthrough and demonstrated recall can count as a checkpoint if the developer confirms the previous decision still fits. Never award a global expertise score.

Zoom in immediately for a requested deep dive. For confusion, a wrong outcome or repeated corrections, move closer in the affected area, identify the precise mismatch and revisit why or what as needed. For unfamiliar or consequential changes such as deletion, inspect the risky section in detail regardless of level. A routine question or change of taste alone says little about skill. Honor explicit pacing requests within the review minimum. When a temporary deep dive ends, return to the prior area level unless new evidence warrants a change.

## Minimum at every level

Show a link to the decision-bearing code and relevant test or diff, trace one user action through it, state a failure case and the observed verification result or gap. Keep the review open until human feedback. Never treat pace as approval. If a developer says they have lost the thread, rebuild the map from the entry point before taking on more scope.
