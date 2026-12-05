---
icon: lucide/clock
---

# Require an established account

Require the linked Discord account to be at least 30 days old. This works across servers because the timestamp comes from [`user.id`](https://docs.discord.com/developers/resources/user#user-object:~:text=id,-snowflake){ target="_blank" rel="noopener noreferrer" title="The linked Discord account's ID, supplied as a string." }.

## How it works

A Discord ID is a [snowflake](https://docs.discord.com/developers/reference#snowflakes){ target="_blank" rel="noopener noreferrer" title="A Discord ID that encodes when the object was created." } with a timestamp above its lowest 22 bits. Convert the ID to [`BigInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt){ target="_blank" rel="noopener noreferrer" title="Represents integers without losing precision on large Discord IDs." } before [`>>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Right_shift){ target="_blank" rel="noopener noreferrer" title="Shifts bits to the right. Here it drops the lower 22 bits of the snowflake." } shifts out the lowest 22 bits so JavaScript preserves the full ID. Add the Discord epoch to get a Unix timestamp in milliseconds, then compare it with [`Date.now()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now){ target="_blank" rel="noopener noreferrer" title="Returns the current Unix timestamp in milliseconds." }.

## Rule

```javascript
--8<-- "docs/workflows/account-age.yml:18:"
```

## Workflow

[:lucide-download: Download account-age.yml](workflows/account-age.yml){ .md-button download="account-age.yml" }

```yaml
--8<-- "docs/workflows/account-age.yml"
```

## Adapt it

Change `minimumDays` to match your community's policy. An account exactly at the threshold passes. To measure time spent in your community instead of account age, use [the server membership example](role-or-tenure.md).
