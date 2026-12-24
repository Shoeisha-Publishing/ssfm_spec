---
title: 8. Lists
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../08-lists.html)

# 8. Lists

## 8.1 Bulleted lists

Write `*` or `-` at the start of a line, then a space, then the item.

```markdown
- いろは
- にほへ
- とちりぬるをわかよ
    - たれそつ
    - ねならむ
```

## 8.2 Numbered lists

Forms such as `1.` and `i.` can be used.

```markdown
1. いろは
2. にほへ
3. とちりぬるをわかよ
    i. たれそつ
    ii. ねならむ
```

Numbers are assigned automatically, so writing `1.` for every item is fine. This style is convenient for manuscripts in which items may be added or reordered.

```markdown
1. いろは
1. にほへ
1. とちりぬるをわかよ
    i. たれそつ
    i. ねならむ
```

## 8.3 Rules

- Indent with **four half-width spaces**.
- You must put a **blank line before** a list. Without it, the text does not become a list.
- To continue with unindented text right after a list, start that paragraph with `%NS%` ([Chapter 5](05-layout-control.html)).
- `*` and `-` look the same in the output.
{% endraw %}
