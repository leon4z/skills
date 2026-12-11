---
name: end
description: Use when closing out a coding task to verify outcome disposition and audit or clean up temporary git worktrees, branches, and task artifacts. Trigger on explicit closeout requests (such as `$end`, `/end`, "wrap up", "clean up temporary worktrees/branches", or "audit leftover artifacts"), when work is delivered and merged into the default branch, or when an experiment/attempt is explicitly abandoned. Keep read-only when asked only to audit or inspect without modifying. Do not trigger for pauses, handoffs, status checks (e.g. "pause here", "let's stop for today", "are we done?", "先暂停", "今天先到这里", "做完了吗"), or simple acknowledgements ("thanks", "ok").
---

# Task Closeout

Temporary worktrees exist only for a specific task or experiment. Closeout follows the outcome of that work:

- **Delivered work**: Confirm the changes are merged into the default branch (e.g., `main`), verified/accepted, and—when deployment is involved—running normally in production/live environment before cleaning up the task's temporary worktrees, branches, and artifacts.
- **Explicitly abandoned attempts**: Remove the attempt's unmerged drafts, temporary worktrees, temporary branches, and disposable artifacts directly without committing, merging, or backing them up first.

**Authorization default**: By default, audit first, present the categorized cleanup plan, and ask for confirmation before deleting temporary worktrees, branches, or artifacts. If the user has granted standing cleanup authorization in the current request or in their own user/project rules, execute cleanup directly without asking again. Only retain a temporary branch or worktree past closeout when the user explicitly requests long-running experimentation or independent iteration.

## Triggers and Scope

- Trigger this skill when a task reaches completion, an attempt is explicitly abandoned, the user asks to wrap up/close out, or the skill is invoked directly (e.g., `$end`, `/end`). When the user asks only to audit or inspect without modifying (e.g., "audit only", "don't delete yet", "只盘点"), stay strictly read-only.
- **Bind cleanup to merge or abandonment when authorized**: When standing cleanup authorization is present and a merge into the default branch (plus verification/live checks) or explicit abandonment happens in the current session, immediately run `git worktree remove`, delete temporary branches, clean up disposable artifacts, and verify in the same turn rather than waiting for a separate closeout command.
- Phrases such as "pause here", "let's stop for today", "hand off and continue later", or "are we done?" (and equivalents like "先暂停", "今天先到这里", "交接后继续开发", "做完了吗") indicate a pause, handoff, or status check—never treat them as task completion. Standalone acknowledgements ("thanks", "ok", "谢谢", "好的") do not trigger closeout automatically.
- Audit before acting, and re-verify every affected entry after cleanup. If the user resumes development later, re-audit newly added or changed resources.
- Determine the affected repositories and directories from the current conversation, task documents, and existing resource records. Do not guess undocumented historical scope; ask concisely only when unclear ownership materially affects the decision.
- For plain explanations or small tasks that created no temporary resources, state briefly that there is nothing to clean up—do not create task folders, reports, or logs solely to satisfy a checklist.

## Task Resource Hygiene

Work directly in the primary worktree by default. Create a linked worktree only for genuine parallel writes or when uncommitted changes in the primary worktree prevent switching branches. Do not create persistent worktrees for read-only reviews, load tests, or one-off verification scripts (place ephemeral script temp directories under `/tmp` and clean them up on exit). When isolation is truly needed, record temporary worktrees, branches, and out-of-tree temp directories in the task's existing tracking or implementation notes, along with any other resources that have downstream consumers:

| Resource Path or ID | Origin | Purpose | Active Consumers | Expected Disposition |
| --- | --- | --- | --- | --- |
| Actual path or identifier | Created by this task / Reused / Pre-existing / Unverified | One-line summary | Verified references or unknown | Keep for delivery / Temporary (cleanable) / Needs confirmation |

Record only resources relevant to closeout—do not create per-file inventories or duplicate source diffs that Git already tracks. Use the current conversation when no task doc exists; a read-only audit must not create or update resource ledgers on its own. Leave origin and purpose as unknown when unverified rather than guessing from folder names or modification times.

## Closeout Checklist

Check each applicable item within the current task's scope. Note anything not verified and why. Briefly pass over items that do not apply.

1. **Audit each repository.** Inspect all relevant worktrees, branches, staged/unstaged/untracked changes, and task-relevant ignored files to confirm ownership and active dependencies. When delivery involves a remote, run read-only queries against the real remote's target branch and commits.
2. **Confirm outcome disposition.** For delivered work, verify it is merged into the default branch (e.g., `main`), accepted/verified, and running normally if deployed. For explicitly abandoned attempts, confirm the cleanup boundary so only attempt-owned drafts and temporary resources are marked for removal.
3. **Clean up and verify.** Reclaim eligible items from either path (after confirmation unless standing authorization applies). Verify with `git worktree list`, branch listings, and path existence checks that temporary worktrees are unregistered and removed from disk, temporary branches and disposable artifacts are gone, and the official primary entry point and default branch remain healthy. Mark a task closed or archived only after cleanup and verification pass. Skip this step in read-only audit mode.

