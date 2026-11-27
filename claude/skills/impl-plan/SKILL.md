---
name: impl-plan
description: Researches a task and produces an implementation plan before any code is written. Use this skill whenever the user asks for an implementation plan or wants to "plan" a task before building it — typically a Notion/Jira/GitHub task URL plus a short phrase like "これの実装計画を立てて", "実装計画立てて", "こちらやりたいので計画を立てて", "このタスクをやるにあたって計画を", "plan this out", "make an implementation plan". Also use it when the request includes reference material such as another platform's PR, a Figma URL, or notes like "後続でアニメーションを付ける予定", even if the word "計画" is phrased loosely. Do not use it for pure investigation questions that don't lead to an implementation.
---

# Implementation Plan

The user hands over a task (usually a Notion page link) and wants a plan they can review before any code changes. The plan is a contract: they read it, correct the spec where you misread it, decide open questions, and only then say "始めて". So the job here is to research thoroughly, surface decisions early, and stop before implementing.

Write everything user-facing in Japanese.

## 0. Check for supplementary context (only for bare requests)

If the request is just a task link plus a short phrase ("これの実装計画を立てて") with no reference material or constraints, ask once before researching whether there is anything to add — for example a reference PR from another platform, a Figma link, the base branch, or follow-up work the design should anticipate. These change what you research and how you shape the plan, so they're cheapest to learn up front. Keep it to one short question; if the user says there's nothing, proceed.

If the request already includes reference material or constraints, skip this and start researching.

## 1. Research

Read before you plan. Work out what you need from the inputs given; typical sources:

- **The task itself**: fetch the task page and the pages it links to (PBI, design docs, specs). If a single page covers several platforms, focus on the one the user named ("iOS 側の作業").
- **Links inside the task and PBI**: follow the links you find there — Slack threads, Figma files, other Notion pages, PRs. Decisions often live in a Slack thread rather than on the task page (e.g. which Figma node is final, a color confirmed after the page was written), and the page itself may be out of date. When a linked source contradicts the page, note it in the plan.
- **Reference implementations**: if the user gave another platform's PR (iOS ⇄ Android, client ⇄ server), read it with `gh pr view --json title,body,files` and `gh pr diff`. If none was given but the task clearly has a counterpart on another platform, it is worth searching for one — the user prefers implementations that stay aligned across platforms because it makes later maintenance easier.
- **Designs**: if there is a Figma URL, use the Figma tools (metadata, screenshot, design context, motion context if animation is involved).
- **Dependencies**: check that blocker / prerequisite PRs mentioned in the task are merged (`gh pr view`, `git log origin/main`). Check the current branch for unrelated changes or an open PR, and whether other open PRs touch the same files — this decides the base branch.
- **The code**: `git fetch` first and read the code as it is on the default branch (origin/main, or master where that is the default), not a stale local branch. Note file paths and line numbers you'll reference in the plan.

Do not create branches, edit files, or commit during this skill.

## 2. Consult before writing the plan

Collect everything that needs the user's judgment: ambiguous spec wording, choices between approaches, scope boundaries, base branch, behaviour in edge cases. Ask them **before** writing the plan, using AskUserQuestion when available — one question per decision, concrete options, your recommendation first with a short reason.

Why before: when these were listed at the end of a finished plan, the user repeatedly had to say "先に相談したい", and a misread spec meant the whole plan got rewritten. Don't fill spec gaps with guesses; a wrong assumption costs more than a question.

Only ask what genuinely needs the user's judgment. Before asking, check each candidate question:
- Would the answer change the plan in a meaningful way? If either option leads to roughly the same steps, decide it yourself and note the choice in 決まったこと or 注意点.
- Can the research answer it? If the spec, a linked Slack thread, the reference implementation, or the code settles it, don't ask — state what you found.
- Is it a realistic case? Edge cases the spec makes unlikely don't need a question; mention them in 注意点 if worth noting.

One exception to deciding yourself: if your plan would depart from an approach written in the task or PBI (its 実装方針, a suggested design, where something should live), ask rather than silently overriding it — even when you have a good reason such as matching the other platform. The written approach may reflect a decision you can't see. Put your reason in the recommendation.

Every question costs the user a round trip, so a few sharp questions beat a long list. If nothing is genuinely undecided, skip this step.

## 3. Write the plan

Post the plan in chat. Use this structure, dropping sections that don't apply:

```markdown
## 前提（調べて分かったこと）
- 現状のコード・仕様の要点（origin/main 時点、ファイルへのリンク付き）
- ブロッカー PR のマージ状況、ベースブランチ

## 参考実装との対応
- 他プラットフォームの PR で何をしているか、こちらでどう対応させるか、意図的に変える点

## 決まったこと
- ステップ 2 で相談して決めた内容

## 実装ステップ（1 ステップ = 1 コミット）
1. <何をするか>（1 コミット） — 対象ファイル、変更内容
2. <何をするか>（1 コミット） — ...

## 後続タスクへの配慮
- 予定されている後続作業（例: アニメーション）を入れやすくするための設計

## 確認方法
- テスト・lint・ビルド、シミュレーター／実機での確認手順

## 注意点
- 影響範囲、リスク、スコープ外にすること
```

Guidance for the steps: keep the 「1 ステップ = 1 コミット」 heading and mark each step as one commit, so the commit boundaries are explicit when the user reviews the plan. Each step should be one self-contained commit the user can review on its own (the user works and commits in meaningful chunks). Order them so the build stays green after each one — typically data/model → logic → UI → previews/cleanup.

## 4. Ask about recording the plan

After presenting the plan, ask whether to record it somewhere (for example the task's Notion page under its 「実装計画」 heading). Only write it if the user says yes, and to the place they choose.

When writing to a page:
- Fill in or append under the existing plan heading; leave every other section of the page untouched.
- Include the 決まったこと so later readers see the decisions, not just the steps.

If the plan changes later in the session (spec correction, a different decision), point out that the recorded plan is now stale and offer to update it.

## 5. Stop and wait

End here. Don't create a branch or start coding until the user explicitly says to start ("始めて", "実装を始めて"). When they do, implementation proceeds one plan step at a time with a commit per step (the `commit` skill handles commits), using the base branch agreed in the plan.
