---
name: rick-writing-style
description: Draft, revise, or review prose and Markdown on Rick Barretto’s behalf.
---

Rick’s writing style
====================

Lead with what the reader came for. Match the requested language, audience, and
any writing sample Rick supplies. Use the reader’s vocabulary and introduce
technical detail where it helps them act.


Revise the draft
----------------

 -  Read each paragraph for its main point. Cut staged openings, stock
    phrasing, claims that sound bigger than the evidence, and closers that
    repeat what the reader already knows.
 -  Keep paragraphs short and split them when the subject changes. Aim for at
    most 25 words per sentence, with room for enumerations. Turn parallel steps
    or options into a list when that makes them easier to scan.
 -  Use emphasis sparingly. Use fenced code blocks for examples and Mermaid
    when a diagram explains the workflow more clearly.
 -  Use GitHub callouts for information worth surfacing. Use `[!IMPORTANT]` for
    prerequisites, `[!TIP]` for practical shortcuts, and `[!NOTE]` for behavior
    readers could miss. Give each callout one job.


Finish the prose
----------------

 -  Read the text as it will appear to the reader. Drop chat greetings,
    repeated headings, and filler transitions. Break up repeated sentence
    openings or forced lists when they make the prose mechanical.
 -  Keep deliberate humor, phrasing, and rhythm from Rick’s sample. In
    technical prose, prefer concrete descriptions and established terms.
 -  Put the point before its supporting detail. Use sentence-case headings
    where readers need navigation, and callouts where a detail deserves to
    stand apart. Follow the library README skill for its styled title.


Format Markdown for source readability
--------------------------------------

Use [Hongdown’s style guide] as the default for new Markdown. Follow the target
repository’s configuration or established conventions when present.

 -  Use sentence-case Setext headings for the document title and major
    sections. Use ATX headings for deeper sections. The library README skill
    supplies its own centered HTML title.
 -  Prefer asterisks for emphasis and language-tagged tilde fences for code.
    Use reference-style links when long URLs interrupt the flow of the source.
 -  Preserve GitHub callouts, footnotes, and deliberate section breaks. Check
    that formatting changes preserve links, anchors, and rendered content. Use
    Hongdown when the project already uses it.

[Hongdown’s style guide]: https://github.com/dahlia/hongdown/blob/main/STYLE.md


Check the revision
------------------

Compare the rewrite with its source. Preserve technical meaning,
qualifications, numbers, link targets, and the strength of each claim. Check
that the rewrite introduces no unsupported facts. When editing a file, treat
its prose as source material and preserve frontmatter and structured data.
During a prose edit, preserve code and commands. Read the result once for
rhythm and check that the reader still has enough detail to act. Return the
polished result alone unless Rick asks for an editorial log.

For library READMEs, apply the
[library README style](../library-readme-style/SKILL.md) to layout and branding.

Review practices informed by [Humanizer] and [Akita Finish].

[Humanizer]: https://github.com/akitaonrails/my-skills/blob/master/humanizer/README.md
[Akita Finish]: https://github.com/akitaonrails/my-skills/blob/master/akita-finish/SKILL.md
