# Using agent-skills with Codex

## Overview

Codex works best with this repository when `AGENTS.md` acts as the always-loaded routing layer and individual skills are loaded from `skills/` only when they match the current task.

Do not treat the full skill library as one persistent prompt. The better pattern is:

- keep `AGENTS.md` at the project root
- keep `skills/` available in the workspace
- load `SKILL.md` files selectively based on intent

This preserves context budget while still giving Codex the full engineering workflow encoded by the skills.

## Recommended Setup

### Option 1: Vendor the repository into your project

Clone or copy this repository into the project you want Codex to work on.

Keep these paths available:

- `AGENTS.md`
- `skills/`
- `agents/`
- `references/`

This is the best setup when you want the full library available for discovery.

### Option 2: Copy a curated subset into your project

If you do not want the full repository in every project, copy:

- `AGENTS.md`
- `skills/using-agent-skills/SKILL.md`
- `skills/context-engineering/SKILL.md`
- your default working set of skills

Recommended default working set:

- `skills/spec-driven-development/SKILL.md`
- `skills/planning-and-task-breakdown/SKILL.md`
- `skills/incremental-implementation/SKILL.md`
- `skills/test-driven-development/SKILL.md`
- `skills/code-review-and-quality/SKILL.md`

## Persistent vs On-Demand Context

### Always loaded

Keep these available to Codex across sessions:

- `AGENTS.md`
- `skills/using-agent-skills/SKILL.md`
- `skills/context-engineering/SKILL.md`

### Load on demand

Bring in other skills only when the task requires them. Common examples:

- `frontend-ui-engineering` for UI work
- `api-and-interface-design` for API design
- `debugging-and-error-recovery` for failing tests or broken behavior
- `security-and-hardening` for auth, secrets, or user-input boundaries
- `shipping-and-launch` for rollout and deployment work

## Task Routing

Use this prompt-to-skill mapping when working with Codex:

| User request | Skill sequence |
|-------------|----------------|
| "Add/build a feature" | `spec-driven-development` → `planning-and-task-breakdown` → `incremental-implementation` + `test-driven-development` |
| "Plan this change" | `planning-and-task-breakdown` |
| "Fix this bug" | `debugging-and-error-recovery` → `test-driven-development` |
| "Review this diff/PR" | `code-review-and-quality` |
| "Design this API" | `api-and-interface-design` |
| "Build this UI" | `frontend-ui-engineering` |
| "Improve the agent setup/prompting" | `context-engineering` |

If classification is unclear, start with `skills/using-agent-skills/SKILL.md`.

## Recommended Operating Rules for Codex

Codex should:

1. Check whether any skill applies before acting.
2. Read the matching `SKILL.md` files before implementation.
3. Follow the skill workflow rather than skipping directly to code.
4. Keep the persistent context small and task-specific.
5. Use `agents/code-reviewer.md`, `agents/test-engineer.md`, and `agents/security-auditor.md` as optional review personas, not always-on instructions.

Codex should not:

- load all 20 skills into every session
- treat skills as general reference prose instead of workflows
- skip spec, planning, testing, or review because the task "looks small"

## Example Workflow

For a feature request such as "add authentication":

1. `AGENTS.md` routes the request to `spec-driven-development`
2. Codex reads `skills/spec-driven-development/SKILL.md`
3. After the spec is stable, Codex moves to `planning-and-task-breakdown`
4. Codex implements with `incremental-implementation` and `test-driven-development`
5. Codex finishes with `code-review-and-quality`

This mirrors the lifecycle this repo encodes without requiring a Codex-specific plugin system.

## Verification

Your Codex setup is working if:

- feature requests trigger spec and planning before edits
- bug reports trigger debugging workflow instead of blind patching
- review requests produce findings-first review output
- Codex references only the skills relevant to the task
- the repository does not rely on a custom plugin or unsupported command system
