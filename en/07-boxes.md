---
title: 7. Boxes
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../07-boxes.html)

# 7. Boxes

Vertical-writing styles (such as `book_tate_1`) have no boxes (Tips, Note, Attention, Column). Writing one in the manuscript of a vertical-writing book causes a build error (both PDF and EPUB). Whether a book is vertical is judged by `contents.latex.base_style` for PDF and by `contents.epub.base_style` for EPUB. Use a horizontal-writing style for boxes.

## 7.1 Syntax

A block from `:::kind` to `:::` becomes a framed box.

```markdown
:::Tips
これはTipsです。
:::
```

To add a caption (title), use the attribute form.

```markdown
:::{.Note cap="キャプション"}
これはノートです。
:::
```

- The opening `:::` and closing `:::` must always be paired.
- If the value of `cap="..."` contains spaces or symbols, enclose it in quotes. If it does not, `cap=caption` also works.

## 7.2 Kinds

Kind names are **case-sensitive**. Any other name does not become a box.

| Kind | Caption | Use |
|---|---|---|
| `Note` | Allowed (effectively required) | Supplementary explanation |
| `Column` | Allowed | Column |
| `Attention` | Allowed | Caution or warning |
| `Tips` | Not allowed | Short supplementary remark |
| `Quote` | Not allowed | Quotation |
| `NontitleQuote` | Not allowed | Quotation without a title |
| `Author` | Optional | Author profile (if the caption is omitted, PDF uses "著者紹介"; EPUB shows no title) |

`Note` looks wrong without a caption, so a caption is effectively required.

`Author` is for a special purpose. Check with the editor before using it. For an author introduction on its own page, use the [author introduction macros](11-directives-macros.html).

## 7.3 What can go inside a box

- Paragraphs
- Lists
- Code blocks
- Figures

**Do not nest tables inside boxes, and avoid nesting boxes.**

## 7.4 Boxes crossing pages

Boxes can cross pages. To specify the page break position, write `%PB%` inside the box ([Chapter 5](05-layout-control.html)). `%LIST_NP%` cannot be used in a code block inside a box.
{% endraw %}
