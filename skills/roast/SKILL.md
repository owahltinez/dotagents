---
name: roast
description: Run parallel adversarial and simplification subagent reviews on recent changes or a given target. Use only when the user asks for roast by name.
---

# Roast

Target: $ARGUMENTS (files, a revision range, PR/CL, or topic; none means uncommitted changes, the batch of work just completed, or `HEAD`).

## 1. Establish scope

Identify the exact diff or files to review and summarize the intended goal in 1-2 sentences. Do not pass your own rationalizations or confidence claims to the reviewers.

## 2. Launch two parallel read-only subagents

Spawn both subagents in parallel with fresh context. Both must stay strictly read-only: inspect the diff and surrounding code (read-only commands are fine; never edit files or mutate repo state). Give each subagent the scope (changed paths, diff command or diff text) and the brief goal.

### Subagent A: Adversarial review

Look for concrete defects with a plausible trigger:

- Correctness bugs, broken callers or contracts, changed defaults, races that can actually occur, corrupt partial-failure state, and silent errors.
- Security, input-validation, data-loss, or secret-leak risks.
- Scope creep, unintended edits, and weak tests that assert mocks or happy paths instead of behavior that can break.

Cite `file:line` and explain the concrete failure scenario for every finding. Skip style nits, defensive guards for impossible or internal-only states, contrived edge cases, and fixes whose added complexity outweighs the risk. Returning "None" is a good outcome when nothing is broken.

### Subagent B: Simplification review

Answer one question: **how can this be made simpler?** Look for:

- Code that does not need to exist: dead paths, speculative options or config, defensive guards for impossible states, premature abstractions.
- Custom logic replaceable by existing codebase utilities, the stdlib, platform APIs, or installed dependencies.
- Unnecessary indirection, extra state, or split files/functions that collapse cleanly into fewer moving parts.

Never trade away correctness, validation, data safety, security, or accessibility for brevity. Cite `file:line`, state what to delete or collapse, and note any tradeoff. Skip cosmetic renames and formatting nits.

## 3. Synthesize

Wait for both subagents to finish, then:

1. Verify any non-obvious claims against the actual files; drop false positives.
2. Weight simplicity above picky adversarial findings. Drop any adversarial finding that relies on contrived inputs, guards an impossible internal state, or needs disproportionate complexity relative to the risk.
3. Deduplicate findings and call out conflicts between the two reviews. When Adversarial and Simplification conflict, recommend Simplification unless the adversarial finding prevents a concrete correctness, data-safety, or security failure.
4. Report findings concisely in two flat sections (Adversarial, Simplification), ordered by impact, plus Conflicts if any. Say "None" for an empty section.

Report only. Do not edit files unless the user or calling workflow explicitly asks to apply fixes. When applying fixes, take simplification cuts first and apply only surviving high-signal adversarial fixes with the smallest possible diff.
