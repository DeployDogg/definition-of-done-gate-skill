---
name: dod-completion-gate
description: "Use before every final response. Continue until the accepted DoD is complete."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [completion, dod, autonomy, final-response, verification]
    related_skills: [pochemuchka, token-check]
---

# DoD Completion Gate

## Overview

Run this gate immediately before sending any final response. Its purpose is to prevent premature status reports when the accepted request, task list, or Definition of Done (DoD) still contains executable work.

A milestone is not the final deliverable. If the user approved a five-item plan, completing item one is progress, not completion. Continue autonomously until the whole accepted scope is done or a genuine blocker requires the user.

## When to Use

Apply before every final response, especially when the run includes:

- an explicit DoD, acceptance criteria, checklist, TODO, backlog, or numbered plan;
- multiple tasks the user approved with “приступай”, “продолжай”, or equivalent;
- an end-to-end request spanning implementation, persistence, QA, UI verification, commit, push, or rollout;
- work delegated to subagents or background processes.

Do not use this gate to expand scope beyond the user’s accepted request.

## Mandatory Pre-Final Audit

Before finalizing, reconstruct the accepted completion contract from the current conversation and authoritative project artifacts.

1. List every accepted task and every explicit DoD/acceptance criterion.
2. Classify each item as:
   - `DONE` — backed by real verification or a produced artifact;
   - `BLOCKED` — cannot continue without user input, permission, credentials, unavailable infrastructure, or a safety decision;
   - `PENDING` — executable with currently available tools and permissions.
3. Check dependencies and side effects promised by the accepted scope: tests, runtime verification, persistence, UI/browser checks, commit/push, reports, deployment, cleanup, or remote equality.
4. Check the task tracker/TODO when one exists. A local summary cannot override unchecked accepted items in the source-of-truth tracker.

The audit is complete only when every accepted item is `DONE` or a genuine `BLOCKED` item prevents further safe progress.

## Decision Rule

```text
if any accepted item is PENDING:
    do not send a final or intermediate status response
    continue execution with tools
elif any accepted item is BLOCKED:
    report one consolidated blocker request with completed evidence
else:
    send the final completion report
```

An intermediate milestone must remain internal. Do not ask “continue?” and do not wait for the user to repeat an already-approved instruction.

## Continue Mode

When pending work exists:

1. Select the next dependency-ready accepted item.
2. Execute it and verify it.
3. Apply the `token-check` quota gate after each completed iteration and before the next one.
4. Re-run this DoD audit before attempting a final response.
5. Repeat until complete or blocked.

A token-check block is a hard, fail-closed blocker and must follow that skill’s one-iteration confirmation rule. The DoD gate must never reinterpret a failed token check as ordinary user confirmation, `PENDING` work, or permission to continue autonomously. Stop before any further iteration or tool action that advances the accepted work. Continue only after the explicit confirmation required by `token-check`, and that confirmation authorizes exactly one additional iteration. Context/token discomfort by itself is not permission to stop; use compression, trackers, or fresh verified reads.

## Genuine Blockers

A blocker is valid only when continued work needs something the agent cannot safely obtain or do autonomously, for example:

- explicit approval for destructive, public, financial, private, or externally consequential action;
- missing credentials or user-owned information that read-only discovery cannot retrieve;
- unavailable required service/tool after reasonable alternatives were tried;
- contradictory acceptance criteria requiring a user decision;
- token-check reports below 20% or unavailable status.

When blocked, ask once with:

- what remains;
- why it cannot proceed;
- exact input/approval needed;
- what is already verified.

Do not label ordinary next steps, long runtime, or multiple remaining tasks as blockers.

## Final Response Contract

Only claim completion when all accepted work is done. The final response should include:

- concise end-to-end result;
- evidence for the final gates and DoD;
- artifact paths/URLs/IDs where relevant;
- any intentionally excluded scope or non-blocking residual risks;
- repository/runtime state when requested.

Never say “готово” for a partial milestone while accepted executable work remains.

## Common Pitfalls

1. **Milestone equals completion.** One finished item in a multi-item plan is not the final result.
2. **Status-report escape.** A polished summary does not satisfy unchecked DoD items.
3. **Asking the user to continue.** Approval of the plan already authorized safe in-scope work.
4. **Ignoring project trackers.** Re-read the authoritative TODO/checklist before finalizing.
5. **Unverified DONE.** Code written without tests/runtime evidence remains pending verification.
6. **Scope creep.** Continue only within accepted scope; record unrelated findings separately.
7. **Bypassing token-check.** Autonomous continuation still obeys the quota gate.

## Verification Checklist

Before sending a final response:

- [ ] Every accepted task was reconstructed from conversation and trackers.
- [ ] Every explicit DoD/acceptance criterion is verified.
- [ ] No executable `PENDING` item remains.
- [ ] Every `DONE` claim has real evidence.
- [ ] Required side effects and final state were verified.
- [ ] Token-check was applied between iterations where required.
- [ ] Any blocker is genuine and asks for the exact missing input.
- [ ] The response does not present an intermediate milestone as completion.
