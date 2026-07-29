# CTeX Theme Demo

A demonstration document showcasing the Typora **CTeX** theme, which mirrors the LaTeX `ctexart` document style: serif body text, sans-serif headings, first-line indentation, and automatic section numbering.

## Text Formatting

Body text uses a serif typeface with a 1.8 line height and a two-character first-line indent on every paragraph, in keeping with LaTeX conventions. The quick brown fox jumps over the lazy dog. Mixed CJK and Latin text should stay well balanced, and inline code like `print("hello")` is visually distinguished from prose.

**Bold text**, *italic text*, ~~strikethrough~~, ==highlight==, subscripts H~2~O, superscripts E=mc^2^, keyboard shortcuts <kbd>⌘</kbd> + <kbd>S</kbd>, and a [hyperlink](https://ctan.org/pkg/ctex).

## Lists

Unordered list:

- First item
- Second item
  - Nested item
  - Nested item
- Third item

Ordered list:

1. Step one
2. Step two
3. Step three

Task list:

- [x] Done
- [ ] Not done

## Quotes and Code

> This is a blockquote. The CTeX theme renders quotes with a deep-red left border and softened text color, evoking the feel of citations in an academic paper.
>
> Quotes may span multiple paragraphs.

Inline code `git init` and a fenced code block:

```python
def fibonacci(n):
    """Return the first n Fibonacci numbers."""
    a, b = 0, 1
    result = []
    for _ in range(n):
        result.append(a)
        a, b = b, a + b
    return result

print(fibonacci(10))
```

## Tables

A booktabs-style table (heavy top and bottom rules, a mid rule under the header, no vertical lines):

| Property | Description | Value |
|----------|-------------|------:|
| Line height | line-height | 1.8 |
| Font size | font-size | 16px |
| Indent | text-indent | 2em |

## Mathematics

Inline formula $E = mc^2$ and a display formula:

$$
\int_{-\infty}^{\infty} e^{-x^2}\, dx = \sqrt{\pi}
$$

A matrix:

$$
A = \begin{pmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{pmatrix}
$$

## Conclusion

The above demonstrates the principal typographic elements of the CTeX theme. When exported to PDF, the theme automatically applies page margins and body width for output that closely resembles LaTeX typesetting.
