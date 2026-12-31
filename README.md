# Codex skills

These skills provide instructions for Codex. This ReadMe was written with the `simple-english` skill.

## Skills

### `ultraplan`

The agent resolves consequential uncertainty and writes a compact execution plan with observable completion checks. It separates required work from optional ideas. It uses a designated artifact or an untracked plan under `.plans/`. Readiness requires independent review.

### `ultragoal`

The agent follows one plan across ordinary sessions, Persistent mode, and sessions with native goal tools. It records checkpoints so work can resume after an interruption. Completion requires successful verification and independent review. User verification handoffs include artifacts, setup, and a short checklist.

### `quality-review`

During implementation, the agent checks whether new state, dependencies, error handling, and tests serve a current requirement. It verifies the behavior and looks for simpler ways to meet the same requirement. Review requests stay read-only and return prioritized findings with a verdict.

### `delegate`

The agent owns routing and coordination for explicit delegation and workers authorized by other skills. It favors coherent ownership, material updates, and acceptance without duplicated work. The routing table provides model and effort defaults.

### `codebase-review`

The agent traces workflows across the codebase, checks documentation, and tests assumptions in isolated copies. It can delegate independent areas and save progress on long reviews. One report ranks verified findings by impact and explains which code or tests can be removed, what protection remains, and what work to do first.

### `myskills`

The agent updates this repository and its submodules, then runs the installer for top-level skills, including symlink targets. It replaces installed versions without backups and registers and reloads the quiet-polling MCP server. Use: "update $myskills".

### `quiet-polling`

The agent uses native waits for active monitoring and checks up to 12 hours away. It reports meaningful changes. For a later check more than 12 hours away, `wake_after` can return to the same saved chat after the turn ends. The worker reconnects to idle threads before sending a wake or resuming a paused goal. Crash recovery is manual.

Server setup, implementation details, and validation are in the [maintenance documentation](quiet-polling/docs/maintenance.md).

### External skill: `simple-english`

The agent writes technical text with ASD-STE100 Simplified Technical English. Our local copy derives from [`AminBlg/SimpleEnglish`](https://github.com/AminBlg/SimpleEnglish/tree/a6fcb4fde098b33617cc1578d151ebf58774b883/skills/simple-english) version 2.1.1. It removes the chat list/table bans and strict mode. This upstream version has no five-sentence reply limit. All other skill wording is unchanged. The [MIT license](simple-english/LICENSE) permits these modifications.

### External skill: `security-audit`

The agent audits code for security vulnerabilities through reconnaissance, coverage-led hunting, independent validation, and structured reports. The upstream source is [`cloudflare/security-audit-skill`](https://github.com/cloudflare/security-audit-skill), licensed under [MIT](.third-party-skills/security-audit/LICENSE). Its validators require Node.js.

## External skill setup

The `security-audit` symlink points to `skills/security-audit` in the `.third-party-skills/security-audit` submodule. This preserves the upstream skill and its supporting files. Install it through `myskills`, which follows top-level skill symlinks.

The `simple-english` directory contains the maintained local copy and its license. Install this directory through `myskills`.

The pinned submodule at `.third-party-skills/simple-english` retains the upstream source for comparison. When updating upstream, preserve these removals and exclude any five-sentence reply limit.

Clone this repository with the `--recurse-submodules` option.

If you already cloned the repository, run `git submodule update --init`.

## Skill invocation

`ultraplan`, `ultragoal`, `quality-review`, and `codebase-review` disable implicit invocation.

Use these commands to invoke the skills:

- Use `$ultraplan` to research and plan ordinary or persistent work. Question assumptions with this skill.
- Use `$ultragoal` to start or resume work through verification and independent review. Enable Persistent mode separately if you want it.
- Include `$quality-review` in a feature or fix request to apply the checks while writing code. Use it with a review request for a read-only assessment.
- Use `$codebase-review` for a broad audit and a verified report.
- Use `$delegate` for an explicit delegation request. Ultraplan, ultragoal, and codebase-review also use its coordination guidance.
- Use `$myskills` to install or update the top-level skills from this repository.

## Sources

### Ultraplan and Ultragoal

Source: [`dots/agents/skills/ultragoal/SKILL.md`](https://github.com/jxnl/dots/blob/e0174bdea2a55e8fe9d2912edafacb4abe9b3251/agents/skills/ultragoal/SKILL.md)

This source inspired explicit goal activation and plans based on the intended outcome. It also inspired observable verification, rules against false completion claims, recovery after interruptions, and proof of completion. Its delegation rules keep scope, integration, conflict resolution, and final completion with the parent agent.

### Thermo-Nuclear Code Quality Review

Source: [`plugins/cursor-team-kit/skills/thermo-nuclear-code-quality-review/SKILL.md`](https://github.com/cursor/plugins/blob/cfd81b3961ef5fddc90e9f2994fa1c87cd454e61/cursor-team-kit/skills/thermo-nuclear-code-quality-review/SKILL.md)

This source inspired changes that simplify code structure without a change in behavior. It also inspired rules to prevent tangled code and strict criteria for approval.

### AI Code Audit and AI Frontend Audit

Sources: [`audit-ai-code/SKILL.md`](https://github.com/jxnl/dots/blob/74d80b1045c3a026704193ee69d09048276a79f1/agents/skills/audit-ai-code/SKILL.md) and [`audit-ai-frontend/SKILL.md`](https://github.com/jxnl/dots/blob/74d80b1045c3a026704193ee69d09048276a79f1/agents/skills/audit-ai-frontend/SKILL.md)

These sources inspired checks against local code conventions and clear ownership of the authoritative implementation. They also inspired API reviews, audits of unnecessary generated code, test audits, and browser validation.

Other contributions include component reviews, reviews of data structures, and accessibility checks. They also include reliable layouts across screen sizes and clear distinctions between facts and inferences.
