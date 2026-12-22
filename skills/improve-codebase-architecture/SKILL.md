---
name: improve-codebase-architecture
description: Review module boundaries and propose focused refactors that make domain workflows easier to change and test.
---

Improve codebase architecture
=============================

Read <LANGUAGE.md> before framing findings. Use its architecture terms
alongside the project's own domain language.

Read the project instructions, domain glossary, and relevant architecture
decisions where present. Trace one real workflow from its public entry point
through the modules and tests that implement it. Use the project's domain
vocabulary.

Look for callers that must repeat rules, know a hidden order of operations, or
coordinate several modules to perform one domain action. Consider whether a
module owns enough behavior to justify its interface. As a thought experiment,
remove an apparently redundant wrapper and see where its responsibilities would
land. Prefer vertical slices when one user-facing capability changes across
several layers. Group its entry-point handling, domain behavior, integration
code, and tests by capability where they change together. Keep rules in the
domain objects that own them. Reuse shared code when multiple slices already
rely on the same contract, and follow existing project conventions when
proposing a move.

Rank opportunities by observed friction. For each, name the affected files,
show what callers have to know today, propose where responsibility would move,
and identify how to verify the change through the public interface. Flag
conflicts with recorded decisions and explain the evidence for reopening them.

For a review, deliver the ranked opportunities. When implementation is
requested, choose the smallest authorized change that addresses the
demonstrated friction and use
[verification planning](../verification-planning/SKILL.md) to check it.

Adapted from [Improve Codebase Architecture].

[Improve Codebase Architecture]: https://github.com/akitaonrails/my-skills/blob/master/improve-codebase-architecture/SKILL.md
