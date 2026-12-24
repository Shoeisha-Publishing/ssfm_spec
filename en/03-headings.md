---
title: 3. Headings
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../03-headings.html)

# 3. Headings

## 3.1 Syntax

Write one or more `#` at the start of a line, then a space, then the heading text.

```markdown
# Chapter heading
## Section heading
### Subsection heading
```

- Do not skip levels (do not write `###` right after `#`).
- Numbers of chapters and sections are assigned automatically. Do not write them by hand.
- Do not use inline code (backticks) in headings. It is not treated as code.

## 3.2 Levels and their typesetting meaning

| Markdown | Book without parts | Book with parts |
|---|---|---|
| `#` | Chapter | Part |
| `##` | Section | Chapter |
| `###` | Subsection | Section |
| `####` | Minor heading (often unused) | Subsection |
| `#####` | Not used | Minor heading (often unused) |
| `######` and deeper | Not used | Not used |

Using levels deeper than the minor heading may cause an error.

## 3.3 Headings in front matter and back matter

Front matter and back matter have no chapter openers, so headings start at `##`. Do not use `#`. `##` is treated as the largest heading and receives no number.

## 3.4 Prologue

A file registered under `pre_mainmatter` in the configuration file becomes the "prologue", placed after the table of contents and front matter (after the TOC) and immediately before the main matter.

- Headings start at `#`, as in main-matter chapters. Even in a book with parts, `#` in the prologue is treated as a chapter.
- `#` becomes a chapter opener and is labeled "Prologue" instead of a chapter number. The label can be changed in the publication yml with `contents:` → `texts:` → `numbering:` → `pre_chapter`.
- Sections and subsections (`##` and deeper) are also unnumbered. You do not need to write `{-}`.
- Page numbers are in roman numerals and continue from the front matter. The first chapter of the main matter is "Chapter 1" and starts at page 1.
- Numbers of figures, tables, listings, and footnotes are plain sequential numbers without a chapter number (Figure 1, Table 1).
- You must not give IDs (`{#...}`) to headings, figures, or tables in the prologue to reference them. **Cross-references are not possible.**

## 3.5 Attributes

Write attributes in `{...}` at the end of a heading.

| Attribute | Meaning | Example |
|---|---|---|
| `{#ID}` | ID for cross-references | `## Ecology{#sec:ecology}` |
| `{-}` | No number | `# Preface{-}` |
| `{.unnumbered}` | No number (same as `{-}`) | `# Preface{.unnumbered}` |
| `{.toc-break}` | Insert a page break in the TOC before this heading (PDF) | `# Appendix{.toc-break}` |

Attributes can be combined.

```markdown
# 吾輩は猫である{-}
## 吾輩の生態について{#sec:ecology}
# 付録{#ch:appendix .toc-break}
```

Use `{.toc-break}` only when you need to adjust where the TOC breaks across pages.

## 3.6 Depth of headings in the table of contents

Specified by `contents.mdfiles.toc_depth`. The same value is used for PDF and EPUB, counting the top-level heading (`#`) as 1. The default is 3.

| toc_depth | Without parts | With parts |
|---|---|---|
| 1 | Up to chapters | Up to parts |
| 2 | Up to sections | Up to chapters |
| 3 (default) | Up to subsections | Up to sections |

If a custom PDF style still contains `\setcounter{tocdepth}{n}`, only the PDF follows it and diverges from EPUB. Consolidate on `toc_depth`.

## 3.7 Navigation in e-books

Navigation in e-books (reflowable EPUB, fixed EPUB, e-book PDF: the EPUB navigation and PDF bookmarks) is organized into **two levels** because of Kindle constraints. The table of contents page in the body keeps the same levels and content as print.

| Section | First level | Second level |
|---|---|---|
| Main matter and appendix | Parts and chapters | Sections and subsections (and deeper) |
| Front matter and back matter | `##` | `###` and deeper |

In both cases, headings deeper than `toc_depth` are not listed.

## 3.8 Restarting numbers midway

To start numbering from a value other than 1 (for split volumes, sequels, and so on), write a macro **on a line by itself** immediately before the heading.

```markdown
@@@PART_NUM(2)
# 第2部

@@@CHAPTER_NUM(5)
# 第五の章

@@@SECTION_NUM(3)
## 節

@@@SUBSECTION_NUM(7)
### 項
```

| Macro | Effect |
|---|---|
| `@@@PART_NUM(N)` | Sets the number of the following part to N (books with parts only) |
| `@@@CHAPTER_NUM(N)` | Sets the number of the following chapter to N. In an appendix, numbering starts from the Nth letter (3 gives C) |
| `@@@SECTION_NUM(N)` | Sets the number of the following section to N |
| `@@@SUBSECTION_NUM(N)` | Sets the number of the following subsection to N |

- N is an integer of 1 or more.
- The specified heading becomes N, and subsequent ones continue as N+1, N+2, and so on.
- Specifying a chapter also changes the numbers of its sections and subsections, of figures, tables, and listings (such as 5.1), and the displayed text of cross-references.
- A blank line may exist between the macro and the heading.
- In a book with parts, a part is `#` and a chapter is `##`. Using `@@@PART_NUM` in a book without parts is an error.

The following cause a **build error** (the error shows the file and line number).

- Using it on headings in front matter, prologue, or back matter (they have no numbers).
- Using it on an unnumbered heading with `{-}`.
- Writing it anywhere other than directly before a heading, or directly before a heading of a different level (for example, `@@@CHAPTER_NUM(5)` before a section heading).
- Writing multiple macros for one heading.

Anything inside a code block is treated as plain text.

Do not shift numbers by hand-writing "Chapter 5" in a heading. It will disagree with the TOC, running heads, figure and table numbers, and cross-references.

## 3.9 Line breaks inside headings

To break a long heading at a particular point in PDF, write `%BR%` at that point.

```markdown
## 吾輩は猫である。%BR%名前はまだ無い。
```

- In body headings, the line breaks at the specified position and stays left-aligned.
- It is automatically removed from the table of contents (TOC), where the heading appears on one line.
- In EPUB the break is ignored, and the heading appears on one line in both the TOC and the body. The string `%BR%` itself is removed from the output.
- `%BR%` is the only control token allowed in headings. Do not write other `%XX%` tokens such as `%LB%`.

## 3.10 Prohibitions for headings

- Hand-writing numbers in headings ("Chapter 1", "1.2").
- Writing identifiers such as UUIDs in headings.
- Using control tokens other than `%BR%` in headings.
- Using inline code in headings.
- Attaching index entries (`\index{}`) to headings (they are not picked up; write them at the start of the text that follows).
{% endraw %}
