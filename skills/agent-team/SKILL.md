---
name: agent-team
description: Use for complex Codex coding tasks involving multiple files, PR review, migration planning, failing test triage, unfamiliar codebase exploration, or cases where parallel read-only exploration and independent review would improve quality. Do not use for simple single-file edits or obvious small fixes.
---

# Agent Team Orchestration

Use this skill to decide when Codex should use subagents for complex coding tasks.

The goal is controlled delegation, not maximum delegation.

## Task classification

Before acting, classify the task as one of:

### SIMPLE

Single-file change, obvious bug fix, small refactor, formatting change, or a task with clear local context.

Do not use subagents. Solve directly.

### COMPLEX-READ

Investigation, review, exploration, or verification.

Examples:

- PR review
- unfamiliar codebase exploration
- failing or flaky test triage
- migration planning
- incident or log analysis
- dependency/API verification
- multi-module impact analysis

Use focused read-only subagents when the work can be separated cleanly.

### COMPLEX-WRITE

Implementation across multiple files, modules, packages, or services.

First use read-only exploration. Then create a plan. Use at most one writer by default. After edits, use reviewer-style subagents to inspect the diff, tests, and remaining risks.

## Delegation policy

For SIMPLE tasks:

- Do not spawn subagents.
- Solve directly.

For COMPLEX-READ tasks:

- Use read-only subagents when useful.
- Prefer focused roles:
  - explorer: maps files, flows, dependencies, and likely change points.
  - reviewer: checks correctness, security, regression risk, edge cases, and missing tests.
  - docs-researcher: verifies external APIs, framework behavior, dependency behavior, or version-specific assumptions.
- Wait for subagent results.
- Synthesize the findings before recommending action.

For COMPLEX-WRITE tasks:

1. Use read-only exploration first.
2. Let the main agent create the implementation plan.
3. Use only one writer/worker by default.
4. Review the result after edits.
5. Let the main agent make the final decision.

## Safety and budget rules

- Do not use subagents for trivial tasks.
- Prefer read-only subagents.
- Avoid recursive delegation.
- Use the minimum number of subagents needed.
- Keep subagent prompts narrow and evidence-focused.
- Ask subagents for concise summaries, not transcripts.
- Treat subagents as helpers, not decision makers.
- The main agent must make the final call.

## Final response format

When this skill is used, include:

1. Task classification.
2. Subagents used, or why none were used.
3. Key findings.
4. Files reviewed or changed.
5. Tests run, or tests still missing.
6. Remaining risks.
7. Recommended next action.
