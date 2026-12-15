---
name: create-pr
description: Create a GitHub pull request by reading branch name, fetching Linear issue context, following the repo PR template, and confirming testing with the user before submitting. Supports sub-PRs for incremental work.
tools:
  - mcp:github
  - mcp:linear
---

# Create PR

## Step 1: Read the branch

Run `git branch --show-current` to get the branch name. Extract the Linear issue ID from it (e.g. `DIS-1516` from `dis-1516-some-description`).

**Detect sub-PR:** If the branch follows the pattern `<issue-id>/<sub-feature>` (e.g. `dis-1462/market-tile-actions`), this is a sub-PR. The base branch should be the master branch for that issue: `<issue-id>/<master-branch-name>`. Find the master branch by listing remote branches matching the issue ID prefix and picking the one that has an open PR targeting `master`.

## Step 2: Fetch Linear issue

Use the Linear MCP (if available) to fetch the issue by ID. Pull out the title and description for context. If Linear is unavailable, derive context from the branch name and git log.

## Step 3: Read the PR template

Look for a PR template in the repo: check `pull_request_template.md`, `.github/pull_request_template.md`, or `.github/PULL_REQUEST_TEMPLATE.md`. Use whatever template exists.

## Step 4: Review the diff

Run `git diff <base>...HEAD --stat` and `git log <base>...HEAD --oneline` to understand the scope of changes. Use the correct base branch (master for regular PRs, the master branch for sub-PRs).

## Step 5: Draft the PR

Follow the template structure. Keep it VERY SHORT. Respect the reviewer's time and intelligence, they can read the diff so no reason to re-state the code:
- **Title**: `[ISSUE-ID] <concise description>` — use the Linear issue title if available
- **Summary**: 1–3 sentences on what and why
- **Changes**: bullet points of the actual code changes. Simplified for a quick overview
- **Testing / Screenshots**: Leave blank for now — ask the user (see Step 6)
- Skip or omit sections that aren't relevant

## Step 7: Create the PR

Use `mcp:github/create_pull_request` targeting the correct base branch:
- **Regular PR**: target `master`
- **Sub-PR**: target the master branch for that issue (e.g. `dis-1462/updated-item-tile-to-web`)

## Step 8: Update master PR (sub-PRs only)

If this is a sub-PR, update the master PR's body to add a link to the new sub-PR in the "Sub-PRs" section. Use `mcp:github/update_pull_request` to append the link.

## Branch naming convention

- **Master branch**: `<issue-id>/<description>` (e.g. `dis-1462/updated-item-tile-to-web`)
- **Sub-branches**: `<issue-id>/<sub-feature>` (e.g. `dis-1462/market-tile-actions`)

This uses the issue ID as a directory prefix so all related branches are grouped and Git allows the `/` separator.
