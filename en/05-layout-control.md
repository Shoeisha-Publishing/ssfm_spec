---
title: 5. Layout Control Commands
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../05-layout-control.html)

# 5. Layout Control Commands

Strings written in the text to adjust typesetting are called **control tokens**. They are uppercase names enclosed in `%` and are **for adjusting PDF typesetting**. In EPUB they simply disappear and have no effect.

Control tokens are mainly for **editors**, to be used when the natural typesetting result is wrong. Do not add them carelessly to an author's manuscript. For EPUB-only adjustments, use [IF directives](11-directives-macros.html).

## 5.1 Overview

| Token | Meaning | Where to write | PDF | EPUB |
|---|---|---|---|---|
| `%BR%` | Forced line break. The broken line is left-aligned | Headings, body | Break | Removed |
| `%LB%` | Line break in the body. The line is justified to the full line width | Body only (not in headings) | Break and justify | Removed |
| `%PB%` | Page break | Body, inside boxes | Page break | Removed |
| `%PNB%` | Page break, and no first-line indent for the next paragraph | Body, inside boxes | Same | Removed |
| `%BLP%` | Page break and insert a blank page | A paragraph by itself (not inside boxes) | One blank page | Removed |
| `%SL%` | One blank line | A paragraph by itself | One blank line | Blank line |
| `%NS%` | Remove the first-line indent of a paragraph | Start of a paragraph | No indent | No indent |
| `%CODE_BR%` | Break position in inline code | Inside inline code | Break and justify | Removed |
| `%LIST_NL%` / `↵` | Wrap position in a code block | Inside a code block | Wrap | Removed |
| `%LIST_NP%` | Page break inside a code block | On a line by itself inside a code block | Page break | Line removed |

Write tokens **exactly, in uppercase**. With spaces, as in `% PB %`, they have no effect and remain in EPUB.

## 5.2 Line breaks

### Choosing between `%BR%` and `%LB%`

- To break while **keeping the line left-aligned**: `%BR%`
- To break and **justify the line to the full width** (spreading the letter spacing): `%LB%`

```markdown
吾輩は%LB%猫である。%PB%

名前はまだ無い。
```

- `%LB%` is for the body. Use `%BR%` for line breaks in headings.
- A short line justified with `%LB%` gets wide letter spacing. Use it at a position close to the end of the line.

## 5.3 Page breaks

- `%PB%`: page break.
- `%PNB%`: page break, and the next paragraph also has no first-line indent.
- `%BLP%`: page break and insert one blank page. Left or right page does not matter. The blank page has no header or footer. Write it as a **paragraph by itself**.

### Page breaks inside boxes

Page breaks with `%PB%` and `%PNB%` also work inside boxes. The box is split at that position and continues on the next page. The title is not repeated on the continuing page.

```markdown
:::Note
1段落目です。

2段落目です。%PB%

次のページに続く段落です。
:::
```

`%BLP%` cannot be used inside boxes. Writing it causes a PDF build error.

### Boxes and code blocks that cross pages

When a box or code block crosses a page, whether by a specified page break or naturally, the edges just before and after the break are square. The title is not repeated on the continuing page.

### Page-level styles (pagemode, PDF only)

Only the range enclosed by `::: {.pagemode name="name"}` … `:::` is typeset in a different mode (writing direction, layout, fonts, and so on). The page breaks before and after the fence.

```markdown
::: {.pagemode name="yoko"}
Only this page is typeset horizontally inside a vertical-writing book.
:::
```

- `name` may contain only alphanumeric characters and hyphens (anything else is a build error in PDF; in EPUB it is also an error in builds without a publication yml).
- The usable names are those defined in the style. In vertical-writing styles, `yoko` is available: it typesets only that page horizontally, in the same fonts as the body. A name with no definition does nothing (no page break either).
- Adding a mode that changes fonts, background, or running heads needs a setting on the typesetting system side (consult the editor).
- The colophon and inquiry pages automatically become horizontal pages even in vertical-writing books. You do not need to specify them in the manuscript.
- Do not write headings inside the fence.
- In EPUB, the fence is removed and its contents appear as usual.

## 5.4 Blank lines

When you need a blank line (one line of space), place a paragraph containing only `%SL%`. Separate it from the surroundings with blank lines. Do not write it in the same paragraph as other text.

```markdown
吾輩は猫である。名前はまだ無い。

%SL%

どこで生れたかとんと見当がつかぬ。
```

## 5.5 Controlling indentation

Normally the first line of a paragraph is indented. To remove the indent, for example right after a list, start the paragraph with `%NS%`.

```markdown
私が好きなラーメンは、

- 家系ラーメン
- 醤油ラーメン

%NS%です。
```

Place `%NS%` only at the start of a paragraph. Do not place it mid-sentence.

## 5.6 Control inside code blocks

`%LIST_NL%` (or `↵`) and `%LIST_NP%` are used inside code blocks. See [Chapter 6](06-code-blocks.html) for details.

## 5.7 Horizontal rules

`---` becomes a thin rule in PDF. Surround it with blank lines.

## 5.8 Notes on use

- Control tokens are for adjusting PDF. They disappear in EPUB, but check that none remain in the output.
- `%BR%` is the only control token allowed in headings.
- Heavy use of control tokens makes the layout fragile against layout changes. Keep them to the minimum necessary.
{% endraw %}
