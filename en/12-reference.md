---
title: 12. Reference
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../12-reference.html)

# 12. Reference

## 12.1 Notation list

| Notation | Meaning | Chapter |
|---|---|---|
| `# Heading` | Heading | 3 |
| `# Heading{-}` | Unnumbered heading | 3 |
| `# Heading{#ch:x}` | Heading with an ID | 3, 10 |
| `# Heading{.toc-break}` | Page break in the TOC | 3 |
| `%BR%` (in a heading) | Line break inside a heading | 3 |
| `@@@CHAPTER_NUM(N)` etc. | Restart numbering midway | 3 |
| `**bold**` | Bold | 4 |
| `[text]{color=red}` | Text color | 4 |
| `[text]{.bouten}` | Emphasis dots (vertical writing) | 4 |
| `[20]{.yoko}` | Tate-chu-yoko (vertical writing) | 4 |
| Ruby | Base text, vertical bar, and ruby inside braces | 4 |
| `` `code` `` | Inline code | 4 |
| `%CODE_BR%` | Break position in inline code | 4 |
| `^[note]` / `[^ID]` | Footnote | 4 |
| `\index{reading@term}` | Index (PDF) | 4 |
| `%LB%` `%PB%` `%PNB%` `%BLP%` | Line and page breaks | 5 |
| `%SL%` | One blank line | 5 |
| `%NS%` | No first-line indent | 5 |
| Three backticks, or `~~~` | Code block | 6 |
| `%LIST_NL%` / `↵` | Wrap position in code | 6 |
| `%LIST_NP%` | Page break inside a code block | 6 |
| `==caption==` | Caption for tables and listings | 6, 9 |
| `:::kind` | Box | 7 |
| `- ` `1. ` | Lists | 8 |
| `![caption](path){#fig:x}` | Figure | 9 |
| `{width1, width2}` (inside `==`) | Column widths (PDF) | 9 |
| `{{path}}` (inside `==`) | Alternative image (EPUB) | 9 |
| `[](図#fig:x)` | Cross-reference | 10 |
| `@@IF_*` ... `@@ENDIF` | Output-specific content | 11 |
| `@@@PDF_HASHIRA_*` | Running head control | 11 |
| `@@@BEGIN_AUTHOR(…)` `@@@AUTHOR_NAME(…)` `@@@END_AUTHOR` | Author introduction page | 11 |
| `@@@EPUB_NEW_PAGE` | Page break in EPUB | 11 |

## 12.2 Support by output

| Notation | PDF | Reflowable EPUB |
|---|---|---|
| Index | Yes | Not output |
| Emphasis dots, tate-chu-yoko | Vertical-writing styles only | Text only |
| Column widths `{...}` | Yes | Ignored |
| Alternative image `{{...}}` (tables) | Ignored | Yes |
| Image width `{{100mm}}` | Yes | Ignored |
| Control tokens | Yes | Removed |
| Text color | No color at present | No color at present |

Fixed-layout EPUB is generated from the e-book PDF, so it follows the PDF notation.

## 12.3 Errors and symptoms

### Causes of build errors

