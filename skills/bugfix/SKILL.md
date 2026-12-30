---
name: bugfix
description: Triage, reproduce, fix, review, and open a PR for a low-risk bug from a GitHub issue URL or description. Use only when the user asks for bugfix by name.
---

# Bugfix

Target: $ARGUMENTS (a GitHub issue URL, issue number, or bug description).

## 1. Triage and reproduce

- If given a GitHub issue URL or number, read the issue and its comments with `gh issue view`.
- Locate the matching git repo. If already inside it, fetch `origin` and keep the current working tree untouched. If given a URL for another repo, use a matching local checkout or clone it to `/tmp`.
- Read the relevant code against the latest default branch and reproduce the bug locally without leaving edits in the user's checkout (or verify the exact fault in code if reproduction requires writing a test in the worktree).

## 2. Decide whether to fix

Do not fix blindly. Check whether the report is actually a bug (not intended behavior, user error, duplicate, already fixed on the default branch, or a feature request) and whether it is low-risk and scoped.

Weigh the bug's impact against the added code and maintenance complexity.

- If it is not a bug, cannot be confirmed, carries high risk or ambiguity, or adds more complexity than the bug justifies, stop and ask the user with a concise summary and recommendation.
- Otherwise, proceed without asking.

## 3. Fix in a fresh worktree

- Create a fresh git worktree in `/tmp` on a new branch off `origin/<default-branch>` (e.g. `fix/<slug>`), or create that branch in the fresh `/tmp` clone if cloned above.
- Spawn a subagent with fresh context pointed at that worktree. Give it the worktree path, issue summary, reproduction steps, and relevant file pointers.
- Instruct the subagent to:
  - Reproduce the bug with a failing test first where practical.
  - Implement the smallest clean fix scoped strictly to the bug.
  - Run the repo's linter and test suite until everything passes.
  - Leave changes uncommitted; do not push or open a PR.

## 4. Review with `/roast` and refine

- Run the `roast` skill, or review it yourself if that isn't installed, on the full diff in the fresh worktree against `origin/<default-branch>` (including untracked files).
- Apply simplification cuts first, then fix only concrete correctness, data-safety, or security defects. Skip picky or speculative findings that inflate the diff.
- Re-run tests and lint in the worktree until green.

## 5. Open PR and verify CI

- Commit cleanly in the worktree, push the branch to `origin`, and open a PR with `gh pr create` (include `Fixes #<number>` when from an issue; no AI attribution).
- Watch CI checks with `gh pr checks --watch` until green (if the repo has checks). If a check fails because of the change, fix it minimally in the worktree, push, and re-watch. If blocked by an unrelated failure, report it clearly.
- Once green, reply with:
  - A one-line summary of the issue.
  - 2-3 bullet points max (one line each where possible) explaining the fix.
  - The PR link for review.

## 6. Offer to merge

- Ask if the user wants to merge the PR right away.
- If yes, merge with `gh pr merge` (using the repo's merge style and deleting the branch).
- Remove the temporary worktree and local branch (or temporary clone) once merged or once no further edits are needed.
