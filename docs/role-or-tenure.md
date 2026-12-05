---
icon: lucide/users
---

# Accept a role or time in the server

Require membership in your community server. Trusted contributors can submit right away, and other members can contribute after seven days.

## How it works

Resolve the member once. If the author is in the server, use [`includes()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes){ target="_blank" rel="noopener noreferrer" title="Tests whether an array contains a given value." } to check whether [`member.roles`](https://docs.discord.com/developers/resources/guild#guild-member-object:~:text=guild%20banner%20hash-,roles,-array%20of%20snowflake){ target="_blank" rel="noopener noreferrer" title="An array of role IDs assigned to this member in the server." } contains the [trusted role ID](https://docs.discord.com/developers/topics/permissions#role-object){ target="_blank" rel="noopener noreferrer" title="The Discord ID of the server role that grants immediate access." }. For everyone else, use [`Date.parse()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/parse){ target="_blank" rel="noopener noreferrer" title="Parses a timestamp string into Unix milliseconds, or returns NaN if invalid." } to parse [`member.joined_at`](https://docs.discord.com/developers/resources/guild#guild-member-object:~:text=role%20object%20ids-,joined_at,-%3FISO8601%20timestamp){ target="_blank" rel="noopener noreferrer" title="An ISO 8601 timestamp for when the member joined the server. It can be null." } and compare their membership age with the threshold. A missing or invalid join date fails the check because tenure cannot be confirmed.

## Rule

```javascript
--8<-- "docs/workflows/role-or-tenure.yml:18:"
```

## Workflow

[:lucide-download: Download role-or-tenure.yml](workflows/role-or-tenure.yml){ .md-button download="role-or-tenure.yml" }

```yaml
--8<-- "docs/workflows/role-or-tenure.yml"
```

## Adapt it

Replace `guildId` and `trustedRoleId` with your server and role IDs. Set `minimumDays` to your waiting period. If several roles grant immediate access, put their IDs in an array and use [`some()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some){ target="_blank" rel="noopener noreferrer" title="Returns true if at least one array element passes a test." } to check whether any of them match.
