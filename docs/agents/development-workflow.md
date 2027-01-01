# Development workflow

Use one short-lived branch and PR per implementation issue. Keep `main` stable.
Follow [issue conventions](issue-tracker.md). Report shared-rule defects to
`Ciusdusk/project-templates`. Keep project additions in `project-workflow.md`
and permissions in `.agents/agent-permissions.yml`. Project rules may add
constraints, never permissions.

## Start development

1. Read the Linear issue, dependencies and acceptance criteria. Resolve material
   ambiguity, then move the issue to In Progress.
2. Read current guidance from the updated default branch before planning:
   `git fetch origin` and `git show origin/main:<path>`. Use the repository's
   actual default branch. Do not update another active worktree.
3. Check `git status` before switching or branching. Carry changes only when
   Git preserves their files and staging. Otherwise leave the worktree untouched
   and use another worktree. Never force a switch, stash, reset or discard
   without explicit approval.
4. Reuse the current worktree by default. Use a separate worktree for parallel
   issues and keep the current task in place.

### Branches

Use `<type>/<issue-id>-<short-description>` with a lowercase Linear ID and
English kebab-case description. Create from updated `origin/main`:

```sh
git fetch origin &&
git switch --no-track -c docs/eng-123-refine-agent-workflow origin/main
```

If the remote has no default branch, use local `main` and report the pending
first push. Resume an existing branch without automatic merge or rebase.

## Verify and commit locally

Run the smallest relevant checks while developing and all applicable checks
before committing, using [project commands](../project.md). Code changes need
lint, format and realistic tests. Broad or high-risk changes need the full
suite. Verify documentation links and examples, CI syntax and logic, build
consistency, and research evidence when those areas change. A failed check
must be reported and blocks commit without explicit approval.

| Type | Minimum verification |
| --- | --- |
| `feat`, `fix`, `refactor`, `perf` | Relevant tests, including regression or before/after evidence |
| `test` | New or changed tests |
| `style` | Formatting preserves behavior |
| `docs` | Accuracy, scope, links and examples |
| `build` | Dependency and lockfile consistency |
| `ci` | Configuration syntax and workflow logic |
| `chore` | Affected tools or processes |
| `revert` | Intended reversal and relevant regression checks |
| `research` | Reproducible evidence supporting conclusions |

### Agent permissions

Read `.agents/agent-permissions.yml` before configurable operations. Missing
or invalid settings mean `false`. It covers local Git, remote Git, PR, Linear,
worktree and verification actions. It cannot permit changing another worktree.
User approval remains required wherever this workflow says so. Keep high-risk
operations disabled unless a specific project need is documented.

### Local commits

Before committing, use the `code-review` skill against the target branch. If
unavailable, review against repository standards and issue acceptance criteria.
Resolve findings and rerun relevant checks.

After a verified and reviewed independent unit, propose a
[commit message](#commit-messages). Stage and commit only on request unless
`local.auto_commit: true`, and auto-stage only when `local.auto_stage: true`.
Always honor a request to defer.

Before staging, inspect `git status`, `git diff`, `git diff --staged` and every
intended untracked file. Preserve existing staging, stage only authorized
changes, inspect the staged diff, run `git diff --staged --check`, and keep
commits focused. Never amend, rebase, reset or rewrite history without explicit
approval. Report each commit, its checks and remaining changes.

### Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>(<scope>): <description> (<issue-id>)
```

Use the affected module as scope when useful, omit the final period, and start
the English description with a lowercase imperative verb. Complex or breaking
changes may add a body, `!`, or `BREAKING CHANGE:`. Bootstrap commits may omit
the issue ID.

## Publish and review

Report the branch, commits, checks and risks. Stop before any unapproved push,
PR creation or merge. Approval for one action does not authorize another.

1. **Push.** Verify remote, branch, outgoing commits and worktree. Obtain
   approval for every push, including fixes, unless the user explicitly allows
   autonomous pushes to this issue branch until its PR merges. Never push
   routine work to `main` or force-push without explicit approval.
2. **Create a PR.** Confirm no covering PR exists. Use `create-pr` when
   available. Target `main`, follow the commit subject convention, and use the
   repository template or these English sections: Summary, Changes,
   Verification and Related Issue. Add Design Decisions, Breaking Changes or
   Screenshots when useful. Present target, head, base, title, body and draft
   state for approval before creation. Keep drafts In Progress. Before review,
   verify the full diff, checks and pushed commits, obtain approval, then move
   the issue to In Review.
3. **PR review.** Confirm the final diff and applicable checks. Reuse the
   pre-commit review for unchanged code; review new changes, revalidate fixes
   and obey push approval rules.
4. **Merge.** Require a ready PR, passing CI or recorded applicable local
   checks, resolved blockers, no conflicts and explicit approval. Squash by
   default. Ordinary squash subjects are
   `Merge PR #<number>: <Description> (<issue-id>)`, stripping the Conventional
   Commit prefix and capitalizing the first word. Only verified template-sync
   automation may merge its own PR, using
   `Sync: shared templates from <owner>/<repo>@<short-sha>`.
   Use rebase or a merge commit only with explicit confirmation.

## Handoff

Before pausing, compare Linear status and evidence with the work. Apply only
authorized transitions and report checks, commits, PR link, blockers and the
next action. A completed PR is not complete until local cleanup is addressed.

## After merge

Confirm the PR URL, final head SHA and resulting `main` SHA. Run
`git fetch --prune origin`, inspect worktrees and status, and fast-forward a
clean available worktree to `origin/main`. Do not interrupt another task or
reset divergence. Remove only a clean temporary worktree created for this task.
Preserve untracked or ignored files worth keeping. Confirm no worktree uses the
branch, then delete it normally. A confirmed squash merge permits forced branch
deletion only after all cleanup checks pass. Record the PR and resulting SHA in
Linear and mark the issue Done only when acceptance criteria are met. If a
safety check fails, preserve the worktree and report why.
