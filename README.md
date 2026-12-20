# .github

Organization-wide defaults for sunrise-hq. This repo is **public** on purpose: GitHub only applies org-wide templates and shows the org profile README from a public `.github` repo.

## Org profile

`profile/README.md` is shown on the public profile at [github.com/sunrise-hq](https://github.com/sunrise-hq). Anyone can see it, so keep it free of internal details.

The members-only version lives in the private [`.github-private`](https://github.com/sunrise-hq/.github-private) repo.

## Issue and PR templates

Every repo in the org that has no `.github/ISSUE_TEMPLATE/` or `pull_request_template.md` of its own uses the ones here.

- **Issue forms:** Bug, Feature, Task. Each sets the matching issue type. Blank issues are off.
- **Pull request template:** links the issue (`Fixes #`), explains the change, and has a test checklist.

To change a template for every repo, edit it here. To override it for one repo,
add the same file to that repo's `.github/` folder.

All work is tracked on the org's **Engineering** project.

> ⚠️ Since this repo is public, never commit secrets, client names or internal links here.
