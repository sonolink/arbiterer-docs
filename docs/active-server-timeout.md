---
icon: lucide/timer-off
---

# Pause contributions during a server timeout

Require membership in your Discord server and pause contributions while a moderation timeout is active.

## How it works

Read [`member.communication_disabled_until`](https://docs.discord.com/developers/resources/guild#guild-member-object:~:text=communication_disabled_until%3F,-%3FISO8601%20timestamp){ target="_blank" rel="noopener noreferrer" title="The ISO 8601 time when the member's server timeout expires." } from the server membership. If it points to a future time, the author must wait until the timeout expires and then recheck. A missing or expired timeout lets a member pass.

## Rule

```javascript
--8<-- "docs/workflows/active-server-timeout.yml:18:"
```

## Workflow

[:lucide-download: Download active-server-timeout.yml](workflows/active-server-timeout.yml){ .md-button download="active-server-timeout.yml" }

```yaml
--8<-- "docs/workflows/active-server-timeout.yml"
```

## Adapt it

Replace `guildId` with your community server ID. The timeout applies to that server only.
