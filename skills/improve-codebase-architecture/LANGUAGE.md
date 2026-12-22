Architecture vocabulary
=======================

Use the project's domain names for concepts such as orders or releases. Use
these terms to explain how the code handles them.

| Term           | Meaning                                                                                              |
| -------------- | ---------------------------------------------------------------------------------------------------- |
| Vertical slice | Code and tests organized around one user-facing capability across the layers it touches.             |
| Module         | A function, object, package, or feature slice with a contract and code that fulfills it.             |
| Interface      | The caller's contract, including accepted inputs, ordering, errors, configuration, and side effects. |
| Implementation | The code and private collaborators that fulfill the contract.                                        |
| Depth          | How much useful behavior callers get for how little they have to learn.                              |
| Seam           | A place where behavior can be substituted through a contract.                                        |
| Adapter        | A concrete implementation used at a seam, such as a store backed by a database.                      |
| Leverage       | The behavior callers can reuse through a small interface.                                            |
| Locality       | How much of a rule and its verification a maintainer can find in one place.                          |


Reading the code
----------------

Imagine removing a wrapper. If its rules would spread across callers, it
owns useful behavior. If callers would just make the same call directly,
look for a concrete reason to keep the wrapper.

Test behavior through the contract callers use. Introduce a seam when it
serves an observed need, such as interchangeable storage or deterministic
tests for a workflow that depends on time.

Adapted from [Akita's architecture vocabulary][upstream].

[upstream]: https://github.com/akitaonrails/my-skills/blob/master/improve-codebase-architecture/LANGUAGE.md
