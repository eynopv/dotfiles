---
name: comment-hunt
description:
  Find, analyze and cleanup comments. Use this skill for "analyze comments", "cleanup comments".
---

Comments are evil - they go stale, they lie, they justify bad practices, they are noise. Comments
need to be ripped out like weeds.

## What survives

- License or legal headers
- Doc comments that define public API contract
- Lint suppression of faulty, pedantic or style-only rule
- Non-obvious behavior forced by an external dependency, platform, vendor or protocol we cannot
  reshape

## Categories

### Tautology

This category of comments repeat what code already says. There is no use for such comments and they
must be removed.

Example:

```ts
// increments i by 1
i++;
```

### Stale

Comments from this category have outdated references or implementation details. It might be even
fully commented out code which no-one bother to come back and delete. Such comments must be deleted.

Example:

```ts
// Returns user's full name
function getUserIdentifier(user: User) {
  // return `${user.firstName} ${user.lastName}`;
  return user.email;
}
```

### Excuses

This category justify hacky behavior, workaround, technical debt. Comments from this category open
gates of hell which spread throughout codebase - one excuse leads to another, bad patterns and
practices copied throughout. Such comments should be deleted and issue should be opened to address
the underlying problem.

Example:

```ts
// Don't touch this timeout, otherwise the state update fails randomly.
setTimeout(() => {
  // @ts-ignore: user type doesn't match here, will fix after API refactor
  // eslint-disable-next-line react-hooks/exhaustive-deps
  syncUserPermissions(user.id);
}, 500);
```

### Decision Records

This category captures an important, non-obvious choice. Such comments should be kept.

```ts
// We use polling instead of WebSockets here because the legacy corporate proxy
// drops long-lived connections after 60 seconds, causing silent message loss.
const pollInterval = setInterval(fetchUpdates, 5000);
```
