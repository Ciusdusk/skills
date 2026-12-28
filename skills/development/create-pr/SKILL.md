---
name: create-pr
description: Create a GitHub pull request from a committed and pushed branch. Use when the user asks to open a PR.
---

# Create PR

## Prerequisites

Identify the Git repository, current named branch, and intended base branch. Read the repository's guidance; resolve the base from the user's request, repository conventions, or the remote default branch. Clarify any ambiguity.

Ensure the base exists, the head and base differ, there are changes to propose, and the remote head matches the local HEAD. Inform the user of any uncommitted changes without including or modifying them.

If an open PR already exists for the same source repository, head, and base, return its URL instead.

## Workflow

Inspect the commits and full diff against the current remote base (`git diff <base-ref>...HEAD`). Generate a concise title following repository conventions, or Conventional Commits when none are specified.

Read `.github/pull_request_template.md` from the target repository root, or the repository's designated PR template. Preserve its required structure. If no template exists, explain the motivation, main changes, actual verification and limitations, material merge risks, and any relevant issue. Use a visual when it helps explain the change.

Present the target repository, head and base branches, title, complete body, and intended PR state for explicit approval.

After approval, recheck the reviewed remote revisions. If they or the approved draft change, obtain fresh approval. Create the PR using the GitHub connector or:

```bash
gh pr create --repo "$repo" --head "$head" --base "$base" \
  --title "$title" --body-file "$body_file"
```

Keep the body file outside the repository. Add `--draft` if a draft was approved. For a fork, explicitly resolve the source repository.

Verify the published PR against the approved details with `gh pr view` or the connector. Return its URL and status. If creation is uncertain, check for an existing PR before retrying.

## Constraints

This skill only creates pull requests. Preserve the working tree and do not stage, commit, push, merge, or edit existing PRs. Do not use `gh pr create --dry-run` as a preview, because it may push changes.

Stop if a required prerequisite cannot be verified or approval is missing. Never claim verification that did not occur.
