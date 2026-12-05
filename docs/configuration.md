---
icon: lucide/sliders-horizontal
---

# Configuration

## Action inputs

All inputs are optional and go under `with:` in the Arbiterer step.

| Input                 | Default | Behavior                                                                                                                                                                                                                                                              |
| --------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rules`               | Empty   | Runs JavaScript against the linked Discord account. Leave empty for an account-linking check.                                                                                                                                                                         |
| `close-on-failure`    | `false` | Closes a failing pull request and reopens it when a later check passes. Requires [`pull-requests: write` and the `reopened` event](getting-started.md#workflow-permissions).                                                                                          |
| `comment-on-linked`   | `true`  | Posts a comment for linked authors. Set to `false` to post only when the author needs to act. Existing comments that request action are still updated.                                                                                                                |
| `exempt-associations` | Empty   | A comma-separated list of [GitHub author associations](https://docs.github.com/en/graphql/reference/issues#enum-commentauthorassociation){ target="_blank" rel="noopener noreferrer" }, such as `OWNER,MEMBER,COLLABORATOR`. Matching authors skip linking and rules. |
| `max-link-age`        | Empty   | Maximum age of a linked account before the author must link again. Accepts whole hours (`h`) or days (`d`), for example `24h` or `7d`. Leave empty to allow links indefinitely.                                                                                       |

## Rule API

| Name                           | What it provides                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `user`                         | The linked [Discord user object](https://docs.discord.com/developers/resources/user#user-object){ target="_blank" rel="noopener noreferrer" }, with fields such as [`id`](https://docs.discord.com/developers/resources/user#user-object:~:text=id,-snowflake){ target="_blank" rel="noopener noreferrer" title="The Discord account ID, supplied as a string." } and [`mfa_enabled`](https://docs.discord.com/developers/resources/user#user-object:~:text=mfa_enabled%3F,-boolean){ target="_blank" rel="noopener noreferrer" title="Whether the Discord account has two-factor authentication enabled." }. |
| `await resolveMember(guildId)` | The author’s [guild member object](https://docs.discord.com/developers/resources/guild#guild-member-object){ target="_blank" rel="noopener noreferrer" } for one server, or `null` if the author does not belong to it.                                                                                                                                                                                                                                                                                                                                                                                       |
| `core`                         | The [`@actions/core`](https://github.com/actions/toolkit/tree/0c3a9c332b678ff1e776f93d728a4ad279803abe/packages/core){ target="_blank" rel="noopener noreferrer" }. Use `core.setFailed(message)` to fail the check and tell the author how to proceed.                                                                                                                                                                                                                                                                                                                                                       |

A rule that finishes normally without calling `core.setFailed` passes. Return early after a failure if later checks rely on data that is missing. For working implementations, see the [rules examples](index.md#rules-examples).

See [Resources](resources.md) for more Discord payload, GitHub Actions, and JavaScript references.
