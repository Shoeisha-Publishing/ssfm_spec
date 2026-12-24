---
title: 2. Manuscript Structure and Settings
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../02-document-structure.html)

# 2. Manuscript Structure and Settings

## 2.1 File sections

A book consists of multiple `.md` files. Which files are typeset, and in which section they belong, is specified in the configuration file (`.config/config.yml`) under `contents:` → `mdfiles:`. **An `.md` file that is not listed is not typeset.**

| Setting key | Section | Chapter opener | Headings start at | Numbering |
|---|---|---|---|---|
| `frontmatter_before_toc` | Front matter (before the TOC) | No | `##` | None |
| `frontmatter_after_toc` | Front matter (after the TOC) | No | `##` | None |
| `pre_mainmatter` | Prologue | Yes | `#` | "Prologue" (sections and below are unnumbered) |
| `mainmatter` | Main matter | Yes | `#` | Chapter N (with parts: Part N, Chapter N) |
| `appendix` | Appendix | Yes | `#` | Appendix A, B, ... |
| `backmatter_before_index` | Back matter (before the index) | No | `##` | None |
| `backmatter_after_index` | Back matter (after the index) | No | `##` | None |

Each key takes a list of files, which are concatenated in the order written. `mainmatter` cannot be omitted.

```yaml
contents:
  mdfiles:
    frontmatter_before_toc:
      - "src/preface.md"
    pre_mainmatter:
    mainmatter:
      - "src/ch01.md"
      - "src/ch02.md"
    appendix:
      - "src/appendix.md"
    has_part: false
    toc_depth: 3
```

## 2.2 Settings that affect manuscripts

The full configuration file concerns typesetting settings for each book and is out of scope here. The following items, however, affect how a manuscript is written.

| Setting key | Description | Default | Affected notation |
|---|---|---|---|
| `contents.mdfiles.has_part` | Whether the book has "parts" | `false` | Heading level mapping, `@@@PART_NUM` |
| `contents.mdfiles.toc_depth` | Depth of headings in the table of contents | 3 | TOC, navigation |
| `contents.mdfiles.pre_mainmatter` | Files for the prologue | none | Prologue headings |
| `contents.color_mode` | Number of usable text colors (1, 2, 4) | 1 | Text color |
| `contents.latex.base_style` | Typesetting style (`book_tate_1` for vertical writing; `book_2` / `book_3` / `book_4` / `book_5` / `book_gothic_5` / `book_6` / `book_7` / `book_8` for alternative horizontal designs. `book_3`, `book_7` and `book_8` are color designs whose key color changes per chapter; `book_7` and `book_8` are gothic designs for technical books; `book_4` is a very plain design for university textbooks; `book_5` and `book_6` are black-and-white designs for technical books; `book_gothic_5` is `book_5` with a gothic body font) | `book_1` | Emphasis dots, tate-chu-yoko |
| `contents.latex.accent_colors` | List of key colors for `book_3`, `book_7` and `book_8` (CMYK `"100,60,0,0"` or 6-digit hex; used in order per chapter, or per part when parts are used) | the style's default colors | Heading, thumb-index and box decorations |
| `contents.latex.figs_dir` | Image folder | `figs` | Figures |
| `contents.epub.base_style` | EPUB CSS. `book_common` is a simple monochrome design that goes with any LaTeX style | `book_1` | Heading appearance |
| `contents.epub.tobira` | `true` makes the heading of each numbered chapter its own chapter-opener file (custom EPUB output only) | `false` | Chapter headings |
| `contents.epub.eyecatch` | Name of the image set shown at headings. `false` means no images (custom EPUB output only) | `default` for `book_common`, none for others | Chapter, section, subsection, minor headings |
| `contents.texts` (publication yml) | Override of fixed wording ("Chapter", "Figure", "Table", etc.) | default wording | Heading numbers, caption prefixes |
| `contents.colors` (publication yml) | Override of text color values | default colors | Text color |

### Heading levels and "parts"

