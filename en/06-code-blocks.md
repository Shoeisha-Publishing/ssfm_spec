---
title: 6. Code Blocks
lang: en
---
{% raw %}
[Contents](index.html) | [日本語](../06-code-blocks.html)

# 6. Code Blocks

Vertical-writing styles (such as `book_tate_1`) have no code blocks (listings). Writing a code block in the manuscript of a vertical-writing book causes a build error (both PDF and EPUB). Whether a book is vertical is judged by `contents.latex.base_style` for PDF and by `contents.epub.base_style` for EPUB. Use a horizontal-writing style when you need code. Inline code (`` `...` ``) is not subject to this restriction.

## 6.1 Basics

A region enclosed by three backticks or by `~~~` becomes a code block (listing).

````markdown
```cpp
#include <iostream>

int main()
{
    std::cout << "Hello world" << std::endl;
    return 0;
}
```
````

- The closing fence must use **the same symbol as the opening** and must always be paired. Forgetting to close it breaks the processing of everything that follows, such as headings.
- A language name (for example, `cpp`) can follow the opening. Syntax coloring in EPUB is currently unsupported.
- The language name is treated by the typesetting system as the kind of code. There is a `cmd` kind for showing terminal commands.
- Do not escape special characters in code.

## 6.2 Listings with captions

Write `==caption==` in the paragraph right before a code block to make a listing with a caption. Place the code block immediately after the caption.

````markdown
==Hello world=={#list:example}

```cpp
#include <iostream>

int main()
{
    std::cout << "Hello world" << std::endl;
    return 0;
}
```
````

- The inside of `==` is the caption text; `{#list:example}` outside is the ID for references (optional).
- Numbers are assigned automatically and displayed like "Listing 1.1: Hello world" (the prefix can be changed in the settings).
- Do not put text between the caption and the code block. The caption would be output as an ordinary paragraph.
- Reference it with `[](リスト#list:example)` ([Chapter 10](10-cross-references.html)).

## 6.3 Specifying wrap positions in code

To specify where a long line wraps, write `↵` (or `%LIST_NL%`) at that position.

- In PDF, the line wraps at that position.
- In EPUB, the symbol and the line break right after it are removed.

## 6.4 Page breaks inside code blocks

To break the page at a position inside a code block, insert a line containing only `%LIST_NP%`.

- The line does not remain in the output. It works in ordinary code blocks and in the `cmd` kind.
- Do not write it on the same line as other text. Make it a line of **that string only**.
- In EPUB, the line is simply removed.
- **It cannot be used in a code block inside a box.** Writing it causes a PDF build error. Move the code block outside the box.
- It cannot be used in inline code.
- `%PB%` has no effect inside a code block.

## 6.5 Unusable characters

Do not use the full-width dash "―" (U+2015) inside code blocks (it can be used outside code blocks). See [Chapter 12](12-reference.html).
{% endraw %}
