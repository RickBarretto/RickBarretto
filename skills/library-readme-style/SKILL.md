---
name: library-readme-style
description: Write, revise, or review end-user READMEs for software libraries and library plugins in Rick Barretto's preferred style.
---

Library README style
====================

Use the verified [unitt] and [sql.art] as the format references. Follow the
header composition, spacing, and section rhythm. Use the closest reference for
the library's audience and adapt the usage sections to its public API.

[unitt]: https://github.com/RickBarretto/unitt
[sql.art]: https://github.com/RickBarretto/sql.art


Required layout
---------------

1.  Open with a centered HTML `<h1>` and a fun, styled title. Make the title a
    small expression of the library's personality or API. Unitt uses
    `<h1 align="center"><i>describe ❛<b>unitt</b>❜</i></h1>`. Follow with a
    short centered italic tagline.
2.  For every Arturo project, place the Arturo symbol below the tagline,
    followed by the bold, literal `~ CODE IS ART ~` on its own line. Match the
    reference's centered layout and use the light and dark logo variants with
    GitHub's theme suffixes.
3.  Place shields in a separate centered row. **Every shield must be black.**
    Use `style=flat&colorA=000000&colorB=000000` on Shields.io badges and a
    `000000` color on static badges. Escape ampersands as `&amp;` in HTML
    attributes. For Arturo packages, use the reference order of Arturo,
    license, and CI. Link each badge to its real destination.
4.  Below the header, give a brief statement of what the library does and show
    a realistic, runnable example of the current public API before installation.
5.  Put any prerequisite that affects the example in a GitHub callout
    immediately after it. Use `[!IMPORTANT]` for prerequisites. Follow with a
    dot-separated row of links to the README sections.
6.  Use sentence-case Setext headings. Start with **At a glance**,
    **Installation**, and **Quick start**, then cover the main usage paths and
    finish with **Documentation**. Keep the navigation row in the same order as
    the body. Use tilde-fenced code blocks with language tags.


Writing and reviewing
---------------------

Apply [Rick’s writing style](../rick-writing-style/SKILL.md) to the prose. Keep
enough context for a new user to get started.

 -  In **At a glance**, show what makes the library worth using. Use a
    screenshot when it can demonstrate the experience, or Mermaid when a
    workflow is easier to see.
 -  Give the normal end-user install command and any prerequisites that affect
    the example. Use the intended release and public package name. Keep
    source-checkout instructions and branch history in contributor or migration
    docs. Distinguish upcoming releases from available ones when it affects
    what readers can install.
 -  Give integrations a short, working example when they matter to adoption.
    Link deeper tutorials, API reference, plugin-author docs, migration guides,
    and contributor architecture from the README as needed. Keep plugin
    installation and everyday use in the README.
 -  Preserve the requested language and existing translation links. During a
    revision, preserve accurate details readers still need and remove
    repetition before cutting substance.


Verify the README
-----------------

1.  Identify what the opening example promises a reader can do and what result
    they should see.
2.  Check the install command, package and import names, options, and public
    API against the intended release. Use that release’s normal entry point to
    run the example when available. Compare the actual result with any output
    shown in the README.
3.  Inspect the GitHub layout or preview when available. Check the styled
    title, all-black shields, links, navigation anchors, and callouts. For
    Arturo projects, check both logo variants and the literal tagline.
4.  Report what you verified. If the target release or runtime is unavailable,
    say what you checked statically and what you could not run.

Example verification informed by [Verification Planning].

[Verification Planning]: https://github.com/akitaonrails/my-skills/blob/master/verification-planning/SKILL.md
