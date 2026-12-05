---
icon: lucide/lock-keyhole
---

# Require two-factor authentication

Require contributors to enable two-factor authentication on their linked Discord account.

## How it works

The check passes when [`user.mfa_enabled`](https://docs.discord.com/developers/resources/user#user-object:~:text=mfa_enabled%3F,-boolean){ target="_blank" rel="noopener noreferrer" title="Whether the linked Discord account has two-factor authentication enabled." } is `true`. Otherwise, the author is asked to enable it and recheck.

## Rule

```javascript
--8<-- "docs/workflows/require-mfa.yml:18:"
```

## Workflow

[:lucide-download: Download require-mfa.yml](workflows/require-mfa.yml){ .md-button download="require-mfa.yml" }

```yaml
--8<-- "docs/workflows/require-mfa.yml"
```

## Adapt it

Use this on its own for an account-wide policy, or run it before a server membership check when your community requires both.
