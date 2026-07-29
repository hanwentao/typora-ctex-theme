# CTeX 主题演示文档

这是一个演示文档，用于展示 Typora **CTeX** 主题的排版效果。主题仿照 LaTeX 的 `ctexart` 文档样式：正文宋体、标题黑体、首行缩进、章节自动编号。

## 文字排版

中文正文使用宋体，行距 1.8，段落首行缩进两个字符宽度，与 LaTeX 习惯一致。The quick brown fox jumps over the lazy dog. 中英文混排（CJK and Latin mixed text）应当比例协调，行内代码 `print("hello")` 与正文颜色区分。

**加粗文字**、*斜体文字*、~~删除线~~、==高亮标记==、下标 H~2~O、上标 E=mc^2^、行内键位 <kbd>⌘</kbd> + <kbd>S</kbd>，以及[超链接](https://ctan.org/pkg/ctex)。

## 列表

无序列表：

- 第一项
- 第二项
  - 嵌套项
  - 嵌套项
- 第三项

有序列表：

1. 步骤一
2. 步骤二
3. 步骤三

任务列表：

- [x] 已完成
- [ ] 未完成

## 引用与代码

> 这是一段引用文字。CTeX 主题的引用块使用深红色左边框，文字颜色减淡，营造学术论文中引文的质感。
>
> 引用可以包含多段。

行内代码 `git init` 与代码块：

```python
def fibonacci(n):
    """返回斐波那契数列前 n 项。"""
    a, b = 0, 1
    result = []
    for _ in range(n):
        result.append(a)
        a, b = b, a + b
    return result

print(fibonacci(10))
```

## 表格

booktabs 风格表格（顶线与底线加粗、表头下加中线，无竖线）：

| 项目 | 说明 | 数值 |
|------|------|-----:|
| 行高 | line-height | 1.8 |
| 字号 | font-size | 16px |
| 缩进 | text-indent | 2em |

## 数学公式

行内公式 $E = mc^2$ 与行间公式：

$$
\int_{-\infty}^{\infty} e^{-x^2}\, dx = \sqrt{\pi}
$$

矩阵：

$$
A = \begin{pmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{pmatrix}
$$

## 总结

以上为 CTeX 主题的主要排版元素演示。导出为 PDF 时，主题会自动应用页面边距与正文宽度，输出效果接近 LaTeX 论文排版。
