---
title: 9. Figures and Tables
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../09-figures-tables.html)

# 9. Figures and Tables

## 9.1 Figures

```markdown
![キャプション](figs/cat.png){#fig:cat}
```

- Put an image in **a paragraph by itself**. Do not write it in the same paragraph as text.
- The image file must exist and its extension must be one of `.png`, `.jpg`, `.jpeg`, `.gif`, or `.pdf`. The path is relative to the manuscript and images are normally placed under `figs/`.
- When you use a `.pdf` (vector figure), **also put a `.png` with the same name in the same folder** (`figs/cat.png` for `figs/cat.pdf`). The PDF output uses the PDF, and EPUB uses the PNG. The PNG is not generated from the PDF automatically, so recreate both when you change a figure. Write the extension in lowercase (`.pdf`).
- `{#fig:cat}` is the ID for references. It can be omitted for figures that are not referenced.
- An empty caption (`![](figs/cat.png)`) makes a figure without a caption.
- Numbers are assigned automatically and displayed like "Figure 1.1: caption".

### Specifying the width

In PDF only, the width can be specified by writing `{{width}}` in the caption. The unit is `mm` or `cm`; if omitted, `mm` is assumed. This specification is removed from the output caption.

```markdown
![キャプション{{100mm}}](figs/cat.png)
![キャプション{{8cm}}](figs/cat.png)
```

In EPUB the width specification is ignored. Adjust the size of the image file itself.

### Full-page figures and top figures (PDF only)

There are two page-level figure layouts (for both vertical and horizontal writing). The image fits inside the type area.

**Full-page figure**: add `{.page-full}` to the image. The page holds only the figure, and the image fits in the center of the type area, keeping its aspect ratio. A caption is added only if you write one, left-aligned at the bottom of the type area (numbered in sequence with ordinary figures). An empty caption makes it a figure without a caption.

```markdown
![キャプション](figs/cat.png){.page-full #fig:cat}
![](figs/logo.png){.page-full}
```

**Figure at the top, text below**: write a figure first inside a `::: {.fig-top}` fence, followed by the text for that page. The figure takes the width of the type area, and its height follows from the aspect ratio. The caption goes directly under the figure and the text continues below it (in vertical writing, as shorter vertical lines).

```markdown
::: {.fig-top}
![キャプション](figs/cat.png){#fig:cat}

Text placed below the figure.
:::
```

- Both layouts break the page before and after.
- The first item in a `.fig-top` fence must be a figure (`![…](…)`) or a table. If it is neither, the build fails (for placing tables, see [9.4](09-figures-tables.html)).
- Keep the text in a `.fig-top` fence to an amount that fits on one page. The overflow continues on the next page with the same shorter lines. Do not write headings inside the fence.
- In EPUB, `.page-full` becomes an ordinary figure, and the `.fig-top` fence is removed so that the figure and text appear as usual.
- The width specification `{{width}}` cannot be used with these (the image is scaled to the type area).

## 9.2 Tables

Many devices do not display tables as intended in reflowable EPUB, so it is recommended to avoid tables where possible, for example by using lists or prose.

### Usable table notation

The following notations can be used.

| Notation | Outline |
|---|---|
| Pipe tables | The common Markdown table, with columns separated by pipe characters |
| Pandoc simple tables | A table with a `---` line under the column headers |
| Pandoc multiline tables | A table whose cells can span multiple lines |
| Pandoc grid tables | A table drawn with `+---+` frames. Cells can contain lists and more |
| Raw LaTeX | Complex tables such as merged rows (see "Special tables" below) |

Example of a pipe table:

```markdown
|ID|名前|好きな食べ物|
|---|---|---|
|0|山田太郎|寿司|
|1|山本智史|ラーメン|
```

### Restrictions inside tables

- Cross-references do not work inside tables.
- Using the ruby vertical bar `|` in a table cell conflicts with the cell separator.

## 9.3 Captions

Write `==caption==` in the **paragraph right before** a table or code block.

```markdown
==表タイトル=={#tbl:example}

|ID|名前|
|---|---|
|0|山田太郎|
```

