---
name: verification-planning
description: Plan and verify non-trivial features, fixes, and refactors using observable project behavior.
---

Verification planning
=====================

Read the project instructions and find the normal entry point and documented
checks. State the expected behavior in terms a caller can observe. Identify the
most consequential failure and any existing behavior the change must preserve.

Choose the smallest set of checks that covers those claims. For each check,
record the setup, command or observation, and expected result. Prefer an
existing test or executable scenario. Add a targeted regression test when
existing checks miss a specific regression.

For each claim, distinguish direct evidence from a proxy. If a decisive check
depends on shared state, use the smallest temporary fixture or isolated setup
that makes the result repeatable. Reuse earlier results only if the relevant
code, inputs, and environment still match.

For a CLI default change, invoke the command without the flag and with an
explicit override. Check the resulting behavior under both invocations.

When implementing, run the selected checks against the resulting tree and
compare observed results with expectations. Report the commands and what they
establish. If a key check is blocked, report the blocker and the limits of any
alternative evidence.

Adapted from [Verification Planning].

[Verification Planning]: https://github.com/akitaonrails/my-skills/blob/master/verification-planning/SKILL.md
