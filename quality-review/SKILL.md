---
name: quality-review
description: Design, implement, and review maintainable code and frontend changes. Prevent unnecessary abstractions, defensive work, and redundant tests while preserving supported behavior.
---

# Quality Review

For a feature, fix, or cleanup, apply this skill before choosing a design, while writing tests, and when inspecting the finished change. Implement only the requested work. For a review, stay read-only and return prioritized findings and a verdict. Follow the scope and ownership rules of any workflow that dispatched the task.

If you delegate implementation, give each implementer the absolute path to this skill’s `SKILL.md` and explain which behavior to preserve. Apply the same checks to the integrated result.

## Establish scope and intent

Inspect repository instructions and establish the intended scope. For change reviews, account for staged and unstaged changes, deletions, renames, and relevant untracked files. Honor a requested base/head. Clarify only when the intended scope remains ambiguous.

Read enough requirements, callers, tests, and adjacent code to understand behavior, ownership, supported states, and failure boundaries. Identify canonical APIs and local conventions. Make consequential assumptions explicit.

- Read [references/code.md](references/code.md) for backend, CLI, library, service, data, script, test, and general implementation code.
- Read [references/frontend.md](references/frontend.md) for components, routes, pages, styles, and browser behavior. Read both for mixed changes.

Verify unfamiliar APIs, packages, defaults, and volatile external facts against lockfiles, repository sources, or primary documentation before relying on them.

## Choose the simplest design that meets the contract

Trace the shortest path from the real caller to the required result using existing owners and APIs. Compare the proposed design with that path, including setup, operation, and tests. For small changes, make this judgment directly without producing a design document.

- For each state in the affected path, ask which caller, allowed action, or recovery decision needs the distinction. Merge states that always lead to the same behavior. Keep public status consistent with the actions callers can take. Prefer deriving values from one owner over synchronizing copies or flags.
- Before adding a dependency, service, abstraction, configuration option, or build step, identify the current workflow that needs it. Try the direct implementation first. Keep genuine boundaries, compatibility requirements, and project conventions.
- Before adding or extending a guard or handler, identify a reachable failure, the state at that point, and what the handler can usefully do. Can ordering the operations differently leave the right state on failure and let the error propagate naturally? Validate at the boundary that knows the rule. Avoid restoring impossible states, duplicate logging, and silent defaults.
- For external effects, distinguish failure before the action from a lost acknowledgement afterward. A retry that is safe in the first case can repeat the action in the second. Preserve necessary ordering, cleanup, and uncertainty handling. Add recovery only when the contract requires it and the available evidence makes it safe.
- Check the cost of the actual path, including repeated work, blocking I/O, serialization, startup, and test setup. Remove unnecessary work before introducing caching or concurrency. Separate measured costs from inference.

Look beyond the local patch. Changing who owns a decision or how data flows can eliminate coordination, repeated reads, conversions, and special cases. Recommend a broad restructuring when it is the clearest behavior-preserving remedy.

For a blocking simplification finding, describe the concrete alternative, which mechanisms disappear, and why supported behavior survives. A claim that something could be simpler is insufficient.

Consider deliberate explanations for apparent smells, including established conventions, generated output, compatibility requirements, and public APIs. Findings require repository evidence; do not infer authorship from style or report taste as a defect.

When implementing, make the smallest change that fully removes the root cause. Preserve public contracts and intended behavior. Treat dropping a supported feature as a product decision. Avoid unrelated rewrites, speculative generalization, novelty-driven frontend changes, and broad style churn.

## Choose tests by the regression they catch

Before adding a test, name a plausible wrong implementation and the observable result that would expose it. Check what existing tests already prove. Extend the nearest behavior test when it can cover the change clearly. Use a separate case for a distinct obligation or failure boundary. Keep cases that exercise different paths even when they look similar.

Question large matrices that exercise the same decision, fixtures more complicated than the behavior, assertions on private call sequences, and production switches used only by tests. If setup keeps growing, reconsider the design before building more test infrastructure. For test removals, identify retained protection and any meaningful coverage loss. Test counts alone are weak evidence.

For a fix, check that the regression test fails for the expected reason on the broken behavior where practical. For subtle guarantees, try a targeted fault in isolation. For example, a race test that starts the second operation after the contested write may still pass with the lock removed. If the test passes with the protection disabled, investigate what it actually proves.

Do not weaken tests or delete meaningful assertions. Exercise the interface the test is meant to verify. Do not replace that interface with a mock or introduce a new verification framework solely for the review. Use the frontend reference for browser and accessibility verification.

## Inspect the finished change

Run focused checks, then broader integration checks as warranted. Reopen the complete diff, including setup and tests. Look for temporary scaffolding, obsolete paths, duplicated checks, unreachable recovery, and complexity moved into helpers. Ask what would break if the most expensive or complicated addition disappeared. When uncertain, try the simpler version in isolation and compare the same behavior. Passing tests alone cannot establish equivalence.

During implementation, remove unjustified machinery within scope and rerun affected checks before handoff. During review, explain the simpler alternative and how to verify it. Distinguish any checks you could not perform.

## Report the result

For implementation, summarize what changed, how you verified it, and any concrete remaining risk. Use the following findings format for reviews.

Merge repeated symptoms under their root cause. Lead with blocking issues and material structural problems.

For each finding, give its priority, file and line, evidence, consequence, recommended remedy, and acceptance check. Explain alternative rationale or uncertainty when it materially affects the conclusion.

| Priority | Meaning |
| --- | --- |
| **P0 — Critical** | A demonstrated critical failure requiring immediate attention, such as data loss or a serious security exposure. |
| **P1 — Must fix** | A material correctness, requirements, or structural problem that must be resolved before accepting the reviewed work. |
| **P2 — Improvement** | A supported, worthwhile improvement that does not block acceptance. |

Return all distinct, supported findings, ordered by priority and impact. Do not impose a numerical cap or add findings to fill a quota. Keep any overview brief without omitting findings from the full report. Return no findings when the change is clean.

Treat high-confidence P0 and P1 findings as blocking. Passing tests alone does not establish implementation quality. P2 findings are advisory and do not require user disposition before approval. Do not block on personal taste, cosmetic naming, or theoretical improvements without demonstrated current benefit.

Give a clear verdict and any concrete residual risk or verification gap.

This review does not replace dedicated security, privacy, migration, or concurrency review where required.
