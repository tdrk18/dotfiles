---
name: review-pr
description: Reviews a GitHub Pull Request. Use this skill when the user asks to review a PR, check a pull request, or analyze changes in a PR (e.g., "PRをレビューして", "review PR 123", "pull requestを確認して", "review this PR").
---

# PR Review Skill

## Rules

- Use `gh` for GitHub data and `git` for local repository inspection.
- Never post reviews or comments to the PR unless the user explicitly requests it.
- Always display results in the terminal.
- Prioritize actionable defects over summaries, style preferences, or praise.
- Support every finding with a concrete failure mode and a precise `file:line` reference.
- Do not report a speculative concern as a defect. Inspect surrounding code or repository conventions first.
- Treat existing code outside the PR as context, not as a finding, unless the change makes an existing problem newly reachable or worse.

## Steps

1. **Determine PR number**

   - If a PR number or URL was provided in the conversation or as an argument, use it directly.
   - Otherwise, try to detect a PR from the current branch: `gh pr view --json number -q .number`
   - If no PR is found automatically, use the AskUserQuestion tool to ask: "レビューする PR 番号を教えてください。"

2. **Fetch PR information** — run the following in parallel:

   - `gh pr view <pr-number> --json number,title,body,url,baseRefName,headRefName,author,additions,deletions,changedFiles,commits,files`
   - `gh pr diff <pr-number>`
   - `gh pr checks <pr-number>`

3. **Review** — do this yourself, in the main conversation (no subagent needed):

   1. Read repository instructions such as `CLAUDE.md` / `AGENTS.md` and relevant nested instruction files.
   2. Inspect the complete diff and commit list, not only the latest commit.
   3. Open changed files and the surrounding implementation needed to understand contracts, callers, data flow, and error handling.
   4. Inspect relevant tests and search for analogous patterns in the codebase.
   5. Check whether failures in `gh pr checks` are plausibly caused by the PR. Do not diagnose from a check name alone.
   6. If the local checkout does not contain the PR head, do not switch branches without asking. Inspect content with `gh api`, `git fetch` + `git show`, or a temporary worktree instead.

   Evaluate the change for:

   - **Correctness**: wrong conditions, boundary / off-by-one errors, invalid state transitions, stale data, broken contracts, incorrect assumptions about data or state.
   - **Reliability**: missing or swallowed errors, partial failures, retries, concurrency / race conditions, resource cleanup, destructive behavior.
   - **Security and privacy**: validation, authorization, injection, secrets, unintended data exposure.
   - **Compatibility**: callers, schemas, migrations, configuration, APIs, platform or version assumptions.
   - **Tests**: missing coverage for changed behavior, important edge cases and error paths, tests that no longer make sense, trivially true assertions.
   - **Maintainability** (only when it causes a real problem): dead code, leftover debug statements, duplication that is likely to diverge.

   Avoid findings that are only formatting preferences, optional refactors, or unsupported guesses.

4. **Output**

   Severity levels:

   - `Critical`: data loss, security exposure, widespread outage, or similarly severe impact.
   - `High`: a likely user-facing failure or major behavioral regression.
   - `Medium`: a real defect with narrower impact or a meaningful reliability problem.
   - `Low`: a minor but actionable defect. Do not use this for cosmetic suggestions.

   Output format:

   ```markdown
   # PR Review: #<pr-number> — <title>

   **Author**: <author>
   **Changes**: +<additions> / -<deletions> across <changedFiles> files
   **Checks**: <passing / failing summary>

   ---

   ## Findings

   - **[High] Short imperative title** — `path/to/file.ext:42`
     Triggering conditions, resulting behavior, and why the changed code causes it.
   - **[Medium] ...** — `path/to/file.ext:10`
     ...

   ## Open Questions
   - <unresolved assumptions that affect correctness>

   ---
   **Overall**: <short summary of PR quality and readiness, including tests not run or areas that could not be validated>
   ```

   - Order findings by severity, most severe first. Keep each cited range as small as possible.
   - Omit `Open Questions` if there are none.
   - If no findings remain after verification, say so clearly. Do not invent a finding to fill a section.

## Posting to GitHub

Only when the user explicitly asks to post the review:

1. Show the exact review content before posting if it has not already been presented.
2. Write the body to a file under `$TMPDIR` and use `gh pr review <pr-number> --comment --body-file <file>` by default.
3. Use `--approve` or `--request-changes` only when the user explicitly selects that outcome.
4. Return the PR URL and the action performed.
