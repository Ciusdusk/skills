# Issue tracker

Use Linear through the connected Linear plugin.

Use the team and project in [project configuration](../project.md).
Do not create duplicate GitHub issues for internal work. Link external
GitHub issues to Linear when relevant.

## Conventions

- Publish specs as parent issues.
- Create implementation tickets as sub-issues.
- Reference issues by their Linear identifier or URL.
- Record dependencies using Linear issue relations.
- Append discussions and findings as comments.
- Preserve existing workflow states and unrelated labels.

## Issue creation

Create a Linear issue for work that has a clear, defined
outcome and warrants independent tracking.

Both the user and Codex may create issues. The same
conventions apply regardless of who creates them.

Create an issue for:

- New features and enhancements.
- Bug fixes, refactoring, and performance improvements.
- Documentation and development workflow changes.
- Research or investigations with a defined deliverable.
- Independent follow-up work discovered during development.

Do not create a separate issue for:

- Discussions, questions, or exploratory ideas without
  a defined outcome.
- Implementation details within an existing issue's scope.
- Review feedback addressed within the same PR.

Check for existing issues before creating a new one.
Set an assignee and priority where meaningful. Use milestones when appropriate.

Codex may automatically create issues in Backlog for
independent work discovered during development. Do not
expand the current issue's scope without user approval.

## Triage

Use [Linear Triage](https://linear.app/docs/triage) for incoming requests
that need evaluation. Work already accepted by the team can go directly
to Backlog. Use native triage actions instead of custom triage labels.

- **Accept** work the team agrees to track.
- **Decline** requests the team will not pursue and record the reason.
- Mark a request as **Duplicate** and merge it into the existing issue.
- **Snooze** requests that need a later decision.

If information is missing, ask for it in a comment and keep the issue
in Triage or snooze it until follow-up.

## Issue status transitions

The user controls planning and cancellation. Codex keeps issue status
in sync with development progress. The following defaults apply:

| Transition | Who decides | When |
| --- | --- | --- |
| Triage → Backlog | User | The team accepts the request for tracking. |
| Backlog → Todo | User | Work is planned for the near term, with clear scope and acceptance criteria. |
| Todo → Backlog | User | Work is deferred. |
| Todo → In Progress | Codex | Work starts. |
| In Progress → In Review | Codex | The PR is open and ready for review. |
| In Review → In Progress | Codex | Review or CI requires changes. |
| In Review → Done | Codex | The PR is merged and all acceptance criteria are met. |
| Any open status → Canceled | User | The work will no longer be pursued. |
| Any open status → Duplicate | Codex | An existing issue is confirmed to cover the same work. |

## Issue titles

Write short, clear titles in English. Start with an imperative verb,
followed by the object and any context needed to identify the task.

- Use sentence case and omit ending punctuation.
- Use labels for issue types. Omit prefixes such as `feat:`, `fix:`, and `[Bug]`.
- Omit the Linear issue identifier.

Examples:

- Add configuration export
- Fix missing export metadata
- Evaluate alternative storage formats

## Issue descriptions

Backlog issues may have only a title. Before moving an issue to Todo,
add the details needed to start work and clear, verifiable acceptance
criteria.

Write descriptions in English using Markdown. For simple tasks, omit
Context and Scope when the title and acceptance criteria are sufficient.

- **Context** explains why the work is needed.
- **Scope** defines what the work includes.
- **Acceptance criteria** are a checklist of verifiable outcomes.

## Type labels

Choose exactly one lowercase type label based on the issue's primary purpose.
Use the same type for the branch prefix and PR title. Choose each commit's
type based on the changes in that commit.

The types follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
and common extensions. This convention adds `research` for exploratory work.

| Type | Purpose |
| --- | --- |
| `feat` | Add functionality |
| `fix` | Correct a defect |
| `docs` | Update documentation or written guidelines |
| `style` | Adjust code formatting without changing behavior |
| `refactor` | Restructure code without changing external behavior |
| `perf` | Improve performance |
| `test` | Add or update tests |
| `build` | Change the build system or dependencies |
| `ci` | Update CI/CD configuration or workflows |
| `chore` | Perform other maintenance |
| `revert` | Undo a previous change |
| `research` | Investigate options or validate feasibility |
