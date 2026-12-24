---
title: 13. Differences from GFM and VFM
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../13-comparison.html)

# 13. Differences from GFM and VFM

For writers used to other Markdown dialects, this chapter lists the differences from the following two specifications.

- [GitHub Flavored Markdown (GFM)](https://github.github.com/gfm/) 0.29-gfm (2019-04-06). Features that exist only on github.com (alerts, emoji shortcodes, and so on) are not part of the specification.
- [Vivliostyle Flavored Markdown (VFM)](https://vivliostyle.github.io/vfm/#/ja/vfm) (the published document as of 2026-12-24; the current generation).

## 13.1 Features that behave differently

Notation that gives a different result, or cannot be used in SSfM.

| Notation | GFM / VFM | SSfM |
|---|---|---|
| Heading, list, table or quote without a blank line before it | In GFM, usually recognized | Becomes part of the preceding paragraph. **Put a blank line before it** |
| `~~strike~~` | Strikethrough | **Strikethrough is not supported** (build error in PDF) |
| `~strike~` (single tilde) | Strikethrough in GFM | Output as text |
| Bare URL, `www.`, email address | Linked in GFM | Plain text. Write `<https://…>` or `[text](URL)` |
| Line break inside a paragraph | VFM can turn it into a line break by option | Not a line break; **a space is inserted** (also between Japanese characters). Do not break a Japanese sentence across lines. For a line break, end the line with two spaces or `\` |
| Nested lists | GFM accepts two spaces | Indent with four spaces |
| Ruby <code>{base&#124;ruby}</code> | VFM supports mono ruby (<code>{電子&#124;でん&#124;し}</code>) and <code>\&#124;</code> escaping | Only one vertical bar. Mono ruby and <code>\&#124;</code> are a **build error in PDF**. A base containing a space does not become ruby |
| Code title (` ```js:app.js `, ` ```js title=app.js `) | VFM shows the file name as a caption | No title is shown. The `title=` form does not even become a code block. Use `==caption==` ([6.2](06-code-blocks.html)) |
| Front matter enclosed in `---` | VFM uses it for page title and other settings | **Do not write it.** It can replace the book title in EPUB, and in a build without a publication yml it appears in the text as a table. Write the title and so on in the configuration file |
| Raw HTML | Allowed (GFM disables some tags) | Error in a build without a publication yml. Even with one, it has no effect in PDF (only the inner text appears) |
| `[[toc]]` | VFM shortcode | Output as text. The table of contents is generated automatically |
| `> [!NOTE]` (github.com alert) | Not in the specification | An ordinary quote with that text. Use `:::Note` ([Chapter 7](07-boxes.html)) |
| `:smile:` (emoji shortcode) | Not in the specification | Output as text. Write the emoji itself |
| Headings | Only express heading levels | Become chapters, sections and subsections, numbered automatically ([Chapter 3](03-headings.html)) |
| `"` `'` `--` `...` | Output as written | Converted to `“ ” ’ – …` in body text (not inside code) |

Table alignment (`:---:`), task lists (`- [ ]`, `- [x]`), footnotes, and math are written the same way. In a build without a publication yml, however, the commands usable in math are limited ([2.6](02-document-structure.html)).

## 13.2 Notation not in GFM

| Notation | Description | Chapter |
|---|---|---|
| <code>{base&#124;ruby}</code> | Ruby | 4 |
| `^[note]`, `[^ID]` | Footnotes | 4 |
| `$…$`, `$$…$$` | Math | 2.6 |
| `^superscript^` | Superscript | 4 |
| `:   description` on the line after a term | Definition list | – |
| `{#ID}`, `{-}`, `{.class}` | Attributes of headings, figures, etc. | 3, 10 |
| `[text]{.bouten}`, `{.yoko}`, `{color=…}`, `{.color}` | Emphasis dots, tate-chu-yoko, text color, color emoji | 4 |
| `\index{reading@term}` | Index | 4 |
| `%BR%` `%PB%` `%SL%` `%NS%` etc. | Typesetting adjustments | 4–6 |
| `==caption=={#ID}` | Table and listing captions, column widths, alternative images | 6, 9 |
| Multiline, grid, and simple tables | Tables other than pipe tables | 9 |
| `:::Note` … `:::` | Boxes | 7 |
| `{.page-full}`, `::: {.fig-top}`, `::: {.pagemode}` | Page-level placement | 5, 9 |
| `[](図#fig:x)` | Cross-references that insert numbers | 10 |
| `@@IF_*` … `@@ENDIF`, `@@@…` | Output-specific content, macros | 3, 11 |

## 13.3 Notation not in VFM

VFM also has ruby, footnotes, math, and attributes on headings and images. The following notation is not in VFM.

| Notation | Description | Chapter |
|---|---|---|
| `^superscript^` | Superscript | 4 |
| `:   description` on the line after a term | Definition list | – |
| `[text]{.bouten}`, `{.yoko}`, `{color=…}`, `{.color}` | Emphasis dots, tate-chu-yoko, text color, color emoji | 4 |
| `\index{reading@term}` | Index | 4 |
| `%BR%` `%PB%` `%SL%` `%NS%` etc. | Typesetting adjustments | 4–6 |
| `==caption=={#ID}` | Table and listing captions, column widths, alternative images | 6, 9 |
| Multiline, grid, and simple tables | Tables other than pipe tables | 9 |
| `:::Note` … `:::` | Boxes | 7 |
| `{.page-full}`, `::: {.fig-top}`, `::: {.pagemode}` | Page-level placement | 5, 9 |
| `[](図#fig:x)` | Cross-references that insert numbers | 10 |
| `@@IF_*` … `@@ENDIF`, `@@@…` | Output-specific content, macros | 3, 11 |
{% endraw %}
