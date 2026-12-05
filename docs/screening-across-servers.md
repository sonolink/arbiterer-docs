---
icon: lucide/shield-check
---

# Membership screening across servers

Let contributors qualify through any participating Discord server after completing its membership screening.

## How it works

The author passes if they belong to any configured server where screening is complete or optional. If [`member.pending`](https://docs.discord.com/developers/resources/guild#guild-member-object:~:text=pending%3F,-boolean){ target="_blank" rel="noopener noreferrer" title="True while the member has yet to pass the server's membership screening." } is true, the rule checks the next server.

If no server qualifies, the author is asked to finish screening wherever they already have a pending membership, or to join a participating server.

## Rule

```javascript
--8<-- "docs/workflows/screening-across-servers.yml:18:"
```

## Workflow

[:lucide-download: Download screening-across-servers.yml](workflows/screening-across-servers.yml){ .md-button download="screening-across-servers.yml" }

```yaml
--8<-- "docs/workflows/screening-across-servers.yml"
```

## Adapt it

Replace the IDs in `guildIds` and enable [membership screening](https://docs.discord.com/developers/resources/guild#membership-screening-object){ target="_blank" rel="noopener noreferrer" title="A Discord server's requirements for becoming a full member." } in participating servers if you want acceptance to depend on it. Discord can omit [`pending`](https://docs.discord.com/developers/resources/guild#guild-member-object:~:text=pending%3F,-boolean){ target="_blank" rel="noopener noreferrer" title="An optional Discord field that marks membership screening as incomplete." } when screening does not apply, and the workflow accepts that member. Put the server most contributors belong to first to avoid unnecessary lookups.
