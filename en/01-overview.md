---
title: 1. Overview and Basic Rules
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../01-overview.html)

# 1. Overview and Basic Rules

## 1.1 Position of SSfM

SSfM consists of three layers.

1. **Pandoc Markdown**: standard notation for headings, paragraphs, bold, lists, code blocks, tables, footnotes, images, and so on.
2. **SSfM extensions**: ruby, emphasis dots, tate-chu-yoko, boxes, captions, cross-references, control tokens, and so on.
3. **Output-specific content**: IF directives and macros.

Behavior of standard Pandoc Markdown notation not described in this specification is not guaranteed.

## 1.2 Outputs and support

The valid outputs differ by notation. Each page states the support for each notation.

| Output | Abbreviation | Notes |
|---|---|---|
| Print PDF | PDF | Typeset with LaTeX. For printing |
| E-book PDF | PDF | Typeset with LaTeX. For e-books |
| Reflowable EPUB | EPUB | The reader's device decides text size and wrapping |
| Fixed-layout EPUB | Fixed EPUB | Generated from the e-book PDF |

Notation for PDF typesetting only simply disappears in EPUB and has no effect. Conversely, use [IF directives](11-directives-macros.html) for EPUB-specific adjustments.

## 1.3 Character encoding and line endings

- Save manuscripts as **UTF-8**.
- Either CRLF or LF is accepted, but avoid mixing them within one file.
- Some characters cannot be used (see [Chapter 12](12-reference.html)).

## 1.4 Basic rules

1. **Paragraphs** are separated by blank lines. The number of blank lines does not matter.
2. **Do not write numbers.** Numbers of chapters, sections, subsections, figures, tables, listings, and footnotes are assigned automatically. Never hand-write "Chapter 3" or "Figure 1.1". Use [cross-references](10-cross-references.html) instead.
3. **Do not put unnecessary spaces around notation.** Do not place meaningless spaces before or after inline notation (bold, ruby, etc.).
4. **Do not escape special characters by hand.** `_ # $ % & ^ ~ { } \` written in text, code blocks, and headings are handled automatically. The exception is [inside index entries](04-inline.html).
5. **Do not write automatically added information.** Unique heading IDs and blocks that mark manuscript sections are added automatically.

## 1.5 Automatic processing

| Process | Description |
|---|---|
| Unique ID for headings | Every heading gets an ID automatically. An author-supplied `{#sec:xxx}` is kept |
| Removing numbers from front-matter headings | Headings in front matter are automatically unnumbered. `{-}` is not needed |
| Numbering | Parts, chapters, sections, subsections, figures, tables, listings, footnotes |
| Table of contents and navigation | Generated from headings |
| Expansion of `@@IF_*` | Blocks that do not match the output are removed |
| Escaping special characters | LaTeX special characters are handled automatically |
| Inline code in EPUB | Converted to `<code>` |

## 1.6 Prohibited and discouraged notation

- `@@IF_PDF` and `@@ELSE` have been **removed**. Writing them causes a build error.
- Subscript `~x~` is **not supported**. `~` is treated as an ordinary character.
- When chapters are the top level (`#`), do not use heading level 5 (`#####`) or deeper. When parts are the top level, do not use level 6 or deeper.
{% endraw %}
