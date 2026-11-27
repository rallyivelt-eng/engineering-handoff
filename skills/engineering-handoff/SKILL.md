---
name: engineering-handoff
description: Reconstruct the current state of a paused engineering task and prepare a handoff from repository changes, task decisions, and verification evidence. Use when asked to resume work, check what is ready, or determine whether existing test results apply to the current candidate.
license: MIT
---

# Engineering Handoff

Produce a handoff that lets the next person continue the task and audit the evidence supporting its current status.

## Establish the current state

- Read the current request and the latest applicable task plan or decision. Extract the goal, the next acceptance condition, and the actions the user has authorized.
- Inspect the current branch, `HEAD`, staged and unstaged changes, and relevant untracked inputs. Preserve in-progress changes and identify which ones the pending task uses.
- Locate the current candidate or preview environment if it is part of acceptance. Record the checked-out commit, built artifact digest, or deployed version that actually applies.

## Review the evidence

- Match each required check to a result. Verify the command or job, source revision, relevant working-tree inputs, and environment. Use the artifact digest when the requirement concerns a packaged build.
- Count a success only when the required checks ran and their results support it. Preserve explicit failures, skipped required cases, and unresolved findings. Label results from a mock, sandbox, or different target with the scope they actually cover.
- Keep an older result as background when a relevant input, requirement, or environment differs. Identify the smallest check that can provide evidence for the current condition. A green check on a branch does not establish the outcome for a different merge commit.
- For an interrupted run, look up its status and receipts before launching another. If an external effect is uncertain, identify the evidence needed to reconcile it before a retry that could duplicate it.

## Deliver the handoff

Include the current goal and candidate, work supported by evidence, required checks with their observed results, and the next executable step or specific blocker. Link to source files, reports, or run records using verified destinations. For local files, use the exact repository-relative or absolute path. When the destination is unavailable, name the source in plain text. Retain outstanding user decisions and leave the report in chat unless a destination is requested.