## Gathering Evidence

Choose verification methods based on the actual resources involved. Prefer existing tools and project-local paths; do not install new tools or run whole-disk scans.

**Git and Worktrees**

- Run checks inside each actual Git repository; a parent workspace directory may not itself be a Git repo. Set `GIT_OPTIONAL_LOCKS=0` on read-only Git commands to avoid unnecessary index lock contention.
- Inspect relevant worktrees, branches, `HEAD`, and uncommitted/untracked files; check ignored files only along paths relevant to this task (especially local configs, verification outputs, and indexes).
- Cite concrete evidence for merged status (remote state, PR records, or local commit ancestry). Use `git ls-remote` or repository APIs to inspect the real remote without mutating local refs during an audit; state explicitly when only local refs were checked and remote state is unverified. For squash or rebase merges, verify via PR records or diff/content comparison.
- A merged branch does not automatically make a worktree safe to delete: also check for uncommitted changes, ignored files, running processes, and external tool references.
- Before recommending removal of a primary worktree, check `git-common-dir` and verify whether other linked worktrees depend on its shared Git metadata—never rely on a clean working tree alone.

**Files, Environments, and Tools**

- Inspect only temporary scripts, caches, screenshots, evaluation outputs, backups, indexes, dependency environments, and config references created or modified by this task.
- Distinguish temporary experiments from durable capabilities: long-lived utility scripts, active indexes, and maintenance docs are not deletable merely because they live in `local/`/`tmp/` or are gitignored.
- Verify running processes or services by identity, working directory/mounts, and active consumers—never infer ownership solely from port number, process name, or file age. Do not print full process arguments or environment variables that may contain secrets.
- For credentials or secret files, record only file path, purpose, and ownership—never read or display secret values, copy them into summaries, or create extra secret backups for closeout. Do not check validity or rotate credentials unless explicitly requested.
- Never stop live services, delete databases/volumes, or cancel recurring jobs merely because a local task finished; list ongoing operational resources as `Keep` with their purpose.

## Classification and Boundaries

Assign each relevant resource to a single category with supporting evidence and prerequisites:

- **Cleanable**: Ownership and temporary purpose are clear, work is delivered or explicitly abandoned, and no other consumer depends on it. Eligible for removal at closeout (directly if authorized, otherwise after user confirmation); list as a cleanup candidate during read-only audits.
- **Keep**: Official deliverables, resources with verified active dependencies, and branches or worktrees the user explicitly designated for long-term iteration.
- **Incomplete / Blocked**: Intended deliverables not yet merged, or unclear ownership / active dependencies. Identify the blocker while cleaning up other eligible resources; closeout remains in progress while eligible cleanup items remain.

Remove only temporary worktrees, temporary branches, verification copies, historical scratch backups, and disposable artifacts owned by the current task once delivered or explicitly abandoned. Check remote state before removing remote temporary branches, keeping strictly within single-purpose branches created for this task with no other consumers. Official primary worktrees and shared Git metadata remain the ongoing maintenance entry points.

Commits, pushes, merges, and deployments still require their own respective authorization. Changes from other tasks or contributors, unmerged work still intended for delivery, active runtime dependencies, and resources with unclear ownership remain protected under existing boundaries. Unmerged changes owned by an explicitly abandoned attempt fall within cleanup scope once authorized. Re-verify according to the checklist after cleanup.

## Working with Existing Workflows

- When the project has existing task-tracking or archiving workflows, finish auditing, cleanup, and verification before marking the task archived; reuse existing task boundaries and records, and follow project-level rules as the entry point.
- Read-only audits must not automatically trigger commits, pushes, deployments, archiving agent sessions/conversations, or generating handoff docs; handle those only per the user's explicit request and existing workflows.
- If the user also authorizes persisting closeout notes, prefer updating an existing task document with a concise conclusion and path references; without write authorization, report results directly in the reply.

## Output

At the end of closeout, briefly summarize the official maintenance entry point, what was cleaned up, and any remaining items. When auditing read-only with resources present, use a concise table:

| Category | Resource | Rationale / Retained Purpose | Recommended Action |
| --- | --- | --- | --- |

Finish by stating the final deliverables and official development entry point. When cleanup actions were executed, report the actions taken, verification results, and any remaining follow-ups. If nothing needs cleanup, say so briefly.