The meaning of each heading level differs between `has_part: false` (no parts) and `true` (with parts). See [Chapter 3](03-headings.html).

### Overriding fixed wording

Fixed wording embedded in the output (the prefix and suffix of "Chapter N", caption prefixes such as "Figure", "Table", and "Listing" with their separator, the label for the prologue, etc.) can be overridden in the publication yml under `contents:` → `texts:`.

```yaml
contents:
  texts:
    numbering:
      chapter:
        prefix: Chapter
        suffix: ""
      pre_chapter: Prologue
    captions:
      figure: Fig.
      separator: ". "
```

Write only the keys you want to change. If a value contains `{ } : ：`, or looks like a boolean such as `yes` or `no`, enclose it in quotes.

## 2.3 Directory layout

Images and other files are referenced by paths relative to the manuscript. Images are normally placed under `figs/` at the same level as the manuscript. Setting values that point to files must point inside the manuscript folder ([2.6](02-document-structure.html)).

```text
book/
├─ .config/config.yml
├─ ch01.md
├─ ch02.md
└─ figs/
   ├─ cat.png
   └─ diagram.jpg
```

## 2.4 Splitting the configuration (manuscript and publication)

Settings can be split into two files: `.config/config.yml` in the manuscript repository (the **manuscript config**) and a **publication yml** for each book.

- **Manuscript config**: settings about the manuscript itself, such as the title, authors, trim size, the list of manuscript files, and the TOC depth. Write only what may be made public. The keys that can be written are fixed.
- **Publication yml**: settings needed to publish the book, such as the ISBN, the publisher, whether it is a translation, whether to include the contact page, and overrides of fixed wording and color definitions. It is managed internally and specified at build time with `--publish-config`. It accepts every key of the manuscript config plus keys that exist only here.

In either file, **writing a key that is not in the list of allowed keys is a build error** (so that a typo is never silently ignored). If internal items (such as the publisher name or ISBN) are written in the manuscript config, the error tells you to write them in the publication yml.

When the manuscript config and the publication yml contain the same item, **the publication yml wins**. A list (such as the dates or the author rows of the colophon) is replaced as a whole, not merged element by element. An empty value means "do not override", so write `[]` for a list you want to empty.

```yaml
# Publication yml (example file name: 9784798100000.yml)
meta_info:
  paper_isbn: 978-4-7981-0000-0
  ebook_isbn: 978-4-7981-0000-1
  publisher:
    name: Publisher name
    yomi: Shuppansha-mei
  copyright:
    text: (c)2026 Example Co., Ltd.
    is_translate: false
okuduke_info:
  print_dates:
    - ["2026年10月15日", "初版第1刷発行"]
contents:
  has_otoiawase: true
```

A build with a publication yml requires the publisher name, the ISBN used by that output format, and the copyright notice. A build error occurs if any is missing.

A build without a publication yml (for doujin books, or checks before publication) behaves as follows.

- It produces a **simple colophon** without the ISBN, the publisher, the copyright-law statement, the contact note, and the misprint note. In place of the contact note, it carries the sentence "This book was produced with SAT System." with its URL (in both PDF and EPUB; it is added automatically, so do not write it in the manuscript).
- The publisher's contact page, the e-book thank-you page (the "e-colophon"), the QR codes, and the logo are not included.
- The output file name is `proof_YYYYMMDD_HHMM` (e.g. `proof_20261105_1432`) instead of the ISBN.
- A fixed-layout EPUB cannot be produced (a publication yml is required).

## 2.5 Minimal configuration

The manuscript config builds with only the following items.

```yaml
meta_info:
  title:
    raw_text: "Title"
  authors:
    - name: "Author"
  copyright:
    text: "(c)2026 Author"
contents:
  mdfiles:
    mainmatter:
      - "main.md"
okuduke_info:
  authors:
    - ["著　者", "Author"]
```

- Required: the title (`title.raw_text`), the authors (`meta_info.authors`; at least one, with `name`), the main-matter files (`mainmatter`; at least one), and the author rows of the colophon (`okuduke_info.authors`; a list of `[role, name]`, where the role of a row that continues the same role can be `null`). A build error occurs if any is missing.
- `copyright` can be omitted. If omitted, it is not printed in the colophon.

