Rick's skills
=============

Use these skills when you want an agent to work the way you would.

| Skill                                                          | Example request                                                                     |
| -------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| [Writing style](rick-writing-style/SKILL.md)                   | “Rewrite this announcement in my voice. Keep the dates and caveats.”                |
| [Library README style](library-readme-style/SKILL.md)          | “Rewrite this Arturo library README using my Unitt layout.”                         |
| [Architecture review](improve-codebase-architecture/README.md) | “Trace package loading and show me where callers repeat the same rules.”            |
| [Verification planning](verification-planning/SKILL.md)        | “Plan how to prove this CLI default changed and the explicit flag still works.”     |
| [Simplify code](simplify-code/SKILL.md)                        | “Simplify this parser without changing which error gets reported first.”            |
| [Release smoke test](release-smoke-test/SKILL.md)              | “Install this Arturo release candidate in a fresh project and run the quick start.” |

In another checkout, give the agent the relevant `SKILL.md` path, or invoke
the skill by name if your agent already discovers it.

Start with the architecture skill to decide where behavior belongs. Use
verification planning to decide how to prove the change, and simplify code
when the cleanup is already scoped. Use the release smoke test when you have
a distributable candidate.
