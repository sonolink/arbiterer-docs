---
icon: lucide/rocket
---

# Getting started

## Install the GitHub App

Install the [Arbiterer GitHub App](https://github.com/apps/arbiterer){ target="_blank" rel="noopener noreferrer" } and grant it access to each repository where the workflow will run. The app posts the comment that guides contributors through linking their accounts.

## Add the workflow

Save this as `.github/workflows/arbiterer.yml` on your default branch.

!!! warning "Keep pull request code separate"

    Use `pull_request_target` so pull requests from forks run the workflow and rules from the base branch. Keep steps that execute pull request code in a separate workflow.

    GitHub blocks `pull_request_target` by default in public repositories. If yours is public, add an event rule that allows it in **Settings → Actions → Policies**, scoped to `.github/workflows/arbiterer.yml`. Private and internal repositories are unaffected. See [Securely using `pull_request_target`](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target#default-policy-for-pull_request_target){ target="_blank" rel="noopener noreferrer" } and [Governing execution of GitHub Actions workflows](https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution){ target="_blank" rel="noopener noreferrer" }.

```yaml
name: Arbiterer

on:
  pull_request_target:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  id-token: write

jobs:
  arbiterer:
    runs-on: ubuntu-latest
    steps:
      - uses: sonolink/arbiterer@v1
```

This workflow requires a linked Discord account. To add a community policy, copy the `with:` block from one of the [rules examples](index.md#rules-examples) into the Arbiterer step. Replace sample IDs and thresholds and keep Discord IDs quoted.

## Workflow permissions

| Permission | Purpose |
| --- | --- |
| `contents: read` | Read repository metadata. |
| `id-token: write` | Let Arbiterer verify the workflow’s repository identity using GitHub OIDC. |
| `pull-requests: write` | Enable closing and reopening when you set `close-on-failure: true`. |

Keep `reopened` in the event types when enabling automatic closing and reopening. See the [workflows in use](index.md#workflows-in-use) for complete configurations with this option enabled.
