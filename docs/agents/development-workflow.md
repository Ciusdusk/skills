# Development workflow

Use one short-lived branch and one PR per implementation
issue. Keep `main` stable.

Manage issues in Linear following the
[issue tracker conventions](issue-tracker.md).

![Development workflow](./assets/development-workflow.svg)

## Start development

1. Read the Linear issue, dependencies, and acceptance
   criteria. Confirm the issue is ready for implementation.
   Clarify material ambiguities before implementation.
   Move it to In Progress when work starts.
2. Before creating or switching branches, check `git status` for staged
   changes, unstaged changes, and untracked files. Work within the agreed scope.
   - If all changes belong to the target issue, carry them over only if Git
     can preserve both the files and their staging state. Never force a switch.
   - If any changes are unrelated or their ownership is unclear, leave the
     current worktree untouched and use a separate worktree for the target issue.
   - Do not run `git stash`, `git reset`, or discard changes without explicit
     user approval.
3. Reuse the current working directory by default. When working on independent
   issues in parallel in the same repository, use a separate Git worktree for
   each issue. Keep the current task in place and create a worktree for each
   additional task unless its branch is already checked out in one.

### New branch

Use `<type>/<issue-id>-<short-description>` with the issue's type label,
lowercase Linear identifier, and a short English description in kebab-case.

Fetch from `origin` and branch directly from the updated remote-tracking
branch for the default branch (`origin/main` by default). For example,
when reusing the current working directory:

```sh
git fetch origin &&
git switch --no-track -c docs/eng-123-refine-agent-workflow origin/main
```

If the remote has no default branch yet, branch from local `main` and
report the pending first push.

### Existing branch

If the issue branch is already checked out, resume work in that worktree.
Otherwise, use `git switch <branch>` in the current directory or create a
separate worktree for parallel work. Do not automatically merge or rebase
when resuming work.

## Verify and commit locally

### Verification

Start with the smallest relevant checks during development. Before committing,
verify the changes against the applicable acceptance criteria. Select checks
by actual impact and risk, using the [project commands](../project.md).

For code changes, run lint and format checks, review formatting changes, and
run tests covering affected behavior. Run the full test suite locally for
broad or high-risk changes, including changes to core modules, public APIs,
or dependencies.

| Change | What to verify |
| --- | --- |
| `feat` | Add or update tests for new behavior and realistic failure cases. |
| `fix` | Reproduce the bug and verify a regression test fails before the fix and passes afterward. |
| `refactor` | Run the same tests before and after the change to confirm behavior is preserved. |
| `perf` | Compare performance before and after under equivalent conditions and check for regressions. |
| `test` | Run the new or modified tests. |
| `style` | Confirm formatting changes preserve behavior. |
| `docs` | Check accuracy, scope, links, examples, and formatting. |
| `build` | Check dependency and lockfile consistency and verify installation or build as applicable. |
| `ci` | Validate configuration syntax and workflow logic. Run applicable checks locally. |
| `chore` | Verify the affected tools, files, or processes. |
| `revert` | Confirm the intended changes were reversed and run relevant regression tests. |
| `research` | Check that evidence supports the conclusions and results are reproducible. |

If verification fails, report the failure and do not commit without explicit
user approval.

### Stage and commit

- Before staging, review `git status`, `git diff`, and `git diff --staged`.
  Inspect any untracked files you intend to add.
- Preserve the user's staged changes. Do not unstage, overwrite, or commit
  them without explicit user approval.
- Stage only the intended changes. Use `git add <file>` for whole files and
  `git add -p` to select individual hunks in files with mixed changes.
- Use `git add .` or `git add -A` only after reviewing every affected change.
- Before committing, inspect `git diff --staged` for unrelated edits,
  credentials, and private notes. Run `git diff --staged --check`.
- Keep each commit focused on one complete, independently reviewable change.
  Group related implementation, tests, and documentation together. Separate
  unrelated refactoring, formatting, and other tasks. Split commits by purpose
  rather than file or line count. Keep the project buildable and testable
  after each commit whenever possible.

### Automatic commits and permissions

Codex may run `git add` and `git commit` locally without further approval.
Commit when one independent unit of work is complete, all relevant checks
pass, and review of the staged diff confirms that every change is authorized.
Honor any user request to defer commits.

Obtain explicit user approval before running `git commit --amend`,
`git rebase`, `git reset`, or `git push`. Any other history rewrite also
requires explicit user approval.

After each commit, report its ID and subject, verification results, and
any remaining uncommitted changes.

### Commit messages

Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
For simple changes, use only the subject.

```text
<type>(<scope>): <description> (<issue-id>)

[optional body]

[optional footer]
```

