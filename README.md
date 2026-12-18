# Guided Development

A Codex skill for developers who want to describe a whole product, steer one feature at a time and keep reviewing the code as delivery gets faster.

## Install

On a computer with Codex and its skill installer, send this instruction in a chat.

> Use $skill-installer to install https://github.com/Zeal29/guided-development/tree/main/guided-development

Then start with a request like this.

> Use $guided-development. I want a desktop library. Help me clarify why and what before choosing the implementation. Keep this discussion at the design stage.

For an existing project, ask the skill to resume from the project's handoff. You can say “zoom in on this write”, “zoom out on the UI”, “approve the design only” or “build and test the first feature”. Ordinary language works.

## How it works

When a decision is easier to see than describe, use [prototype discovery](guided-development/references/prototypes.md). Ask for alternatives, try your shortlist on the same task and combine the best parts. The chosen behavior becomes the basis for implementation and review.

The [ten steps](guided-development/SKILL.md) cover discovery, architecture, scoped delivery, tests, review and revision. [Zoom](guided-development/references/zoom.md) changes explanation depth per area. The [handoff](guided-development/references/continuity.md) keeps the next action and review position in the project. Installing the skill on another machine transfers the workflow. Bring the project and its private records separately to resume work.

## Maintaining the skill

Keep reusable rules here. Keep real project data, personal learning records and credentials elsewhere. Use the [scenarios](SCENARIOS.md) to review changes. Run the Codex skill creator's quick_validate.py on the guided-development folder. Review the staged files before publishing. Installed copies are snapshots. To update one, compare it to the new revision, preserve local edits and sync the skill folder deliberately.
