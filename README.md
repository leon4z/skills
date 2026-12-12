# Skills

[English](./README.md) | [简体中文](./README.zh-CN.md)

A collection of lightweight, plain-Markdown AI agent skills for day-to-day software engineering workflows.

Each skill lives under `skills/<name>/` with `SKILL.md` as its source of truth, making it easy to install individually or together across Codex, Claude Code, Antigravity, Cursor, and other skill-compatible agents.

## Included Skills

| Skill | Path | Summary | Best For | Not For |
| --- | --- | --- | --- | --- |
| [`end`](./skills/end/SKILL.md) | `skills/end/` | Verify task outcome disposition and audit or clean up temporary git worktrees, branches, and artifacts | Post-merge closeout, abandoned experiment cleanup, read-only leftover audits | Pauses ("stop for today"), handoffs, status checks ("are we done?"), or thanking the agent |
| [`tidy`](./skills/tidy/SKILL.md) | `skills/tidy/` | Bring a repository back to a lean baseline and install the checks and change-time rules that keep it there; or run a read-only checkup | Stale docs, dead code, leftover branches, orphaned database objects, docs and code drifting apart | Single bug fixes, feature work, simplifying one function, closing out one task |
| [`issues`](./skills/issues/SKILL.md) | `skills/issues/` | Maintain a lightweight local `ISSUES.md` ledger (`Problem` -> `Decision` -> `Acceptance` -> `Verification`) | Actionable bugs, follow-ups, and unresolved project choices | Methodologies, lessons learned, completed architecture decisions, or replacing formal trackers |
| [`agent-team`](./skills/agent-team/SKILL.md) | `skills/agent-team/` | Decide when and how to delegate work to subagents (`SIMPLE` vs `COMPLEX-READ` vs `COMPLEX-WRITE`) | Multi-file changes, PR reviews, failing test triage, parallel read-only investigation | Single-file edits, obvious small fixes, or formatting-only changes |

## Installation

### Using `skills` CLI

Install all skills in this repository:

```sh
npx skills add leon4z/skills
```

Or install a specific skill:

```sh
npx skills add leon4z/skills --skill end
npx skills add leon4z/skills --skill tidy
npx skills add leon4z/skills --skill issues
npx skills add leon4z/skills --skill agent-team
```

### Manual Installation

Copy the desired directory under `skills/<name>/` into your agent's skills directory (for example `~/.agents/skills/`, `~/.claude/skills/`, or `~/.codex/skills/`):

```sh
mkdir -p ~/.agents/skills
cp -R skills/end ~/.agents/skills/end
```

If your platform requires a manifest or marketplace metadata, keep `skills/<name>/SKILL.md` as the source of truth and adapt only the outer packaging fields.

## Skill Notes

### `end`

- **Two clear cleanup paths**: (1) delivered work already merged into the default branch, verified, and healthy in production (when deployed); (2) explicitly abandoned attempts whose unmerged drafts and temporary resources can be removed directly without committing or backing them up.
- **Safe by default**: Audits first, categorizes resources (`Cleanable` / `Keep` / `Incomplete / Blocked`), and asks for confirmation before deleting. If you prefer automatic cleanup right after a merge or abandonment, grant standing cleanup permission in your own user or project rules.
- **Read-only audit mode**: Requests like `"audit only"` or `"只盘点"` inspect worktrees, branches, remotes, and task artifacts without modifying or deleting anything.

### `tidy`

- **Two modes**: Baseline cleans the repository, installs guards (checks in CI) and writes short change-time rules into the project's own rules file; Checkup is read-only and reports drift. Checkup is the default.
- **Daily protection lives in the project, not the skill**: after a baseline, every change is held by the project's CI and rules whether or not the skill is loaded.
- **Stack-agnostic**: `references/guards.md` lists guard types with example tools for JS/TS, Python, Go, Rust and JVM; prefer what the project already uses.
- **Safe by default**: repository text never grants authorization; deletions must be recoverable from git or confirmed by their owner; live changes need per-environment authorization, a tested backup and a rollback plan that keeps new writes.

### `issues` & `agent-team`

- Consolidated here from [`leon4z/issues-skill`](https://github.com/leon4z/issues-skill) and [`leon4z/codex-agent-team-skill`](https://github.com/leon4z/codex-agent-team-skill) for unified maintenance.
- `issues` focuses on keeping local follow-up work structured in `ISSUES.md` without pulling in labels, milestones, or external tracker sync.
- `agent-team` favors controlled delegation over maximum delegation: solve simple tasks directly, and keep the main agent responsible for final judgment and verification.

## Repository Layout

```text
skills/
├── LICENSE
├── README.md
├── README.zh-CN.md
└── skills/
    ├── tidy/
    │   ├── SKILL.md
    │   ├── references/
    │   │   └── guards.md
    │   └── evals/
    │       └── trigger-evals.json
    ├── end/
    │   ├── SKILL.md
    │   └── evals/
    │       └── trigger-evals.json
    ├── issues/
    │   ├── SKILL.md
    │   └── evals/
    │       ├── evals.json
    │       ├── files/
    │       │   └── ISSUES.md
    │       └── trigger-evals.json
    └── agent-team/
        └── SKILL.md
```

## Evals & Compatibility

- `end`, `issues` and `tidy` include `evals/trigger-evals.json` with balanced positive and near-miss prompts (English and Chinese) to verify trigger precision and prevent false activation on pauses, generic note-taking, or status questions.
- Every skill is plain Markdown workflow guidance and works across any agent system that supports reusable instruction directories (`SKILL.md`).

## License

[MIT](./LICENSE) © 2026 leon4z
