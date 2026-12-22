Where should this code live?
============================

Use this skill when a feature sends you through several modules just to
understand one rule. It traces a real workflow and shows where a better
interface could move that knowledge back into the code that owns it.


Vertical slices
---------------

A vertical slice groups the code that changes together for one capability.
For example, an order cancellation slice can contain the HTTP handler,
the cancellation workflow, and tests for the response and resulting order
state. The order still owns the rule for whether it can be canceled, and
the slice can use the existing persistence and authentication contracts.

When reviewing a codebase, trace a real feature change. If it regularly
sends you through generic handlers, services, and repositories to update
one capability, look at what could live together. Start with that capability
and keep shared rules with their domain owners.


Try it
------

> Use improve-codebase-architecture to review package loading. Where do CLI
> and programmatic callers each have to know about fallback order?

You get ranked candidates with file references, an explanation of the
friction, and a way to verify each proposed change. Ask for implementation
when you have a candidate you want to pursue.

Read the [architecture vocabulary](LANGUAGE.md) for terms used in the review,
or see the [skill instructions](SKILL.md).
