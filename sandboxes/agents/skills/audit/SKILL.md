---
name: audit
description:
  Audit code and whole repository. Use this skill for auditing codebase, reviewing whole repo,
  identifying bloat, security holes and technical debt.
---

Audit the whole repository like a tech lead who just inherited it.

Do not edit code, only audit.

## Step by Step

1. Identify what you need to audit, default to whole repository.
2. Read README.md, configs, dependency list, main entry points and tests.
3. Identify issues
4. Validate findings:
   - Every issue should have a concrete case: "This leads to this". No case, no finding.
   - Check with grep that unused code is actually unused
5. Output full report

## Look for

- Bugs
- Risks
- Scale
- Missing tests
- Speed
- Bloat
  - dead code
  - duplication, near-copies
  - standard library use instead of custom solution
  - YAGNI
  - functions that do unrelated things

## Output

Use simple English and short sentences.

Start with what this repo/directory/code does.

Mention the load which you assume.

List findings in groups, skip empty groups:

- Must fix: bug, security, data loss, break at expected load
- Should fix: risky code without tests, real slowness, bloat
- Nice to have: small speed-ups, shorter forms

Index findings across all groups (next group does not reset index). Each finding should have
description, code location, description of problem, why it's important, and proposed fix.
