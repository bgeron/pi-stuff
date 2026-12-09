---
name: develop-skill
description: "Use when creating a new skill with the user: investigate sources, agree scope through questions, write concise guidance, and commit for review before installation. Not for improving existing skills."
---

# Develop a skill

## Investigate, then agree scope

1. Use what the conversation already establishes. Ask early which repository/directory should hold the skill and where it should be installed; `pi-stuff` and `pi-my-extensions` may both exist. Source location and activation are separate decisions. Do not assume either.
2. Do preliminary investigation before discussing detailed scope. Prefer **librarian** and original Git repositories; use Kagi when relevant. Read the chosen repository's instructions and skill conventions. Check relevant versions rather than assuming upstream main matches the user's environment. Do not edit shared reference checkouts.
3. Briefly report findings, then ask for missing details: purpose and trigger, boundaries, desired depth, and unresolved preferences. Ask clear, concrete questions without making assumptions or drafting the skill yet. Put questions together in a completed assistant response and **wait for answers**, so the user can use `/answer`. Skipped questions are not approval. Do not re-ask settled questions.

Draft only once scope is agreed. A request limited to research or refinement is not permission to implement.

## Write concise guidance

- Follow the destination's layout. Give `SKILL.md` a name and a concise description explaining what it does and when to load it.
- Keep the body very concise, prioritizing actionable workflow, user preferences, and non-obvious pitfalls. Brief general explanations or tutorials are fine when useful.
- Point consuming agents to **librarian**, original repository URLs, and useful entry-point paths for details. Do not duplicate upstream files into the skill folder.
- Add supporting Markdown only when topic complexity and the agreed depth justify it; explain when to read each file. Do not create a research appendix by default.
- Keep repository documentation in sync. Do not invoke agents on sample tasks or run skill evaluations.

## Commit, review, then install

Reread against the agreed scope. Remove unnecessary content and check that source pointers are useful.

Commit the draft, report its path and commit ID, then **stop for the user's review**. Keep the handoff brief; the user can start Hunk if desired. Incorporate feedback in new commits.

Install only after review and explicit approval, using the agreed destination and existing registration conventions. Do not replace a conflicting registration without asking. Report the installed location and whether `/reload` is needed.
