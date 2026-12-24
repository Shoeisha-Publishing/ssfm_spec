---
title: 4. Inline Notation
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../04-inline.html)

# 4. Inline Notation

Notation applied to part of a sentence. Do not put meaningless spaces before or after it.

## 4.1 Overview

| Purpose | Notation | PDF | EPUB |
|---|---|---|---|
| Bold | `**bold**` | Yes | Yes |
| Text color | `[text]{color=red}` | No color at present | No color at present |
| Emphasis dots | `[text]{.bouten}` | Vertical writing only | Text only |
| Tate-chu-yoko | `[20]{.yoko}` | Vertical writing only | Text only |
| Ruby | Inside braces, write base text, a half-width vertical bar, then the ruby (see "Ruby" below) | Yes | Yes |
| Inline code | Enclose in backticks | Yes | Yes |
| Emoji | Write as is (to make one color: `[🚀]{.color}`) | Image (black and white by default) | Image (black and white by default) |
| Footnote | `^[note text]` or `[^ID]` | Footnote | Popup and list at chapter end |
| Index | `\index{reading@term}` | Yes | Not output |
| Cross-reference | `[](図#fig:x)` | Yes | Yes |
| Subscript | `~x~` | **Not supported** | **Not supported** |

## 4.2 Bold

Enclose text in `**`. To display `*` itself, write `\*`.

```markdown
**太字**になります。アスタリスクは\*のように書きます。
```

## 4.3 Text color

Write `[text]{color=colorname}`. It can be combined with bold (`**[text]{color=red}**`).

```markdown
[重要]{color=red}な点と、**[太字の青]{color=blue}**
```

The usable colors are determined by `contents.color_mode` in the configuration file (1 if omitted).

| color_mode | Usable color names |
|---|---|
| 1 (default) | None. All color specifications are ignored and only the text remains |
| 2 | `toku` (the spot color of two-color printing) |
| 4 | `red` `blue` `green` |

- Inside `{}`, write only `color=colorname`. When `color_mode` is 2 or 4, adding classes or other attributes causes a build error (when it is 1, there is no error and only the text remains).
- A color name that is unusable for the `color_mode` (for example, `red` in two-color mode) or an undefined color name causes a build error.
- A `color_mode` other than 1, 2, or 4 is an error.
- Color values can be overridden in the publication yml with `contents:` → `colors:`.
- At present, no color is applied in PDF or EPUB (only the text is output).

## 4.4 Emphasis dots (bouten)

Write `[text]{.bouten}`.

```markdown
[なぜなのか]{.bouten}は説明してくれない
```

- Effective only in PDF with a vertical-writing style. With a horizontal-writing style, only the text is output.
- Inside `{}`, write only the class name (`.bouten`).

## 4.5 Tate-chu-yoko

In vertical writing, fits digits or Latin letters horizontally into the width of one vertical character. Write `[20]{.yoko}`.

```markdown
3月[20]{.yoko}日、[95]{.yoko}％
```

- Effective only in PDF with a vertical-writing style. With a horizontal-writing style, only the text is output.
- Use it for short strings such as dates or two- to three-digit numbers. Avoid long strings, which become hard to read.
- Inside `{}`, write only the class name (`.yoko`).
- In EPUB it is currently not converted and only the text is output.

## 4.6 Ruby

Write `{base text|ruby}`. The base text and the ruby are separated by a half-width vertical bar `|`.

```markdown
{闇の翼|ダークウィング}
```

- Write only one vertical bar (mono ruby and escaping with `\|` cannot be used; they cause a build error in PDF). A base text containing a space does not become ruby.
- A string is recognized as ruby when a vertical bar appears inside braces. Do not write this form for any other purpose.
- Inside a table cell, the vertical bar conflicts with the cell separator. Be careful when using ruby in tables.

## 4.7 Inline code

Enclose code in the text with backticks.

```markdown
変数`value`に0を代入します
```

