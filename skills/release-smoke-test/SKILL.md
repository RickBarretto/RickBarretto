---
name: release-smoke-test
description: Validate a specific release candidate through the documented install and first-use paths before publishing.
---

Release smoke test
==================

Identify the requested candidate and target runtime. Use the project's release
workflow to build or obtain the exact distributable. Record the source revision
and artifact identity.

Install the candidate into a fresh temporary consumer using the package
manager's supported local artifact or explicit candidate installation path.
Verify the installed version and resolved artifact path or origin. Check for
source-checkout precedence, ambient installations, and caches that could
substitute another build. A matching version alone is insufficient.

Run the documented quick start and a focused scenario for any release-specific
fix. For Arturo, use the supported Arturo and package-manager versions, then
exercise the documented import or CLI invocation from the consumer directory.

Report the artifact, runtime, commands, observed results, and gaps. If only the
source checkout can run, distinguish that evidence from a packaged-candidate
smoke test. This skill concerns verification. Publishing, tagging, and external
updates require separate authorization.

Adapted from [Release Smoke Test].

[Release Smoke Test]: https://github.com/akitaonrails/my-skills/blob/master/release-smoke-test/SKILL.md
