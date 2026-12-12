---
name: quiet-polling
description: Use native waits to monitor long-running builds, tests, training, batch jobs, and remote work quietly. Use for infrequent checks and requests to check back in hours.
---

# Quiet polling

**Stay in the current turn and use native waits by default.** Always use them when the next check is **12 hours or less** away, when monitoring continuously, or when the job needs a live session or a completion signal. Hourly checks on a three-day run stay native throughout. Apply this skill to tests only when they take more than several minutes.

## Wait for work

- For a shell session, use `write_stdin` with its session ID and empty input.
- For a running exec cell, use `functions.wait` with the cell ID returned by `functions.exec`.
- For existing agents, use `collaboration.wait_agent`. Inspect messages separately and resume waiting if work remains.
- For a timed check without a completion signal, use `clock.sleep`, then query if needed. User input can interrupt the timer. Job completion cannot.

Honor the user's check interval. Keep the job ID and next check time. Chain shorter native waits to that deadline using actual elapsed time. A tool timeout alone never calls for a status query, an update, or switching to MCP. Handle completion promptly and do useful independent work when available.

When choosing the interval yourself, use **5 → 10 → 15 → 20 → 25 → 30 minutes** for unknown runtimes, then repeat 30 minutes. Advance only when a scheduled check finds the job still running. For predictable jobs, choose the smallest interval that covers the expected remaining runtime, capped at 30 minutes. For builds and tests that gate the next step, repeat 5 minutes.

## Resume this chat later

Reserve MCP `wake_after` for a check **more than 12 hours away** (up to seven days) when the turn can end and any job will continue independently. Use a fresh descriptive `idempotency_key` for each new check. Reuse a key only to retry the same registration with identical arguments.

Use `pause_goal: true` (the default) when this is the only outstanding wait and there is no other work to do in parallel. This pauses an active goal and resumes it when the timer is due. Otherwise, pass `pause_goal: false` so other work can continue. Choose this automatically from the remaining work. After confirmed registration with `goal_paused: true`, finish the current turn. Later goal changes do not cancel the timer; use `wake_cancel` to stop it.

When woken, verify the job's state and choose the wait again based on the next check.

Ordinary user input leaves timers in place. Use `wake_cancel` when a timer is no longer wanted. If it paused a goal, tell the user the goal remains paused and they can resume it through the goal controls. Use `wake_status` only for inspection. Crashes require human-directed recovery. Never automatically rearm an uncertain pause or delivery.

## Communicate

Give one brief launch or registration update, then report completion, failure, blockers, or meaningful changes. Do not narrate waits or unchanged status. Follow higher-priority runtime update requirements.

A timer firing or a wait timing out does not prove job success or authorize cancellation. Verify terminal status and outputs before reporting success. Do not promise a later wake without a confirmed registration.