| Cause | Notes |
|---|---|
| Using `@@IF_PDF` or `@@ELSE` | Removed |
| Missing `@@ENDIF`, or nested `@@IF_*` | |
| `@@@*_NUM` in an unusable place | Front matter, prologue, back matter, `{-}` headings, anywhere other than directly before a heading, multiple macros |
| `@@@PART_NUM` in a book without parts | |
| Other attributes alongside `{color=...}` | When `color_mode` is 2 or 4 |
| A color name unusable for `color_mode`, or an undefined one | |
| A `color_mode` other than 1, 2, 4 | |
| `%BLP%` inside a box | PDF |
| `%LIST_NP%` in a code block inside a box | PDF |
| A box or a code block in a vertical-writing style (such as `book_tate_1`) | PDF and EPUB. EPUB is judged by `epub.base_style` |
| Missing image file, or unsupported extension | |
| A key that cannot be written in a configuration file, or a missing required item (title, authors, main-matter files, colophon author rows) | 2.4, 2.5 |
| A publication yml is given but a required item (publisher name, ISBN, copyright notice) is missing | 2.4 |
| A configured path points outside the manuscript folder or contains a disallowed character | 2.6 |
| A command not allowed in math, in a build without a publication yml | 2.6 |
| `\ { } ^ ~`, emphasis, or a link inside `\index{}`, in a build without a publication yml | 2.6 |
| An HTML tag, a disallowed attribute, a link with a disallowed URL, or an image path outside the manuscript folder, in a build without a publication yml | 2.6 |
| The first item in a `.fig-top` fence is neither a figure nor a table | PDF |
| A `pagemode` `name` with characters other than alphanumerics and hyphens | PDF (EPUB: in builds without a publication yml) |
| `~~strikethrough~~`, or ruby with two or more vertical bars | PDF |
| `"` or `\` inside the parentheses of `@@@BEGIN_AUTHOR` or `@@@AUTHOR_NAME` | |

### Notation output as literal text

These mistakes cause no error, and the notation remains as text. Always check the output.

| Symptom | Main cause |
|---|---|
| A reference becomes `??` | Target ID misspelled, missing, or duplicated; type mismatch |
| A caption appears as an ordinary paragraph | No table or code block right after the caption; wrong `==` syntax |
| Column widths appear as text | `{...}` was written outside `==` |
| A box becomes an ordinary paragraph, or `:::` appears as text | Wrong kind name (case), mismatched `:::` |
| `%SL%` or `%NS%` appears as text | Not a paragraph by itself; not at the start of a paragraph |
| `%LIST_NP%` or `%CODE_BR%` appears as text | Written outside a code block, on a line with other text, or outside inline code |
| `%PB%` etc. remain in EPUB | Wrong notation (for example, `% PB %`) |
| Numbers or IDs of the following headings are wrong | A code block fence was not closed |
| Subscript does not work | Subscript notation is not supported |
| A command starting with `\` or `{=latex}` appears as text | LaTeX was written directly in a build without a publication yml (2.6) |

## 12.4 Unusable characters

Some characters must not be used in manuscripts.

- Characters not included in JIS X 0213:2004 (except emoji that become images; for emoji, see [4.10](04-inline.html))
- Emoji that are too new to have an image (flag emoji such as 🇯🇵 can be used)
- Characters the typesetting system cannot handle: ▶ ↔ ❶ to ❾ ❖ ✘, and the variation selector U+FE0E (⚠ ⏸ ✔ ✖ become emoji images and can be used; see [4.10](04-inline.html))
- "―" (U+2015) inside code blocks. It can be used outside code blocks

Replace these with other characters or symbols, or with images or typesetting notation. Note that `↵` (U+21B5) inside code (code blocks and inline code) has its own meaning as a wrap-position marker, and can be used.

## 12.5 Manuscript checklist

After writing a manuscript, check the following.

1. Code block fences are paired with the same symbol.
2. Box `:::` markers are paired and the kind names are correct (including case).
3. `@@IF_*` and `@@ENDIF` are paired, and there are no removed `@@IF_PDF` or `@@ELSE` and no nesting.
4. `%LB%` is not inside a heading.
5. `%SL%` is a paragraph by itself, and `%NS%` is at the start of a paragraph.
6. A table or code block comes right after `==caption==`.
7. Column widths `{...}` are inside `==`. Alternative images and image widths use double braces.
8. Figures are paragraphs by themselves, the image files exist, and the extensions are supported.
9. Cross-reference targets exist and IDs are not duplicated.
10. There are no hand-written numbers such as "Chapter 1", "1.2", or "Figure 1".
11. Heading levels are not skipped.
12. There is no text meant as subscript `~x~`.
13. Special characters inside `\index{}` are escaped with `\`.
14. There are no unusable characters.
15. Special characters inside inline code are not preceded by `\`.
16. In builds without a publication yml, the manuscript does not rely on directly written LaTeX (commands starting with `\`, `{=latex}`).

After typesetting, also check the following.

- The PDF typesetting log has no `Error`, `undefined reference`, or `Overfull \hbox` (overflow).
- No `%BR%` `%LB%` `%PB%` `%SL%` `%NS%` `%LIST_NP%` `%CODE_BR%` `@@` `:::` `==` `{{` `??` remain in the output (they may appear in code examples that explain the notation).
- epubcheck reports zero errors for the EPUB.

## 12.6 Glossary

| Term | Meaning |
|---|---|
| SAT System | The automatic typesetting engine that typesets using the notation in this specification |
| SSfM | SAT-System flavored Markdown. This specification |
| Front matter | Material placed before the main text (such as a preface) |
| Back matter | Material placed after the main text (such as an afterword) |
| Appendix | Material after the main text, labeled Appendix A, B, ... |
| Prologue | A chapter with a chapter opener placed after the front matter and before the main matter |
| Running head (hashira) | The chapter or section name shown at the top (or bottom) of a page |
| Nombre | Page number |
| Chapter opener | The first page of a chapter, with the chapter title set large |
| Ruby | Reading aids set beside the base characters |
| Emphasis dots (bouten) | Dots set beside characters for emphasis |
| Tate-chu-yoko | Setting digits or Latin letters horizontally within vertical writing |
| Justification (kintou-wari) | Filling the line width by spreading the letter spacing evenly |
| Control token | A string such as `%PB%` that adjusts typesetting |
| Directive | A line-level instruction such as `@@IF_EPUB` that switches output |
| Macro | An instruction beginning with `@@@`, written on a line by itself |

## 12.7 Change history

| Version | Date | Content |
|---|---|---|
| 0.1 (draft) | 2026-12-24 | Published |
| 0.2 (draft) | 2026-12-24 | Added Chapter 13 "Differences from GFM and VFM", the author introduction macros, and the limitations on ruby and strikethrough |
{% endraw %}
