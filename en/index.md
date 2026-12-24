---
title: Overview
lang: en
---
{% raw %}
[日本語](../index.html)

# SAT-System flavored Markdown (SSfM) Specification

Version 0.2 (draft) / Last updated: 2026-12-24

SAT-System flavored Markdown (**SSfM**) is the manuscript notation used to typeset books and articles with **SAT System**, an automatic typesetting engine. It is based on Pandoc Markdown and adds notations needed for Japanese typesetting and e-book production.

From a single manuscript (`.md`), the following outputs can be produced.

- Print PDF (typeset with LaTeX)
- E-book PDF
- Reflowable EPUB
- Fixed-layout EPUB

## Scope of this specification

This specification defines **the notation and rules that manuscript writers need to know**. Internal implementation of the typesetting system, LaTeX styles, and templates are out of scope.

Note that the notation is designed for Japanese typesetting. Many examples in this specification are therefore written in Japanese.

## Contents

| Page | Content |
|---|---|
| [1. Overview and Basic Rules](01-overview.html) | Terms, basic rules, automatic processing |
| [2. Manuscript Structure and Settings](02-document-structure.html) | File sections, configuration files (manuscript and publication), the minimal configuration, restrictions for builds without a publication yml |
| [3. Headings](03-headings.html) | Heading levels, numbering, table of contents, prologue, restarting numbers |
| [4. Inline Notation](04-inline.html) | Bold, ruby, emphasis dots, tate-chu-yoko, text color, code, footnotes, index |
| [5. Layout Control Commands](05-layout-control.html) | Line breaks, page breaks, blank lines, indentation |
| [6. Code Blocks](06-code-blocks.html) | Code blocks, listings with captions |
| [7. Boxes](07-boxes.html) | Note, Column, Tips, and others |
| [8. Lists](08-lists.html) | Bulleted and numbered lists |
| [9. Figures and Tables](09-figures-tables.html) | Figures, tables, captions, column widths, alternative images |
| [10. Cross-References](10-cross-references.html) | Assigning IDs and writing references |
| [11. IF Directives and Macros](11-directives-macros.html) | Output-specific content, running-head and page-break macros |
| [12. Reference](12-reference.html) | Notation list, errors, unusable characters, glossary |
| [13. Differences from GFM and VFM](13-comparison.html) | How SSfM differs from GitHub Flavored Markdown and Vivliostyle Flavored Markdown |

## Conventions

- "**must**" / "**must not**": Violating this causes a build error or unintended output.
- "**recommended**" / "**avoid**": Not an error, but follow it for typesetting quality and maintainability.
- "**can**": An optional feature.
- Outputs are abbreviated in tables as **PDF** (print and e-book PDF), **EPUB** (reflowable EPUB), and **Fixed EPUB**.

## Terms used throughout

| Term | Meaning |
|---|---|
| Manuscript | A `.md` file written in SSfM |
| Configuration file | `.config/config.yml` (manuscript config) prepared for each book, and an internally managed publication yml |
| Typesetting | The process of converting a manuscript to PDF, EPUB, etc. (the build) |
| Control token | A string such as `%PB%` written in the text to adjust typesetting |
| Directive | A line-level instruction such as `@@IF_EPUB` that switches content by output |
| Box | A framed region written with `:::Note` and similar |

## Important note

> Many SSfM-specific notations do **not produce an error when written incorrectly; they are output as literal text**. After writing a manuscript, always check the output (see the checklist in the [Reference](12-reference.html)).
{% endraw %}
