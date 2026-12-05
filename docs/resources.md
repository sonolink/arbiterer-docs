---
icon: lucide/book-open
---

# Resources

## Discord API

- [:lucide-book-open: Discord API reference](https://docs.discord.com/developers/reference){ target="_blank" rel="noopener noreferrer" } covers API conventions and data types.
- [User Object](https://docs.discord.com/developers/resources/user#user-object){ target="_blank" rel="noopener noreferrer" } lists the account fields available through `user`, including the account ID and MFA status.
- [Guild Member Object](https://docs.discord.com/developers/resources/guild#guild-member-object){ target="_blank" rel="noopener noreferrer" } shows the membership payload you get from `resolveMember(guildId)`, including role IDs, join time, and screening status.
- [Role Object](https://docs.discord.com/developers/topics/permissions#role-object){ target="_blank" rel="noopener noreferrer" } explains role IDs and permissions.
- [Snowflakes](https://docs.discord.com/developers/reference#snowflakes){ target="_blank" rel="noopener noreferrer" } explains how Discord IDs encode creation timestamps.

## GitHub Actions

- [:lucide-shield-check: Workflow permissions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions){ target="_blank" rel="noopener noreferrer" } explains how to set permissions for workflows and jobs.
- [`pull_request_target`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request_target){ target="_blank" rel="noopener noreferrer" } describes the trigger used in the example workflows and how it handles fork pull requests.
- [Securely using `pull_request_target`](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target#default-policy-for-pull_request_target){ target="_blank" rel="noopener noreferrer" } explains the default policy that blocks the event in public repositories and how to allow it safely.
- [Governing execution of GitHub Actions workflows](https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution){ target="_blank" rel="noopener noreferrer" } shows how to create an Actions policy that permits `pull_request_target` for a workflow.
- [Author associations](https://docs.github.com/en/graphql/reference/issues#enum-commentauthorassociation){ target="_blank" rel="noopener noreferrer" } lists the values you can use in `exempt-associations`.
- [`@actions/core`](https://github.com/actions/toolkit/tree/0c3a9c332b678ff1e776f93d728a4ad279803abe/packages/core){ target="_blank" rel="noopener noreferrer" } documents workflow helpers such as `core.setFailed()`.

## JavaScript

[:lucide-code-xml: MDN JavaScript reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference){ target="_blank" rel="noopener noreferrer" }
