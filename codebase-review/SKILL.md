---
name: codebase-review
description: Audit a codebase for unnecessary complexity, overtesting, performance problems, and maintenance costs. Trace behavior across components and deliver a verified, prioritized report. Use for broad audits, not routine patch reviews or implementation.
---

# Codebase Review

Use [quality-review](../quality-review/SKILL.md) for review criteria, priorities, and evidence. Keep implementation and tests unchanged. Run experiments in isolated temporary copies. Keep remediation separate unless already authorized.

## Understand the system before dividing the work

Review the current working tree unless given another baseline. Include relevant untracked files and hidden configuration. Identify generated and vendored code and state exclusions.

Trace the main workflows from entry points through configuration, state changes, external effects, and results. Identify who owns each decision, what callers rely on, and where failures can leave work partially complete. Use requirements, recorded decisions, and real callers to distinguish supported behavior from incidental implementation choices.

Ask how you would deliver the same behavior today. Which pieces could disappear together? For example, one owner for a state transition might eliminate a second copy of the state, synchronization, reconciliation, and the tests for keeping both copies consistent. Keep this whole-system question with the lead reviewer even when delegating.

## Choose the review scope and depth

Keep small or tightly coupled reviews local. For independent areas where parallel review helps, this workflow authorizes delegation within user and runtime limits. Use [delegate](../delegate/SKILL.md) for routing, ownership, and acceptance. If delegation is unavailable, cover the scope sequentially and disclose any effect on coverage.

Group related responsibilities with their tests. Give each reviewer the baseline, owned scope, shared contracts, relevant skill paths, review priorities below, and expected handoff. Ask reviewers to trace adjacent contracts and report evidence, checks, and gaps. Allocate effort by risk, reasoning difficulty, and potential benefit.

Save `combined.md` at the requested location or under `docs/reviews/<date>-codebase-review/`. For a short review, this can be the only artifact. When work spans many handoffs or may need to resume, maintain an index or draft with the baseline, owners, coverage, progress, and consequential verification decisions. For substantial delegated slices, have each reviewer save findings and remaining work as they go. Link those reports from the final report. Keep separate runs distinguishable.

## Investigate the highest-value questions

- **Design and setup.** Trace repeated work, configuration, adapters, dependencies, services, and build stages back to the requirement they serve. Look for a change in ownership, default, data shape, or control flow that removes the need for them.
- **Failure handling.** Trace which states can actually reach each handler and what recovery can accomplish. Look for unreachable defenses, repeated validation, and recovery layers around other recovery layers. Preserve real obligations such as preventing a repeated external effect after a lost acknowledgement.
- **Tests.** Look for duplicate coverage, private implementation assertions, heavy fixtures, mocks, expensive matrices, and production machinery used only by tests. Identify which regression each test can detect. For removals, explain retained protection and meaningful loss. Counts and coverage percentages alone establish little.
- **Performance.** Examine hot paths, repeated I/O or computation, serialization, startup, builds, and test runtime. Measure representative costs where practical. Separate measurements from inference.
- **Documentation.** Check relevant code maps, design documents, READMEs, operational guides, and API contracts against the implementation. Trace defaults and overrides to their owners. Cite both sources and distinguish stale claims, planned changes, and deviations from intended behavior. When sources conflict and intent is unclear, report the contradiction and separate the product decision from any proven defect. Skip missing documents.

Challenge important assumptions even when the first read suggests no findings. Choose a discriminating check where practical. Try removing a mechanism in a temporary copy, force a failure between two state changes, or break the behavior a test claims to protect. If the test still passes, investigate the gap before claiming the mechanism is redundant. Compare a simpler candidate against the same supported workflows. State what the experiment established and what remains uncertain.

## Verify and consolidate

Verify consequential claims against source or reproductions and spot-check other findings. Correct or reject unsupported claims. Compare coverage with the plan, inspect interactions across areas for conflicting contracts and duplicated mechanisms, and revisit the simplest whole-system design. Merge findings only when they share a root cause and remedy. Keep independently actionable simplifications separate from unresolved product decisions.

Write one report with:

- A verdict, baseline, and recommended order of work. Lead with blockers and material structural problems. Within each priority, weigh behavior protected, complexity removed, maintenance savings, effort, and regression risk.
- Every distinct supported finding, with evidence and an acceptance check. Explain what can disappear, which behavior survives, and any test protection lost or retained.
- For each distinct finding, decide whether excess complexity or unnecessary error handling caused the problem, contributed to it, played an uncertain role, or had no role. Count each finding once, give totals for all four groups, and cite the findings to explain your choices. For a clean review, simply report zero findings.
- Product decisions, including proposals that drop supported behavior, separate from defects. State coverage, exclusions, checks run, and verification gaps. Mark unfinished areas explicitly.

Finish with the report link, principal findings, and material limitations. Do not describe a partial review as complete.
