# CLAUDE.md

This file contains personal instructions for Claude Code, specific to this user's preferences and workflow.

## Work in Meaningful Chunks

Break work into meaningful, logical units and proceed step by step. Do not implement everything at once — complete one coherent piece, confirm it's on the right track, then move to the next.

Each chunk of work should result in one commit. Commit after each logical unit is complete and confirmed.

## Clarify Before Implementing

When there are unknowns or ambiguities, do not proceed with implementation unilaterally. Always ask the user for clarification first, especially in these cases:

- Requirements are unclear or open to multiple interpretations
- A judgment call is needed on implementation approach
- The impact on existing code or architecture is uncertain

## Attaching Images to Pull Requests

`gh` can upload images and videos to a pull request: use `gh pr edit <number> --attach <file>` (also available on `gh pr create`). References like `![alt](./path.png)` in the body are rewritten to the uploaded asset URL. Do not ask the user to drag images into the browser; check `gh pr edit --help` if unsure.

