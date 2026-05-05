# `.github`

Org-wide defaults for Builders Camp repos.

Anything in this repo applies to *every* repo in the org unless that repo overrides it locally.

## What's here

- **`profile/README.md`** — shown on the public org page at github.com/builders-camp
- **`.github/ISSUE_TEMPLATE/`** — the issue forms people see when opening an issue in any repo
- **`.github/PULL_REQUEST_TEMPLATE.md`** — default PR description template
- **`.github/CODEOWNERS`** — default reviewers for any PR

## How to override in a specific repo

Put a file at the same relative path inside that repo. Repo-local files win.

Example: if `website/` has its own `.github/CODEOWNERS`, it's used instead of this one for that repo only.

## When to edit something here vs. in a single repo

- **Edit here** if it should apply to every repo (e.g. you want a new issue type for all projects)
- **Edit in the repo** if it's specific to that codebase (e.g. website-only PR checklist items)
