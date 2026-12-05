---
icon: lucide/house
---

# Arbiterer

Arbiterer is a GitHub Action that lets you use Discord account and server membership checks to decide who can contribute to a repository.

When someone opens a pull request, Arbiterer checks whether their GitHub account is linked to Discord. If they need to link, it posts a comment with a link and reruns the check after linking. Once the accounts are linked, Arbiterer evaluates any rules you’ve configured.

[:lucide-rocket: Set up Arbiterer](getting-started.md){ .md-button .md-button--primary }

## Rules examples

<div class="example-list" markdown>

- [:lucide-clock: Account age](account-age.md)

    Require a minimum Discord account age.

- [:lucide-users: Role or time in server](role-or-tenure.md)

    Accept a trusted role or a minimum membership duration.

- [:lucide-shield-check: Screening across servers](screening-across-servers.md)

    Accept screened members from any configured server.

- [:lucide-lock-keyhole: Two-factor authentication](require-mfa.md)

    Require two-factor authentication on the linked account.

- [:lucide-timer-off: Active server timeout](active-server-timeout.md)

    Pause contributions until a server timeout expires.

</div>

## Workflows in use

Both repositories require two-factor authentication, a Discord account at least 30 days old, and full membership in the SonoLink server after screening. The workflows pin the action to a commit, exempt repository owners and organization members, and enable automatic closing and reopening. See the [permissions guide](getting-started.md#workflow-permissions) for what that setup requires.

- [:lucide-git-pull-request: SonoLink repository workflow](https://github.com/sonolink/sonolink/blob/d4f9cc598db46c8d86ebd213a008c441405f2212/.github/workflows/arbiterer.yml){ target="_blank" rel="noopener noreferrer" }
- [:lucide-git-pull-request: Arbiterer repository workflow](https://github.com/sonolink/arbiterer/blob/b864fd907bfe80aad68df0d21ec1dea462d26d73/.github/workflows/arbiterer.yml){ target="_blank" rel="noopener noreferrer" }

Arbiterer is maintained by [SonoLink](https://github.com/sonolink){ target="_blank" rel="noopener noreferrer" } and released under the [Apache 2.0 license](https://github.com/sonolink/arbiterer/blob/b864fd907bfe80aad68df0d21ec1dea462d26d73/LICENSE){ target="_blank" rel="noopener noreferrer" }.
