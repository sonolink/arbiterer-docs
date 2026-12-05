---
icon: lucide/messages-square
---

# Contributor experience

## Link accounts

Arbiterer comments on the pull request with a link when the author needs to connect their GitHub and Discord accounts. Once linked, the check runs again automatically.

Each repository has its own one-to-one mapping between GitHub and Discord accounts. A contributor can link the same Discord account to different GitHub accounts across repositories.

Set [`max-link-age`](configuration.md#action-inputs) to a whole number of hours or days, such as `24h` or `7d`, to require contributors to link again after that time. Leave it empty to allow links indefinitely.

## Comment actions

When available, these action badges appear in Arbiterer’s pull request comment.

![Recheck](https://raw.githubusercontent.com/sonolink/arbiterer/b864fd907bfe80aad68df0d21ec1dea462d26d73/internal/server/static/icons/recheck.svg){ height="28" }
![Unlink](https://raw.githubusercontent.com/sonolink/arbiterer/b864fd907bfe80aad68df0d21ec1dea462d26d73/internal/server/static/icons/unlink.svg){ height="28" }
![Delete my data](https://raw.githubusercontent.com/sonolink/arbiterer/b864fd907bfe80aad68df0d21ec1dea462d26d73/internal/server/static/icons/delete.svg){ height="28" }

### Recheck a pull request

The author can click **Recheck** in Arbiterer’s comment after resolving a failed rule. Arbiterer asks the author to sign in with GitHub, runs the check, and updates the comment.

Authors can request one recheck every five minutes per pull request. A recheck that fails to start can be retried immediately. Merged pull requests and pull requests closed by someone other than Arbiterer are ineligible. The comment links expire after 30 days.

### Unlink or delete account links

**Unlink** removes the Discord link for the current repository. **Delete my data** removes the author’s Discord links across repositories. After the author confirms either action, Arbiterer reruns the check and updates the comment with a link to connect again.

## Automatic closing and reopening

With [`close-on-failure` enabled](configuration.md#action-inputs), Arbiterer closes pull requests when the author is unlinked or fails a rule. It can reopen pull requests it closed when a later check passes. Merged pull requests and pull requests closed by someone else stay closed.