- Do not escape special characters (`* $ _ # % & { } ~ ^ [ ] !`) inside. Write them as they are, such as `` `METADATA$ROW_ID` `` or `` `a*b` ``. If you write `` `\$` ``, the `\` is displayed as well.
- Quotation marks `"` `'` and hyphens `-` inside are adjusted by the typesetting system.
- In EPUB, it is converted to `<code>`. `--` and `...` are displayed as they are, and are not changed to `–` or `…`.
- To include a backtick inside the code, enclose it with more backticks than the longest run of backticks inside (for example, `` a`b `` becomes code with one backtick between a and b). If the content starts or ends with a backtick, put one space just inside the enclosing backticks (for example, `` `x` ``). These spaces are not displayed.

### Line breaks in long inline code

When inline code does not fit at the end of a line, write `%CODE_BR%` at the position where it should break.

```markdown
`com.example.service%CODE_BR%.UserAccount.createDefaultInstance(arg)`
```

- In PDF, the line breaks at that position, and the broken line is justified by evenly widening the letter spacing. Hyphenation is not applied to this code. In EPUB it does nothing and the token is removed.
- Write `%CODE_BR%` only inside inline code. Outside, it is output as literal text.
- If the part before the break position does not fit on one line, it sticks out on the right. Place it where the part fits.
- Using it in short code opens the letter spacing too wide.
- It can be written in multiple places.
- To show the string `%CODE_BR%` itself, for example in an explanation, make only that string into inline code.

## 4.8 Footnotes

There are two ways to write footnotes, and they can be mixed.

**Written directly in the text**: starts with `^[` and ends with `]`.

```markdown
本文文章の中に、注釈文^[注釈文はEPUBではポップアップ、PDFでは脚注となります。]を挿入できます。
```

**Written separately**: a pair of `[^ID]` and `[^ID]: note text`.

```markdown
本文文章の中に、注釈文[^1-1]を挿入できます。

[^1-1]: 注釈文はEPUBではポップアップ、PDFでは脚注となります。
```

- IDs must not be duplicated. Using "chapter number-note number" (`[^1-1]`) makes duplication less likely. The ID is for internal identification and is not displayed.
- The note text can be placed anywhere.
- Note numbers are assigned automatically and **restart from 1 in each chapter**. In both PDF and EPUB they are shown as a superscript `[N]` in the text and at the start of the note. Do not write numbers in the manuscript.
- Even if both forms are mixed, numbering starts from 1 in the order of appearance in the text. The ID value and the position of the definition do not affect the number.
- In EPUB, readers that support popups can show the note from the number in the text. A list of notes is also shown at the end of each chapter, and the numbers in the list link back to the text.

## 4.9 Index

PDF only. Write an index keyword as `\index{reading@term}`. For terms without a reading (such as English words), write `\index{word}`.

```markdown
今日は\index{たんたんめん@担々麺}担々麺を食べた。Bach\index{Bach, J.S.}を聞いていた。
```

Separate sub-keywords with `!`.

```markdown
今日は\index{たんたんめん@担々麺}\index{らーめん@ラーメン!たんたんめん@担々麺}担々麺を食べた。
```

- Placing the entry **immediately before** the term is recommended. Immediately after is also acceptable, but a long term may straddle pages.
- An index entry attached to a heading is not picked up. If you want one, write it at the start of the text that follows.
- **Only inside index entries**, LaTeX special characters such as `_` must be escaped with `\`. In builds without a publication yml this manual escaping is unnecessary (`& % $ # _` are escaped automatically, and `\ { } ^ ~` cannot be used; see [2.6](02-document-structure.html)).
- Index keywords cannot be formatted as code.
- It is not output in EPUB.

## 4.10 Emoji

You can write emoji as they are in body text, headings, lists, tables, footnotes, and code (code blocks and inline code). In both PDF and EPUB they are output as black-and-white images (they do not depend on fonts). To make only certain emoji color, use `{.color}` below.

```markdown
Tests passed ✅ Failed ❌ 👍🏽 ❤️ 1️⃣
```

- Most Unicode emoji can be used. Emoji with skin tones (👍🏽), emoji joined with ZWJ (👨‍👩‍👧), and keycaps (1️⃣) are also supported.
- Flags (🇯🇵) also become images (the standard countries and regions in Unicode). Emoji that are too new to have an image stay as text and are not displayed in the PDF.
- Even without the variation selector (U+FE0F), emoji that are not in JIS X 0213, such as ✔ ⚠ ✖ ✂ ✈ ❤ ➡, become images. Writing `✔` and `✔️` gives the same result. Characters that are in JIS X 0213, such as © ™ ♥ ☎ ♨ ▶, are output as text (▶ is an unusable character; see [12.4](12-reference.html)). To keep an emoji as text, follow it with U+FE0E (but U+FE0E is itself unusable, and a font without the glyph shows a missing character).
- An image is one character wide. In code it is as wide as two half-width characters.
- Emoji also become images in a code block placed inside a bulleted list, a numbered list, or a quotation.
- Emoji in the PDF are images, so they cannot be searched or copied as text. In EPUB the original emoji is included as alternative text.
- An emoji in a heading appears as an image in the PDF table of contents. It does not appear in PDF bookmarks.
- Emoji are black-and-white images by default. To make only certain emoji color, enclose them like `[🚀]{.color}`, with square brackets and `{.color}`. Several emoji can be enclosed together (`[✅ 👍🏽 ❤️]{.color}`), and it also works inside bold text. Emoji inside code are always black and white.
- The black-and-white images are line drawings, so their designs differ slightly from the color ones (a flag is not a picture of the flag but a design with the country code letters, and skin tones are not applied).

{% endraw %}