Defaults used when an item is omitted:

| Item | Default |
|---|---|
| `layout.paper_size` | `A5` (`A5`, `B5Sei`, `B5Hen`, `A4`, `Shiroku`; case-insensitive) |
| `layout.direction` | `ltr` |
| `language` | `ja` |
| `title.text_with_ruby` | same as `raw_text` |
| `title.text_yomi`, `authors[].yomi` | none (no reading metadata is written) |
| `authors[].role` | `著` |
| `subtitle` | none (specify `pos` and `raw_text` to add one) |
| `mdfiles.has_part` | `false` (no parts) |
| `latex.base_style`, `epub.base_style` | `book_1` |
| `latex.has_tsume` | `false` (no thumb index) |
| `latex.has_index` | `true` (no index is made if there are no index entries) |
| `epub.cover_image` | none (an EPUB without a cover) |
| `latex.figs_dir` | `figs` |

## 2.6 Restrictions for builds without a publication yml

A build without a publication yml has the following restrictions, so that no code runs on the build machine even for manuscripts received from outside. Builds with a publication yml have no such restrictions.

- LaTeX written directly in the manuscript (commands starting with `\`, `{=latex}` blocks, raw LaTeX inside `@@IF_PDF_ALL`) does not work as commands and is **output as text**. `@@IF_PDF_ALL` itself can be used as before, for example to switch figures.
- The index `\index{}` can be used. However, `\`, `{`, `}`, `^`, and `~` cannot appear inside it (a build error), and `& % $ # _` are escaped automatically, so manual `\` escaping is unnecessary. `@` (reading) and `!` (sub-entry) work as index syntax. After `|`, only `textbf`, `textit`, `(`, and `)` can be written as the format name; anything else is a build error. Write only plain text inside; emphasis, links, and quotation marks cannot be used.
- Math (`$...$`, `$$...$$`) can be written. Usable commands are limited to those needed for math, such as fractions, roots, Greek letters, sums, integrals, brackets, fonts, and matrices. Any other command is a build error.
- HTML tags written in the manuscript (`<div>`, `<img>`, `<script>`, etc.) are build errors. Code blocks, inline code, links in the form `<https://…>`, `<mailto:…>`, or `<user@example.com>`, and math are exempt. The inside of a code block that is not closed is not treated as code. To write `<` as a character, write `&lt;` or put it in code.
- The only attributes you can write inside `{…}` are `#id`, `.class`, `color=`, `cap=`, and `name=` of `::: {.pagemode name="…"}` (alphanumeric characters and hyphens only). Any other attribute, such as `onclick=` or `style=`, is a build error.
- Link URLs are limited to `http:`, `https:`, `ftp:`, `mailto:`, `tel:`, relative paths without a scheme, and in-page links starting with `#`. Links such as `javascript:`, `data:`, and `file:` are build errors.
- A YAML metadata block (settings enclosed in `---`) at the top of the text is ignored.
- Characters such as `\`, `$`, and `%` in setting values (title, author names, copyright notice, colophon strings) are treated as text. Ruby, small text `@...@`, and the line break `%BR%` remain usable. `<` and `>` cannot be used.
- `contents` → `latex` → `custom_style` (a setting that loads arbitrary LaTeX) cannot be used.
- Image paths (`![](path)` and the table alternative image `{{path}}`) are limited to relative paths inside the manuscript folder (such as `figs/cat.png`, without `..`). Absolute paths, `..`, URLs (such as `http:`), and `data:` are build errors. Links that point outside the manuscript folder (symbolic links and junctions) are also build errors.
- Setting values that point to files or folders must point inside the manuscript folder. Only alphanumeric characters, Japanese characters, and `.` `/` `_` `-` are allowed (no spaces); `..`, absolute paths, `\`, and `;` cannot be used. Main-matter files must be `.md`.
{% endraw %}