- **Inside** `==`: the caption text, column widths `{width1, width2, ...}` (tables, PDF only), and an alternative image `{{image path}}` (tables, EPUB only).
- **Outside** `==`: the label for references, `{#type:name}`.
- `{ ... }` (single braces) is for column widths, and `{{ ... }}` (double braces) is for an image path. Do not confuse them.
- Place the table or code block **immediately after** the caption. If text is put between them, the caption is output as an ordinary paragraph.
- Table numbers are assigned automatically and displayed like "Table 1.1: caption".

## 9.4 Column widths (PDF)

In PDF, the width of each table column can be fixed. Write the widths in braces, separated by commas, at the **end of the inside** of `==` in the caption. Without it, widths are calculated automatically from the amount of text.

```markdown
==カスタム列幅の表{20mm, 40mm, 30mm}==

|ID|名前|好きな食べ物|
|---|---|---|
|0|山田太郎|寿司|
```

### Fixing only some columns

Leave the columns that should be automatic empty (only the comma).

```markdown
==名前の列だけ広げる表{20mm, , 30mm}==
```

In this example, column 1 is fixed at 20 mm and column 3 at 30 mm, and column 2 is adjusted automatically to the remaining width.

### Notes

- Always write the column widths `{...}` **before (inside)** the closing `==`. Written outside, as in `==caption=={...}`, they are not recognized and are output as literal text.
- Widths are lengths such as `mm`. Write them from the left, one per column.
- The column widths of multiline tables and grid tables follow the ratio of the rule widths (`---`, `+---+`). A table whose rules total fewer than 72 characters is set narrower than the text area. Align the header row of a multiline table with the column positions (if it is off by one character, the header text is split into the neighboring column).
- Long alphanumeric strings, URLs, and hash values inside a cell do not break and stick out of the cell. Insert a half-width space at a suitable position so that they can break.

### Placing tables in vertical-writing books (PDF only)

Even in a vertical-writing book, tables are not rotated and are set horizontally.

- **Whole page (default)**: if nothing is specified, the table is placed on a horizontal-writing page. The page is broken before and after, and a long table continues on the following pages. Writing `==caption=={#tbl:name .page-full}` has the same effect.
- **Table at the top of the page, text below**: write the table (starting from the caption line, if there is one) first inside a `::: {.fig-top}` fence, followed by the text for that page. The table has the width of the text area, the caption is directly below the table, and the text continues below it in vertical writing.

```
::: {.fig-top}
==Table caption=={#tbl:name}

| Name | Age |
|---|---|
| Taro | 30 |

Text that goes below the table.
:::
```

- A table at the top must fit on one page. The header row is not repeated. Do not write a heading inside the fence.
- In horizontal-writing books, a table is placed in the flow of the text as usual when nothing is specified. Writing a table in a `.fig-top` fence places it at the top.
- In EPUB, the fence is removed and the table is placed as usual.

## 9.5 Special tables

For complex tables such as merged rows, the better approach is to write LaTeX `longtable` directly for PDF, and to provide a separate image (or HTML) for EPUB. Use [IF directives](11-directives-macros.html) to write them separately.

````markdown
@@IF_PDF_ALL

\begin{longtable}[]{|l|l|}
\caption{特殊な表}\tabularnewline
\hline
分類 & 項目 \\
\hline
\endhead
\multirow{2}{*}{果物} & りんご \\
\cline{2-2} & みかん \\ \hline
\end{longtable}

@@ENDIF
@@IF_EPUB

![特殊な表](figs/special_table.png)

@@ENDIF
````

The LaTeX table macros provided by the typesetting system (`\TItem{}`, `\TIColor`, `\ThickHline`) can be used. **Do not change LaTeX written by an author.**

## 9.6 Alternative display for reflowable EPUB

In reflowable EPUB, table layout may break. If you write `{{image path}}` inside `==` in the caption, EPUB shows that image instead of the table. PDF typesets the table as it is.

```markdown
==グリッド表の例{{figs/table_alt.png}}==

+---------------+---------------+
| Fruit         | Price         |
+===============+===============+
| Bananas       | $1.34         |
+---------------+---------------+
```
{% endraw %}
