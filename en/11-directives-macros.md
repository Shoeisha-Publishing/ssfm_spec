---
title: 11. IF Directives and Macros
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../11-directives-macros.html)

# 11. IF Directives and Macros

## 11.1 IF directives

Switch what is written depending on the type of output.

```markdown
@@IF_PDF_ALL
(valid for all PDF-based outputs)
@@ENDIF
```

### List of directives

| Directive | Valid outputs |
|---|---|
| `@@IF_EPUB` | Reflowable EPUB. Use for elaborate HTML/CSS (in builds without a publication yml, HTML tags are errors; see [2.6](02-document-structure.html)) |
| `@@IF_PDF_ALL` | Print PDF, e-book PDF, fixed EPUB. Use for elaborate LaTeX (in builds without a publication yml, LaTeX written directly inside does not work; see [2.6](02-document-structure.html)) |
| `@@IF_PAPER_PDF` | Print PDF only. Useful for making figures color in e-books, for example |
| `@@IF_E_PDF` | E-book PDF and fixed EPUB |

### Rules

- You must always close with `@@ENDIF`.
- Do not nest them. Writing another `@@IF_*` while one is open is a build error.
- Write a directive **on a line by itself**. Do not put other characters on the same line.
- `@@IF_PDF` and `@@ELSE` have been **removed**. Writing them makes the build fail.
- Avoid heavy use. Keep it to the minimum necessary, such as switching vector figures or writing LaTeX/HTML directly.
- When writing the same figure ID (`{#fig:x}`) twice for different outputs, confirm that only one of them remains for each output.

### Example: switching images by output

```markdown
@@IF_PDF_ALL

![ロゴ（PDF版）](figs/logo.png){#fig:logo}

@@ENDIF
@@IF_EPUB

![ロゴ（EPUB版）](figs/logo.jpg){#fig:logo}

@@ENDIF
```

## 11.2 Macros

Instructions beginning with `@@@`, written **on a line by themselves**. A line with other characters after it is not replaced.

### Number-setting macros

Start heading numbers midway. See [3.8 Restarting numbers midway](03-headings.html).

### Controlling running heads (PDF)

Controls the running head of the page on which the macro is written.

| Macro | Effect |
|---|---|
| `@@@PDF_HASHIRA_NONE` | Show no running head |
| `@@@PDF_HASHIRA_DEFAULT` | Show the default running head |
| `@@@PDF_HASHIRA_ONLY_NOMBRE` | Show only the page number |

Nothing happens in EPUB. They are used mainly by editors to adjust chapter openers and other special pages.

### Author introduction page

Sets an author introduction on its own page. Write each of the three macros on a line by itself.

```markdown
@@@BEGIN_AUTHOR(About the author)

@@@AUTHOR_NAME(Taro Yamada)

Born in 1980. ...

@@@END_AUTHOR
```

| Macro | Effect |
|---|---|
| `@@@BEGIN_AUTHOR(caption)` | Breaks the page and starts the author introduction box (`Author`) |
| `@@@AUTHOR_NAME(name)` | Shows the author name in large bold type |
| `@@@END_AUTHOR` | Closes the author introduction box |

- `@@@BEGIN_AUTHOR` and `@@@END_AUTHOR` must be paired.
- Write `@@@AUTHOR_NAME` between the two (not inside a list or similar). For several authors, repeat the set of name and text.
- `"` and `\` cannot be used inside the parentheses (build error).
- In PDF, the page is broken and **one blank page** is inserted before the introduction starts. The first page of the introduction has no running head and no page number.
- With empty parentheses, `@@@BEGIN_AUTHOR()`, the title in PDF is 「著者紹介」. In EPUB no title is shown.
- In EPUB, a new page starts at that position. No frame is drawn.
- The macros are replaced even when written at the start of a line inside a code block, so they cannot be shown as an example in a manuscript.

### Page breaks in EPUB

| Macro | Effect |
|---|---|
| `@@@EPUB_NEW_PAGE` | Forces a page split at that position in reflowable EPUB. Nothing happens in PDF |
{% endraw %}
