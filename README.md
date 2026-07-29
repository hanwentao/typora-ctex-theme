# Typora CTeX Theme

一款仿照 LaTeX [CTeX](https://ctan.org/pkg/ctex)（`ctexart`）文档样式的 Typora 主题。正文宋体、标题黑体、首行缩进、章节自动编号，导出 PDF 接近论文排版质感。

## 特性

- **字体搭配**：正文宋体（Songti / SimSun），标题黑体（Heiti / SimHei）
- **首行缩进**：所有正文段落首行缩进 2 个字宽
- **章节自动编号**：`##`、`###`、`####` 自动编号为 `1`、`1.1`、`1.1.1`
- **两端对齐**，行高 1.8，适合中英文混排
- **booktabs 风格表格**：仅保留顶/底粗线与表头中线，无竖线
- **深红色边框引用块**、GitHub 风格代码高亮
- **PDF 导出优化**：`@page` 页边距、避免标题/表格跨页

## 标题层级约定

主题将 Markdown 标题映射为 LaTeX 结构：

| Markdown | LaTeX | 效果 |
|----------|-------|------|
| `# 标题` | `\maketitle` | 居中显示，**不编号**（文档标题） |
| `## 章节` | `\section` | 自动编号 `1`、`2`、`3` |
| `### 小节` | `\subsection` | 自动编号 `1.1`、`1.2` |
| `#### 子小节` | `\subsubsection` | 自动编号 `1.1.1` |

> 因此每个文档建议只用 **一个** `#` 作为标题。

## 安装

1. 打开 Typora → **偏好设置** → **外观** → 点击「打开主题文件夹」
2. 将 [`ctex.css`](./ctex.css) 复制到该目录
3. 重启 Typora，在顶部「主题」菜单中选择 **CTeX**

macOS 下主题目录通常为：

```
~/Library/Application Support/abnerworks.Typora/themes/
```

## 自定义

编辑 `ctex.css` 顶部的 `:root` 变量即可调整配色与字体：

- `--font-song`：正文字体
- `--font-hei`：标题字体
- `--font-mono`：代码字体
- `--link`、`--accent`、`--text` 等：颜色

**关闭首行缩进**：删除或注释 `#write > p { text-indent: 2em; }`。

**关闭章节自动编号**：删除所有含 `counter-reset` / `counter-increment` / `::before` 的规则。

## 预览

用 Typora 打开 [`demo.md`](./demo.md) 即可预览全部排版元素。

## 字体说明

主题优先调用系统字体；如缺失会自动回退：

- 英文/拉丁：`LMRoman10`（Latin Modern，LaTeX 默认字体）/ `CMU Serif`
- 宋体（中文正文）：`Songti SC` / `STSong` / `Source Han Serif SC` / `SimSun`
- 黑体（中文标题）：`Heiti SC` / `STHeiti` / `PingFang SC` / `Source Han Sans SC` / `SimHei`
- 等宽（代码）：`Maple Mono` / `Maple Mono NF CN` / `Maple Mono CN` / `JetBrains Mono` / `Menlo`

## 许可证

MIT License，详见 [LICENSE](./LICENSE)。

CTeX 本身（LaTeX 宏包）版权归 CTEX.ORG 等，本仓库仅仿照其视觉样式，与 CTeX 项目无隶属关系。