- Choose the [type](issue-tracker.md#type-labels) that describes this commit.
- Include the affected module as the scope by default. You may omit it for
  changes spanning multiple modules or affecting the entire project.
- Start the English description with a lowercase imperative verb. Omit the
  final period and append the Linear identifier in parentheses.
- For complex changes, use the body to explain the motivation, relevant
  context, or design decisions.
- For breaking changes, add `!` before the colon or use a `BREAKING CHANGE:`
  footer to explain the incompatibility. You may use both.

An initial bootstrap commit before issue tracking begins may omit the issue ID.

Examples:

```text
docs(agents): define commit granularity (ENG-123)
```

```text
feat(api)!: remove legacy authentication (ENG-124)

BREAKING CHANGE: Clients must use OAuth 2.0.
```

## Publish and review

Report the branch, commit IDs, checks and remaining risks. Stop before any
push, PR creation or merge the user has not explicitly approved. Approval for one
action never implies approval for the next.

1. **Push** only the approved branch and commits. Before each push, verify
   the remote, target branch, outgoing commits, and local working tree.
   - Obtain separate user approval for each push, including review fixes.
     The user may explicitly authorize Codex to push autonomously to the
     current issue's branch until its PR is merged or approval is revoked.
     This does not authorize PR creation or merge.
   - Push milestones, changes ready for a PR, or review fixes as needed.
     Use `git push -u origin <branch>` on the first push to set the upstream.
     Use `git push` afterward only after confirming the destination.
   - Keep routine changes off `main`. Its initial push requires separate
     approval. If a push fails, investigate before retrying. Never force-push
     without explicit approval for that operation.
2. **Create a PR** targeting `main`.
   - Confirm no open PR already covers the branch.
   - Use the `create-pr` skill when available, even if the user does not
     name it. If unavailable, report the reason and follow this workflow.
   - Follow the [commit subject convention](#commit-messages) for the title.
     Use the Linear issue's type and summarize the entire PR, for example
     `docs(agents): refine development workflow (ENG-123)`.
   - Write the description in English Markdown following the repository
     PR template when available. Otherwise, use four sections:
     - **Summary** explains why the change is needed.
     - **Changes** lists the main changes.
     - **Verification** describes the checks performed and their results.
     - **Related Issue** links to the Linear issue with a clickable Markdown
       link whose URL comes from Linear.
   - Add **Design Decisions**, **Breaking Changes**, or **Screenshots** when
     they help reviewers understand the change.
   - Present the target repository, head and base, title, complete body, and
     intended PR state for explicit approval before creating it.
   - By default, open a PR for review after completing the agreed work.
     Open a draft earlier only when early feedback, coordination, or CI
     results would help. Keep the Linear issue In Progress while in draft.
   - Before opening a PR for review or marking a draft ready, confirm the
     work is complete, required local checks pass, the full diff has been
     reviewed, and all relevant commits have been pushed. Obtain explicit
     user approval for the action, then move the Linear issue to In Review.
3. **Review** the full PR diff against the issue scope and acceptance criteria.
   Check for correctness, security and performance risks, missing tests,
   unrelated changes, and unnecessary complexity. Codex may review and fix
   issues within scope without further approval. Revalidate fixes, follow
   the push approval rules, and check CI on the latest revision.
4. **Merge** only when all of the following conditions are met:
   - The PR is ready for review and meets the issue's acceptance criteria.
   - Configured CI passes on the latest revision. If CI is not configured,
     record applicable local checks and explicitly report that CI is absent.
   - All blocking review findings are resolved.
   - There are no merge conflicts.
   - The user explicitly approves the merge.

   Use **Squash and merge** by default so each PR adds one commit to `main`.
   Obtain explicit user confirmation before using any other merge method.
   Use **Rebase and merge** when individual changes should remain separate
   in a linear history. Use **Create a merge commit** when the original
   commits and branch history must be preserved.

Record progress and evidence in [Linear](issue-tracker.md), including commit
IDs and the PR link when available. Mark Done only after the PR is merged
and the acceptance criteria are met.

## After merge

1. Confirm GitHub reports the PR as merged into `main`. Record the PR URL,
   the final PR head SHA, and the resulting commit SHA on `main`.
2. Leave remote branch deletion to GitHub's automatic head branch deletion
   setting. Run `git fetch --prune origin` to refresh remote-tracking branches.
3. Check `git worktree list` and `git status`. In a clean, available worktree,
   switch to `main` if needed and run `git pull --ff-only origin main`.
   Do not interrupt another task or reset a divergent branch.
4. Before cleanup, confirm the local issue branch tip matches the final PR
   head SHA and there are no uncommitted changes. Check for untracked and
   ignored files worth keeping, including `.env`. If any must be preserved,
   skip worktree removal and report the files to the user.
   From outside the directory,
   remove only a clean temporary worktree created for this task with
   `git worktree remove <path>`. Forced removal requires explicit user approval.
5. Confirm no worktree still uses the issue branch, then run
   `git branch -d <branch>`. If Git rejects it as unmerged after a confirmed
   squash merge, Codex may use `git branch -D <branch>` only when all cleanup
   checks above passed. Any other forced deletion requires explicit approval.
6. Record the PR link and resulting commit SHA in Linear. Mark the issue Done
   once the acceptance criteria are met. Report the merge, cleanup results,
   and any remaining work.

If a safety check fails or cannot be verified, preserve the affected worktree
and branch, report the reason, and continue independent steps.
