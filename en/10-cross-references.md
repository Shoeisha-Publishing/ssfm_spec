---
title: 10. Cross-References
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../10-cross-references.html)

# 10. Cross-References

Inserts numbers such as "Figure 1.1" or "Section 3" automatically. Numbers are updated automatically when figures or sections are added or removed.

## 10.1 Syntax

```markdown
[](prefix#IDsuffix)
```

The content of `[]` must always be empty. Inside `()`, write in order: **the characters before the ID (prefix)**, `#`, **the target ID**, and **the characters after the ID (suffix)**. The prefix and suffix surround the automatically assigned number in the output.

| Manuscript | Output |
|---|---|
| `[](図#fig:cat)` | 図1.1 |
| `[](第#sec:ecology節)` | 第1.2節 |
| `[](第#ch:intro章)` | 第1章 |
| `[](付録#subsec:a-1-1項)` | 付録A.1.1項 |
| `[](Chapter #ch:test)` | Chapter 3 |

- The prefix and suffix strings are free. They can be changed to suit the style of the manuscript.
- The suffixes for headings, from largest, are "章" (chapter), "節" (section), and "項" (subsection) in Japanese manuscripts.

## 10.2 Assigning IDs

Attach an ID to the target element in the form `{#type:name}`.

| Element | How to attach |
|---|---|
| Heading | At the end of the heading text: `## 吾輩の生態について{#sec:ecology}` |
| Figure | Right after the image notation: `![吾輩の近影](figs/cat.png){#fig:cat}` |
| Table | Outside the `==` of the caption: `==猫の好物=={#tbl:food}` |
| Listing | Outside the `==` of the caption: `==HelloWorld=={#list:hello}` |

### Recommended types

Any type works as long as the reference and the target match, but the following are recommended to avoid trouble.

| Target | Type |
|---|---|
| Chapter | `ch` |
| Section | `sec` |
| Subsection | `subsec` |
| Figure | `fig` |
| Table | `tbl` |
| Listing | `list` |

### Characters usable in IDs

Alphanumerics, `-`, `_`, and `:` can be used. IDs must not be duplicated within the whole document.

## 10.3 Example

```markdown
## 吾輩の生態について{#sec:ecology}

先ほどの[](第#sec:ecology節)で述べたとおり……

![吾輩の近影](figs/cat.png){#fig:cat}

[](図#fig:cat)に示すように、吾輩は非常に毛並みが良い。

==猫の好物ランキング=={#tbl:food}

|順位|食べ物|
|---|---|
|1|煮干し|
|2|鰹節|

詳細は[](表#tbl:food)を参照してください。
```

## 10.4 Restrictions

- **They do not work inside tables.**
- References to running heads (headers at the top of the page), chapter openers, and chapter titles do not work as they are. Do not use them.
- References to chapters are basically not used.
- You cannot attach IDs to headings, figures, or tables in the prologue to reference them.
- If the target does not exist, the ID is duplicated, or the type is written inconsistently, the reference breaks and `??` is shown in the output.

## 10.5 Relation to web links

This syntax has the same form as the standard Markdown link notation. URLs can be written as ordinary links.

```markdown
[表示するテキスト](https://example.com)
<https://example.com>
```
{% endraw %}
