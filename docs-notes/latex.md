# LaTeX语法知识笔记

> 本文系统整理 LaTeX 核心语法与学术排版知识，分为两大部分：第一部分聚焦**数学公式**（同时覆盖 Markdown/MathJax/KaTeX 渲染环境与完整 LaTeX `amsmath` 环境），第二部分基于现代 **TeX Live + XeLaTeX + `ctex`** 方案系统讲解**文档排版**（骨架结构、版式、浮动图表、交叉引用、参考文献、伪代码与排错）。各章节均采用“核心知识讲解 + 源码样例（公式部分附渲染预览）”的方式编写，便于系统学习与查阅。

## 目录

- [第一部分：数学公式](#第一部分数学公式)
  - [1. 数学模式与基础结构](#1-数学模式与基础结构)
  - [2. 常用数学符号与字体](#2-常用数学符号与字体)
  - [3. 定界符、矩阵与分段函数](#3-定界符矩阵与分段函数)
  - [4. 多行公式对齐、编号与间距微调](#4-多行公式对齐编号与间距微调)
- [第二部分：文档排版](#第二部分文档排版)
  - [5. 编译工具链与文档骨架](#5-编译工具链与文档骨架)
  - [6. 章节结构、正文排版与页面版式](#6-章节结构正文排版与页面版式)
  - [7. 浮动体：图片与表格排版](#7-浮动体图片与表格排版)
  - [8. 交叉引用、参考文献与超链接](#8-交叉引用参考文献与超链接)
  - [9. 代码清单、算法伪代码与宏封装](#9-代码清单算法伪代码与宏封装)
  - [10. 高频宏包地图与编译排错速查](#10-高频宏包地图与编译排错速查)

---

## 第一部分：数学公式

> 本部分语法在完整 LaTeX 文档（需加载 `\usepackage{amsmath, amssymb}`）以及支持 MathJax / KaTeX 的 Markdown 编辑器（GitHub、VS Code、Typora、Obsidian、Jupyter）中均通用；存在平台差异处会专门标注。

### 1. 数学模式与基础结构

#### 1.1 行内公式与行间公式

LaTeX 将数学排版严格划分为**行内数学模式（Inline Math）**与**行间/显示数学模式（Display Math）**，两者的核心区别不仅是“嵌在文字中”还是“独立居中”，更在于**公式的垂直压缩策略**——行内模式为了不撑破正文行距，会自动压扁分式并把求和/积分的上下限挪到符号右侧；行间模式则按完整尺寸舒展排版。

| 模式 | Markdown / 经典写法 | 现代 LaTeX 推荐写法 | 特点说明 |
|---|---|---|---|
| 行内公式 | `$E = mc^2$`（Markdown 内侧不留空格，外侧留空格） | `\( E = mc^2 \)` | 随正文混排，不换行、不编号 |
| 无编号行间公式 | `$$ ... $$` | `\[ ... \]` | 独立居中；完整 LaTeX 文档中**避免用 `$$...$$`**（间距不规范且不兼容部分宏包），改用 `\[...\]` |
| 自动编号行间公式 | （依赖宏包或 `\tag`） | `\begin{equation} ... \end{equation}` | 独立居中并自动生成右对齐序号，可用 `\label` / `\eqref` 引用 |

#### 1.2 花括号分组与上下标

在 LaTeX 数学模式中，绝大多数命令和上下标符号默认**只作用于紧跟其后的单个字符（或单个命令）**；只要操作对象包含多个字符，就必须用**花括号 `{}`** 将其打包成一个分组：

- **上标 `^` 与下标 `_`**：
  - 写 `x^10` 会得到 $x^10$ （`1` 在上标，`0` 掉回基线），正确写法必须是 `x^{10}` → $x^{10}$ 。
  - 同时有上下标时顺序无关：`a_i^2` 与 `a^2_i` 效果一致，渲染为 $a_ i^2$ 。
  - **多层嵌套**：`e^{x^2}`、`a_{i_1, i_2}`。若要连续对同一变量写双重上标（如 `(x^2)^3` 或 $x^{y^z}$ ），必须加括号，直接写 `x^y^z` 会触发 `Double superscript` 报错。
  - **前置上下标**（如化学同位素、组合数）：使用空分组 `{}` 占位，例如 `{}_n C_k` 或 `amsmath` 的 `\prescript{14}{6}{\mathrm{C}}`。

```latex
% 正确使用分组处理多字符上下标与嵌套
x^{10} + a_{i,j}^{(k)} = e^{-\frac{t^2}{2}}
```

$$
x^{10} + a_{i,j}^{(k)} = e^{-\frac{t^2}{2}}
$$

#### 1.3 分式与根式

- **分式 `\frac{分子}{分母}`**：
  - `\frac` 会随当前处于行内还是行间模式自动调整字号。
  - 需要强制大号（行间尺寸）分式时用 **`\dfrac{a}{b}`**（如行内需要清晰展示，或连分数内层）；需要强制小号分式时用 **`\tfrac{a}{b}`**（如放在指数或系数位）。
  - 嵌套连分数推荐使用 `amsmath` 的 `\cfrac{1}{a + \cfrac{1}{b}}`，字号不会逐层缩小成蚂蚁。
- **根式 `\sqrt[次数]{被开方数}`**：方括号 `[n]` 可省略，默认开平方；如 `\sqrt{x^2 + y^2}`、`\sqrt[3]{a + b}`。

```latex
\frac{a + b}{c + d}, \quad
\sqrt{x^2 + y^2}, \quad
\sqrt[n]{1 + x}, \quad
a_0 + \cfrac{1}{a_1 + \cfrac{1}{a_2}}
```

$$
\frac{a + b}{c + d}, \quad
\sqrt{x^2 + y^2}, \quad
\sqrt[n]{1 + x}, \quad
a_0 + \cfrac{1}{a_1 + \cfrac{1}{a_2}}
$$

#### 1.4 大型算子：求和、连乘、积分与极限

大型算子同样使用 `_` 和 `^` 指定上下限：

| 算子类别 | 常用命令 | 说明 |
|---|---|---|
| 求和与连乘 | `\sum`, `\prod`, `\coprod` | 行间默认上下限在正上方/正下方；行内默认在右侧 |
| 积分 | `\int`, `\iint`, `\iiint`, `\oint` | 积分微元 `dx` 推荐加微间距与正体 `\,\mathrm{d}x` |
| 集合大运算 | `\bigcup`, `\bigcap`, `\bigoplus` | 支持上下标索引族 |
| 极限与最值 | `\lim`, `\limsup`, `\inf`, `\sup`, `\max`, `\min`, `\arg\max` | 必须加反斜杠写成**正体算子**，切勿直接写 `lim`（会被排成斜体 $l \cdot i \cdot m$ ） |

- **手动切换上下限位置**：在行内想把上下限强制摆到正上下方，紧跟算子加 `\limits`（如 `\sum\limits_{i=1}^{n}`）；相反，行间想强制摆到右侧则加 `\nolimits`。
- **常用标准函数名**：`\sin`、`\cos`、`\tan`、`\log`、`\ln`、`\exp`、`\det`、`\gcd`、`\Pr` 均内置为正体；遇到标准库未内置的函数名（如 `ReLU`、`Var`、`softmax`），在单次使用时写 `\operatorname{ReLU}(x)`，在完整 LaTeX 导言区可用 `\DeclareMathOperator{\Var}{Var}` 永久注册。

```latex
\sum_{i=1}^{n} \frac{1}{i^2} = \frac{\pi^2}{6}, \quad
\int_{0}^{+\infty} e^{-x^2} \,\mathrm{d}x = \frac{\sqrt{\pi}}{2}, \quad
\lim_{x \to 0} \frac{\sin x}{x} = 1
```

$$
\sum_{i=1}^{n} \frac{1}{i^2} = \frac{\pi^2}{6}, \quad
\int_{0}^{+\infty} e^{-x^2} \,\mathrm{d}x = \frac{\sqrt{\pi}}{2}, \quad
\lim_{x \to 0} \frac{\sin x}{x} = 1
$$

---

### 2. 常用数学符号与字体

#### 2.1 高频希腊字母速查

首字母小写对应小写希腊字母，首字母大写对应大写希腊字母（与拉丁字母外观完全相同的大写如 $A, B, E$ 无单独命令）。部分字母有工程与物理偏好的变体（`var` 前缀），如 `\varepsilon` （ $\varepsilon$ ）比 `\epsilon` （ $\epsilon$ ）更常用，`\varphi` （ $\varphi$ ）比 `\phi` （ $\phi$ ）更常用。

| 源码 | 渲染 | 源码 | 渲染 | 源码 | 渲染 | 源码 | 渲染 |
|---|---|---|---|---|---|---|---|
| `\alpha` | $\alpha$ | `\beta` | $\beta$ | `\gamma` / `\Gamma` | $\gamma$ / $\Gamma$ | `\delta` / `\Delta` | $\delta$ / $\Delta$ |
| `\epsilon` / `\varepsilon` | $\epsilon$ / $\varepsilon$ | `\zeta` | $\zeta$ | `\eta` | $\eta$ | `\theta` / `\Theta` | $\theta$ / $\Theta$ |
| `\lambda` / `\Lambda` | $\lambda$ / $\Lambda$ | `\mu` | $\mu$ | `\nu` | $\nu$ | `\xi` / `\Xi` | $\xi$ / $\Xi$ |
| `\pi` / `\Pi` | $\pi$ / $\Pi$ | `\rho` | $\rho$ | `\sigma` / `\Sigma` | $\sigma$ / $\Sigma$ | `\tau` | $\tau$ |
| `\phi` / `\varphi` / `\Phi` | $\phi$ / $\varphi$ / $\Phi$ | `\chi` | $\chi$ | `\psi` / `\Psi` | $\psi$ / $\Psi$ | `\omega` / `\Omega` | $\omega$ / $\Omega$ |

#### 2.2 运算、关系、集合、逻辑与箭头符号

| 分类 | 常用命令与渲染效果 |
|---|---|
| **二元运算** | `\pm` ( $\pm$ ), `\mp` ( $\mp$ ), `\times` ( $\times$ ), `\div` ( $\div$ ), `\cdot` ( $\cdot$ ), `\circ` ( $\circ$ ), `\oplus` ( $\oplus$ ), `\otimes` ( $\otimes$ ), `\ast` ( $\ast$ ) |
| **大小与等价关系** | `\le` ( $\le$ ), `\ge` ( $\ge$ ), `\ne` ( $\ne$ ), `\approx` ( $\approx$ ), `\equiv` ( $\equiv$ ), `\sim` ( $\sim$ ), `\simeq` ( $\simeq$ ), `\propto` ( $\propto$ ), `\ll` ( $\ll$ ), `\gg` ( $\gg$ ) |
| **集合运算** | `\in` ( $\in$ ), `\notin` ( $\notin$ ), `\subset` ( $\subset$ ), `\subseteq` ( $\subseteq$ ), `\cup` ( $\cup$ ), `\cap` ( $\cap$ ), `\setminus` ( $\setminus$ ), `\emptyset` ( $\emptyset$ ), `\varnothing` ( $\varnothing$ ) |
| **逻辑与量词** | `\forall` ( $\forall$ ), `\exists` ( $\exists$ ), `\neg` ( $\neg$ ), `\land` ( $\land$ ), `\lor` ( $\lor$ ), `\implies` ( $\implies$ ), `\iff` ( $\iff$ ), `\therefore` ( $\therefore$ ), `\because` ( $\because$ ) |
| **箭头** | `\to` / `\rightarrow` ( $\to$ ), `\leftarrow` ( $\leftarrow$ ), `\leftrightarrow` ( $\leftrightarrow$ ), `\Rightarrow` ( $\Rightarrow$ ), `\Leftarrow` ( $\Leftarrow$ ), `\Leftrightarrow` ( $\Leftrightarrow$ ), `\mapsto` ( $\mapsto$ ) |
| **微积分与其他** | `\infty` ( $\infty$ ), `\partial` ( $\partial$ ), `\nabla` ( $\nabla$ ), `\angle` ( $\angle$ ), `\perp` ( $\perp$ ), `\parallel` ( $\parallel$ ), `\binom{n}{k}` ( $\binom{n}{k}$ ) |

> **否定关系万能前缀**：在几乎任何关系符号前加 `\not` 可画斜杠取反（如 `\not\equiv` → $\not\equiv$ ）；对已有专用命令的优先用专用命令（`\ne`、`\notin`、`\nleq`），视觉更居中。

#### 2.3 数学字体与文本正体规则

数学模式下**所有裸写的英文字母默认都是数学斜体，且会吞掉全部空格**（因此直接写 `max value` 会变成 $maxvalue$ ）。正确区分数学字体是把公式排得像教科书的关键：

| 命令 | 渲染示例 | 典型用途与注意点 |
|---|---|---|
| 默认斜体 | $x, y, f(t)$ | 标量变量、函数名 |
| `\mathrm{...}` | $\mathrm{d}x, \mathrm{m/s}, x_ {\mathrm{max}}$ | 微分算子 `d`、自然常数 $\mathrm{e}$ 、物理单位、**说明性英文下标**（忽略内部空格） |
| `\text{...}` | $\text{当 } x \gt 0 \text{ 时}$ | 在公式里插入**自然语言短语、中文或带空格文本**（依赖 `amsmath`，会按当前上下文自动缩放字号） |
| `\mathbf{...}` | $\mathbf{A}, \mathbf{x}$ | 正体加粗：拉丁字母向量与矩阵（**对希腊字母无效**） |
| `\boldsymbol{...}` / `\bm{...}` | $\boldsymbol{\theta}, \boldsymbol{\Sigma}$ | 斜体加粗：**对希腊字母与符号同样有效**（完整 LaTeX 推荐 `\usepackage{bm}` 后用 `\bm{}`，Markdown 通用 `\boldsymbol{}`） |
| `\mathbb{...}` | $\mathbb{R}, \mathbb{N}, \mathbb{Z}, \mathbb{C}, \mathbb{E}$ | 黑板粗体（需 `amssymb`）：数域集合与数学期望 |
| `\mathcal{...}` | $\mathcal{L}, \mathcal{O}, \mathcal{F}, \mathcal{N}$ | 花体（仅大写）：损失函数、复杂度 $\mathcal{O}(n\log n)$ 、傅里叶变换、正态分布 |
| `\mathfrak{...}` | $\mathfrak{g}, \mathfrak{R}$ | 哥特体（需 `amssymb`）：李代数、实部/虚部 |

```latex
\forall \boldsymbol{\theta} \in \mathbb{R}^d, \quad
\mathcal{L}(\boldsymbol{\theta}) = \frac{1}{n} \sum_{i=1}^{n} (y_i - \mathbf{w}^\top \mathbf{x}_i)^2
\quad \text{（均方误差损失）}
```

$$
\forall \boldsymbol{\theta} \in \mathbb{R}^d, \quad
\mathcal{L}(\boldsymbol{\theta}) = \frac{1}{n} \sum_{i=1}^{n} (y_i - \mathbf{w}^\top \mathbf{x}_i)^2
\quad \text{（均方误差损失）}
$$

#### 2.4 重音修饰、上下括号与省略号

- **单字符 vs 宽范围修饰**：
  - 单字符：`\hat{x}` ( $\hat{x}$ )、`\bar{x}` ( $\bar{x}$ )、`\tilde{x}` ( $\tilde{x}$ )、`\vec{v}` ( $\vec{v}$ )、`\dot{x}` ( $\dot{x}$ )、`\ddot{x}` ( $\ddot{x}$ )。
  - 多字符宽修饰：`\widehat{AB}` ( $\widehat{AB}$ )、`\overline{A \cup B}` ( $\overline{A \cup B}$ )、`\underline{x + y}` ( $\underline{x + y}$ )、`\overrightarrow{AB}` ( $\overrightarrow{AB}$ )。
- **上下花括号标注**：`\underbrace{表达式}_{下方说明}` 与 `\overbrace{表达式}^{上方说明}`，适合给复杂推导的某一项加语义批注。
- **四类省略号**（不要直接敲三个英文句号 `...`）：
  - `\ldots` （ $\ldots$ ，底线省略号，用于逗号分隔序列 $a_ 1, a_ 2, \ldots, a_ n$ ）
  - `\cdots` （ $\cdots$ ，居中省略号，用于运算符之间 $a_ 1 + a_ 2 + \cdots + a_ n$ ）
  - `\vdots`（竖直省略号）与 `\ddots`（主对角线省略号，用于矩阵）
  - 加载 `amsmath` 后也可以直接写 `\dots`，它会根据前后符号智能选择底线还是居中。

```latex
\underbrace{1 + 2 + \cdots + n}_{n\text{ 项求和}} = \frac{n(n+1)}{2}, \quad
\overline{A \cap B} = \overline{A} \cup \overline{B}
```

$$
\underbrace{1 + 2 + \cdots + n}_{n\text{ 项求和}} = \frac{n(n+1)}{2}, \quad
\overline{A \cap B} = \overline{A} \cup \overline{B}
$$

---

### 3. 定界符、矩阵与分段函数

#### 3.1 定界符自动伸缩与手动控高

直接写 `(\frac{a}{b})` 时括号不会变高，渲染为 $(\frac{a}{b})$ ，显得很局促。解决方法有两种：

1. **成对自动伸缩 `\left` 与 `\right`**：
   - 在左右定界符前分别加上 `\left` 和 `\right`，括号会自动包住内部最高内容。
   - **必须成对出现**（但左右形状不必一致，如半开区间 `\left[ 0, \frac{1}{2} \right)`）。
   - 如果只需要**单边大符号**（例如求定积分代值竖线、单边大括号方程组），另一边必须用**虚拟空定界符 `\left.` 或 `\right.`** 配平，否则编译报错！
   - 注意：花括号 `{}` 是 LaTeX 分组符，要输出可见花括号必须写 **`\{`** 与 **`\}`**；绝对值/范数推荐用 `\lvert ... \rvert` 与 `\lVert ... \rVert`（间距比直接敲竖线更规范）。
2. **手动指定四档高度**：当 `\left...\right` 自动撑得过大，或括号需要**跨越多行**（`\left` 和 `\right` 不能跨 `\\` 换行）时，改用手动定高前缀（从小到大）：`\big`、`\Big`、`\bigg`、`\Bigg`（配合 `l`/`r` 表示左右语义，如 `\Bigl( ... \Bigr)`）。

```latex
\left( \frac{1}{1 + x^2} \right), \quad
\left. \frac{\mathrm{d}f}{\mathrm{d}x} \right|_{x=0}, \quad
\left\lVert \mathbf{x} - \mathbf{y} \right\rVert_2, \quad
\Bigl[ \bigl(a + b\bigr) \cdot c \Bigr]
```

$$
\left( \frac{1}{1 + x^2} \right), \quad
\left. \frac{\mathrm{d}f}{\mathrm{d}x} \right|_{x=0}, \quad
\left\lVert \mathbf{x} - \mathbf{y} \right\rVert_2, \quad
\Bigl[ \bigl(a + b\bigr) \cdot c \Bigr]
$$

#### 3.2 矩阵与行列式

`amsmath` 提供了一整套简洁的矩阵环境，内部统一用 **`&` 分隔列**、**`\\` 换行**：

| 环境名 | 外框样式 | 适用场景 |
|---|---|---|
| `matrix` | 无括号 | 配合自定义定界符使用 |
| `pmatrix` | 圆括号 `(...)` | 常规矩阵、列向量 |
| `bmatrix` | 方括号 `[...]` | 线性代数、计算机教材常用矩阵 |
| `Bmatrix` | 花括号 `{...}` | 集合或矩阵簇 |
| `vmatrix` | 单竖线（行列式） | 行列式 $\det(\mathbf{A})$ |
| `Vmatrix` | 双竖线 | 矩阵范数 |
| `smallmatrix` | 紧凑行内小矩阵 | 嵌入正文段落中（外层自加括号） |

- **增广矩阵（带虚线/竖线分隔）**：通用做法是使用底层 `array` 环境指定列对齐与竖线，例如 `\left[\begin{array}{cc|c} ... \end{array}\right]`。

```latex
\mathbf{A} =
\begin{bmatrix}
    a_{11} & a_{12} & \cdots & a_{1n} \\
    a_{21} & a_{22} & \cdots & a_{2n} \\
    \vdots & \vdots & \ddots & \vdots \\
    a_{m1} & a_{m2} & \cdots & a_{mn}
\end{bmatrix}, \quad
\det(\mathbf{B}) =
\begin{vmatrix}
    1 & 2 \\
    3 & 4
\end{vmatrix} = -2
```

$$
\mathbf{A} =
\begin{bmatrix}
    a_{11} & a_{12} & \cdots & a_{1n} \\
    a_{21} & a_{22} & \cdots & a_{2n} \\
    \vdots & \vdots & \ddots & \vdots \\
    a_{m1} & a_{m2} & \cdots & a_{mn}
\end{bmatrix}, \quad
\det(\mathbf{B}) =
\begin{vmatrix}
    1 & 2 \\
    3 & 4
\end{vmatrix} = -2
$$

```latex
% 利用 array 绘制带竖线的增广矩阵
\left[
\begin{array}{cc|c}
    1 & 2 & 5 \\
    3 & 4 & 11
\end{array}
\right]
```

$$
\left[
\begin{array}{cc|c}
    1 & 2 & 5 \\
    3 & 4 & 11
\end{array}
\right]
$$

#### 3.3 分段函数与方程组

使用 `cases` 环境可以一行搞定左侧大括号与内部左对齐：每行写 **`公式表达式 & 条件说明 \\`**（注意在 `cases` 中左侧与右侧默认均为数学模式，写文字条件需包 `\text{...}`）。

```latex
\operatorname{ReLU}(x) =
\begin{cases}
    x, & \text{若 } x > 0, \\
    0, & \text{若 } x \le 0.
\end{cases}
\qquad
\begin{cases}
    2x + y = 5, \\
    x - 3y = -1.
\end{cases}
```

$$
\mathrm{ReLU}(x) =
\begin{cases}
  x, & \text{若 } x \gt 0, \\
  0, & \text{若 } x \le 0.
\end{cases}
$$

$$
\begin{cases}
  2x + y = 5, \\
  x - 3y = -1.
\end{cases}
$$

---

### 4. 多行公式对齐、编号与间距微调

#### 4.1 多行公式环境选型

`amsmath` 提供了多种多行公式环境，切勿再使用已废弃的老式 `eqnarray`（等号两侧间距失衡且容易与编号重叠）：

| 环境 | 是否自启数学模式 | 编号方式 | 典型用途 |
|---|---|---|---|
| `align` / `align*` | **是**（顶级环境） | 每行独立编号（带 `*` 全不编号） | **最常用**：多行等式推导，用 `&` 对齐等号 |
| `aligned` | **否**（嵌入 `equation` 或 `$$...$$`） | 整体共用一个居中编号（或无编号） | **Markdown 与单编号多行推导首选** |
| `split` | **否**（嵌入 `equation`） | 整体居中一个编号 | 单个过长公式拆行并按 `&` 对齐 |
| `gather` / `gather*` | **是** | 每行独立居中、独立编号 | 多条不需要对齐的独立公式 |
| `multline` / `multline*` | **是** | 整体一个编号 | 单条极长公式：首行左对齐、末行右对齐、中间居中 |

**`&` 对齐点书写细节**：把 `&` 写在**关系符号之前**（如 `&= `、`&\le `），这样关系符号左侧的二元运算符间距才不会被破坏（不要写成 `=& `）。

```latex
% 在 Markdown（KaTeX/MathJax）或 LaTeX 的 equation 内部使用 aligned：
\begin{aligned}
    (a + b)^3 &= (a + b)(a + b)^2 \\
              &= (a + b)(a^2 + 2ab + b^2) \\
              &= a^3 + 3a^2b + 3ab^2 + b^3
\end{aligned}
```

$$
\begin{aligned}
    (a + b)^3 &= (a + b)(a + b)^2 \\
              &= (a + b)(a^2 + 2ab + b^2) \\
              &= a^3 + 3a^2b + 3ab^2 + b^3
\end{aligned}
$$

#### 4.2 编号控制与交叉引用

在完整 LaTeX 文档中控制公式编号：

- **整体取消编号**：使用带星号环境，如 `equation*`、`align*`、`gather*`。
- **取消某一行编号**：在 `align` 中不需要编号的那一行末尾（`\\` 之前）写 **`\notag`**（等价于 `\nonumber`）。
- **自定义编号标签**：用 `\tag{*}` 或 `\tag{1a}` 覆盖自动编号（同样适用于 Markdown 的 `$$...$$`）。
- **正文引用**：给公式加 `\label{eq:bayes}`，正文用 `amsmath` 的 **`\eqref{eq:bayes}`** 自动生成带圆括号的引用，如 `(1)`。

```latex
% 完整 LaTeX 文档中的带编号多行推导（仅对最后一行编号）
\begin{align}
    P(A \mid B) &= \frac{P(A \cap B)}{P(B)} \notag \\
                &= \frac{P(B \mid A)\,P(A)}{P(B)}. \label{eq:bayes}
\end{align}
% 正文中写：由式~\eqref{eq:bayes} 可知……
```

#### 4.3 数学模式常用间距微调

数学模式会自动忽略普通空格，需要微调排版呼吸感时使用显式间距命令：

| 命令 | 宽度 | 典型用途 |
|---|---|---|
| `\!` | $-\frac{3}{18}\text{em}$ （负微间距） | 拉近过宽的字符对（如双重积分、斜体后接上标） |
| `\,` | $+\frac{3}{18}\text{em}$ （细间距） | 积分微元前 `\int f(x)\,\mathrm{d}x`、多变量乘法微隔 |
| `\:` | $+\frac{4}{18}\text{em}$ （中等间距） | 中等微调 |
| `\;` | $+\frac{5}{18}\text{em}$ （粗间距） | 关系符附近微调 |
| `\quad` / `\qquad` | $1\text{em}$ / $2\text{em}$ | 同行并列两条公式之间、公式与条件说明之间 |

#### 4.4 Markdown（MathJax / KaTeX）与标准 LaTeX 的常见差异

1. **顶级数学环境**：在标准 LaTeX 中 `\begin{align}...\end{align}` 直接写在正文里，不能再套 `$$...$$`；而在多数 Markdown 渲染器（尤其是 KaTeX）中，必须把 `\begin{aligned}...\end{aligned}` 放在 `$$...$$` 内部。
2. **自定义宏包命令**：标准 LaTeX 通过 `\usepackage{bm}` 使用 `\bm{x}`、通过 `physics` 宏包用 `\dv{y}{x}`；Markdown 渲染器一般未加载这些第三方宏包，写跨平台笔记时优先使用通用核心命令（如 `\boldsymbol{x}`、`\frac{\mathrm{d}y}{\mathrm{d}x}`）。
3. **行间环境内换行**：某些旧 Markdown 解析器会把双反斜杠 `\\` 误转义成单反斜杠 `\`，若遇到矩阵或 `aligned` 不换行，可检查渲染器版本或使用标准 `$$` 独占行写法。
4. **GitHub 与 VS Code 双端行内公式兼容规范**：
   - GitHub 的 `$...$` 解析对边界较严，**外侧务必留普通英文空格、内侧绝不留空格**（例如写 `（ $\varepsilon$ ）` 而不是 `（$\varepsilon$）`）；
   - 同一行内公式含多个 `_` 或 `_{` 时，在 `_` 后加一个空格（如 `$a_ 1, a_ 2, \ldots, a_ n$`、`$x_ {\mathrm{max}}$`）可绕开 GitHub 的 Markdown 斜体误判，且在 VS Code（KaTeX）中同样正常渲染（切勿用 `\_` 替代，KaTeX 会将其渲染为字面下划线）；
   - 在 GitHub 的 `$...$` 或 `$$...$$` 中，裸写的 `<` / `>`（尤其与 `&` 同行出现在 `cases` 环境中时）容易与 HTML 解析冲突，Markdown 预览中建议改用 `\lt` / `\gt`（MathJax 与 KaTeX 均原生支持）；
   - GitHub 虽然还支持防冲突的 `` $`...`$ `` 与 ```` ```math ```` 语法，但 VS Code 内置预览暂不原生支持，需要双端阅读的笔记应坚持标准 `$...$` 与独占行 `$$...$$`。

---

## 第二部分：文档排版

> LaTeX 并非 Word 式的“所见即所得（WYSIWYG）”软件，而是**“所想即所得（内容与样式分离）”**的排版系统：作者只需通过语义化命令声明“这里是标题/章节/图表/公式/参考文献”，具体分页、断行、编号与目录全部交给排版引擎按出版级美学规则自动计算完成。

### 5. 编译工具链与文档骨架

#### 5.1 TeX 发行版与编译引擎选型

编写 LaTeX 文档通常有两种方式：本地安装完整发行版 **TeX Live**（跨平台首选，搭配 VS Code + LaTeX Workshop 插件），或直接使用云端协作平台 **Overleaf**。

现代 TeX Live 包含三大主流编译引擎，选对引擎能省去大量中文字体配置烦恼：

| 引擎 | 字符编码与字体支持 | 核心特点与推荐场景 |
|---|---|---|
| `pdflatex` | 传统 8 位字体（不原生支持系统 TTF/OTF 中文字体） | 速度快，部分国外纯英文期刊投稿系统默认引擎 |
| **`xelatex`** | **原生 UTF-8 + 直接调用系统字体** | **中文与中英混排文档首选**，与 `ctex` 宏包无缝配合 |
| `lualatex` | 原生 UTF-8 + 系统字体 + 内嵌 Lua 脚本引擎 | TeX 社区长期演进方向，适合超复杂脚本化排版 |

**`latexmk` 一键自动编译**：LaTeX 的目录、交叉引用与参考文献往往需要编译多遍才能收敛，手工反复执行命令既枯燥又容易漏步骤。使用 `latexmk` 可自动判断依赖并执行正确次数：

```bash
# 使用 XeLaTeX 编译并自动处理目录、引用与参考文献
latexmk -xelatex -interaction=nonstopmode main.tex

# 清理编译生成的中间辅助文件（.aux/.log/.toc/.bbl 等），保留 PDF
latexmk -c
```

#### 5.2 最小文档骨架：导言区与正文区

每个 `.tex` 源文件严格划分为两部分：

1. **导言区（Preamble）**：位于 `\documentclass{...}` 到 `\begin{document}` 之间，负责指定文档类型、加载宏包（`\usepackage`）、配置页边距/字体、定义全局元数据与自定义宏。**导言区不能出现直接输出的正文文字**。
2. **正文区（Body）**：位于 `\begin{document}` 与 `\end{document}` 之间，承载文档全部可见内容。

**常见文档类（Document Class）选型：**

| 文档类 | 适用场景 | 中文直接替换类（`ctex`） |
|---|---|---|
| `article` | 论文、实验报告、技术笔记（无 `\chapter`） | **`ctexart`** |
| `report` | 较长报告、学位论文（支持 `\chapter`） | **`ctexrep`** |
| `book` | 书籍、专著（双面奇偶页装订版式） | **`ctexbook`** |
| `beamer` | 学术答辩与课程演示幻灯片（PPT 替代） | `beamer` + `\usepackage{ctex}` |

```latex
% !TEX program = xelatex
\documentclass[a4paper, 12pt]{ctexart} % 中文文章类，自动配好中文字体与中文标题习惯

% ===== 导言区 =====
\usepackage{amsmath, amssymb}          % 数学公式核心宏包
\usepackage{geometry}                  % 页面边距控制
\geometry{margin=2.5cm}

\title{LaTeX 中文排版最小示例}
\author{作者姓名}
\date{\today}

% ===== 正文区 =====
\begin{document}
\maketitle

\section{引言}
这是使用 \texttt{ctexart} 与 \XeLaTeX{} 编译的中文文档。
行内公式示例：$a^2 + b^2 = c^2$。

\end{document}
```

#### 5.3 命令语法、环境语法与注释

LaTeX 的全部语法可以抽象为三种基本形态：

- **命令（Command）**：`\命令名[可选参数]{必选参数}`。例如 `\includegraphics[width=0.8\textwidth]{fig1.pdf}`。注意：无参数命令紧跟英文单词时，命令后的空格会被吃掉，可加空分组 `{}` 阻断（如 `\LaTeX{} is great`）。
- **环境（Environment）**：`\begin{环境名}[可选参数]{必选参数} ... \end{环境名}`，用于界定具有特定排版语义的区域（如 `itemize`、`figure`、`equation`）。
- **注释**：`%` 之后直到本行末尾的所有内容（**包括行尾换行符**）都会被编译器忽略。

#### 5.4 十个保留特殊字符的转义

以下 10 个字符在 LaTeX 中具有特殊语法含义，在正文中需要输出字符本身时必须按表转义：

| 字符 | 特殊语法含义 | 正文输出写法 |
|---|---|---|
| `#` `$` `%` `&` `_` `{` `}` | 宏参数 / 数学模式 / 注释 / 对齐 / 下标 / 分组 | `\#` `\$` `\%` `\&` `\_` `\{` `\}` |
| `~` | 不可断开空格（Tie） | `\textasciitilde{}` |
| `^` | 上标 | `\textasciicircum{}` |
| `\` | 命令起始符（注意 `\\` 是换行，不是反斜杠！） | `\textbackslash{}` |

---

### 6. 章节结构、正文排版与页面版式

#### 6.1 章节层级与自动目录

LaTeX 按文档类提供自顶向下的层级命令，自动负责编号与目录收录：

- `book`/`report` 层级：`\part` → `\chapter` → `\section` → `\subsection` → `\subsubsection` → `\paragraph`
- `article`/`ctexart` 层级：**没有 `\chapter`**，最高从 `\section` 开始。
- **星号无编号节**：`\section*{致谢}` 不生成编号，默认也不加入目录；若既想无编号又想出现在目录中，紧接着补一行 `\addcontentsline{toc}{section}{致谢}`。
- **自动生成目录**：在正文想要插入目录的位置放一句 `\tableofcontents`（编译两遍即可生成完整页码）。

#### 6.2 段落、换行、空格与引号规则

- **分段**：源码中**空一行**（连续两个回车）即开启新段落并自动首行缩进（`ctex` 默认中文首行缩进两汉字，且首段也缩进）。单个回车仅视作普通空格（中文之间则忽略换行）。
- **慎用 `\\` 分段**：`\\` 仅用于表格、多行公式或诗歌等强制断行场景，用 `\\` 代替空行分段会破坏段落首行缩进与行距。
- **不可断开空格 `~`**：放在数字与单位、或“图”与编号之间（如 `图~\ref{fig:arch}`、`10~ms`），防止排版引擎在行末把“图”和“1”拆到两行。
- **英文引号规范**：LaTeX 中**不要用直引号 `"`**，而应使用反引号作左引号、单引号作右引号：双引号写 ``` ``hello'' ```，单引号写 `` `hi' ``（中文弯引号“”在 XeLaTeX 下直接输入即可）。
- **短横线区分**：`-` 连字符（`x-ray`）、`--` 数字范围（`10--20`）、`---` 英文破折号。

#### 6.3 字体样式、字号与三大列表

**常用字体命令（优先使用带参命令而非老式开关）：**

- 粗体：`\textbf{粗体}`（中文下对应黑体/加粗）
- 强调：`\emph{强调}`（英文下通常切为斜体，中文 `ctex` 下常映射为楷体）
- 等宽打字机字体：`\texttt{main.cpp}`（适合行内代码与路径）
- 字号相对开关（局部生效需用 `{}` 括起）：`\tiny` < `\scriptsize` < `\footnotesize` < `\small` < `\normalsize` < `\large` < `\Large` < `\LARGE` < `\huge` < `\Huge`

**三大列表环境**（搭配 `\usepackage{enumitem}` 可轻松定制标号样式与紧凑行距）：

```latex
% 导言区加载：\usepackage{enumitem}

% 1. 无序列表
\begin{itemize}[nosep] % nosep 取消多余条目间距
    \item 架构清晰，内容与格式彻底分离；
    \item 数学公式与交叉引用能力极强。
\end{itemize}

% 2. 有序列表（自定义标号为 (1), (2)...）
\begin{enumerate}[label=(\arabic*)]
    \item 编写 \texttt{.tex} 源码；
    \item 运行 \texttt{latexmk -xelatex main.tex}。
\end{enumerate}

% 3. 描述列表
\begin{description}
    \item[XeLaTeX] 原生支持 UTF-8 与系统字体，中文排版主力。
    \item[BibLaTeX] 现代参考文献管理引擎。
\end{description}
```

#### 6.4 页面版式控制（`geometry` 与 `fancyhdr`）

学术论文和毕设模板常对页边距、行距和页眉页脚有精确要求：

- **`geometry`**：一键设置纸张大小与上下左右页边距。
- **`setspace`**：使用 `\onehalfspacing`（1.5 倍行距）或 `\setstretch{1.25}` 调节行距（不影响脚注与表格内部紧凑度）。
- **`fancyhdr`**：自定义页眉与页脚的左（`L`）、中（`C`）、右（`R`）内容。

```latex
\usepackage{geometry}
\geometry{a4paper, top=2.5cm, bottom=2.5cm, left=3cm, right=2.5cm}

\usepackage{fancyhdr}
\pagestyle{fancy}
\fancyhf{}                             % 清空默认页眉页脚
\fancyhead[L]{\small 课程实验报告}       % 左页眉
\fancyhead[R]{\small \leftmark}        % 右页眉显示当前章节名
\fancyfoot[C]{\thepage}                % 居中页码
```

---

### 7. 浮动体：图片与表格排版

#### 7.1 浮动体机制与位置参数

图片与表格往往占据较大垂直高度，如果硬塞在代码出现的正下方，页面底部经常会留下难看的大片空白。LaTeX 因此引入**浮动体（Float：`figure` 与 `table`）**机制——允许引擎把图表智能移动到最美观的位置，并自动统一编号。

**位置偏好参数 `[htbp]`**（可按偏好顺序组合，如 `[htbp]` 或 `[!htb]`）：

- `h`（here）：尽量放在当前代码位置附近；
- `t`（top）：当前页或下一页顶部；
- `b`（bottom）：页面底部；
- `p`（page）：单独汇总到专门的浮动体页；
- `!`：放宽 LaTeX 内置美学限制；若实在需要绝对固定在当前位置不浮动，可加载 `\usepackage{float}` 后使用大写 `[H]`（仅在确有必要时使用，过度使用易导致页底大片留白）。

> **核心规范**：`\label{...}` **必须写在 `\caption{...}` 之后**！因为 `\caption` 才会递增图表计数器，写在前面会导致引用编号错指为当前章节号。另外按学术惯例，**图题（`\caption`）在图下方，表题（`\caption`）在表上方**。

#### 7.2 插图与多图并排（`graphicx`、`subcaption`）

- 导言区加载 `\usepackage{graphicx}`，可用 `\graphicspath{{figures/}}` 指定图片根目录，正文插图就不必重复写文件夹前缀。
- **图片格式选型**：框图、曲线图、实验绘图**强烈优先导出为矢量 PDF**（无限放大不模糊）；照片或截图使用 PNG/JPG。
- **宽度设置**：用相对版心宽度的比例 `width=0.8\linewidth` 或 `width=0.75\textwidth`，切忌写死像素或绝对厘米数，更换双栏/单栏模板时无需返工。

```latex
% 导言区：\usepackage{graphicx}  \usepackage{subcaption}

\begin{figure}[htbp]
    \centering
    \begin{subfigure}[b]{0.45\linewidth}
        \centering
        \includegraphics[width=\linewidth]{figures/train_loss.pdf}
        \caption{训练损失曲线}
        \label{fig:loss}
    \end{subfigure}
    \hfill % 两个子图之间自动弹性撑开间距
    \begin{subfigure}[b]{0.45\linewidth}
        \centering
        \includegraphics[width=\linewidth]{figures/val_acc.pdf}
        \caption{验证集准确率}
        \label{fig:acc}
    \end{subfigure}
    \caption{模型训练过程收敛情况对比}
    \label{fig:training}
\end{figure}
```

#### 7.3 表格与学术三线表（`booktabs`、`multirow`）

表格由外层的浮动体 `table`（负责浮动、标题与编号）和内层的 `tabular`（负责行列网格布局）嵌套构成。

- **列对齐格式**：`l`（左对齐）、`c`（居中）、`r`（右对齐）、`p{3.5cm}`（固定宽度且**支持自动折行**的段落列）。
- **学术三线表规范（`booktabs`）**：学术期刊与学位论文**严禁使用竖线和密集横线**，而是通过 `\usepackage{booktabs}` 提供的三条粗细有致的横线排版：
  - `\toprule`：顶粗线
  - `\midrule`：表头与正文分隔细线（局部跨列横线用 `\cmidrule(lr){2-3}`）
  - `\bottomrule`：底粗线
- **合并单元格**：跨列用内置命令 `\multicolumn{跨列数}{对齐}{内容}`；跨行需加载 `\usepackage{multirow}` 后用 `\multirow{跨行数}{*}{内容}`。

```latex
% 导言区：\usepackage{booktabs}  \usepackage{multirow}

\begin{table}[htbp]
    \centering
    \caption{不同算法在基准测试上的性能对比}
    \label{tab:perf}
    \begin{tabular}{llrr}
        \toprule
        \multirow{2}{*}{类别} & \multirow{2}{*}{方法} & \multicolumn{2}{c}{评测指标} \\
        \cmidrule(lr){3-4}
                              &                      & 准确率 (\%) & 耗时 (ms) \\
        \midrule
        基线方法 & Baseline-A & 84.2 & 12.5 \\
        \multirow{2}{*}{本文方法} & Ours-Base  & 91.6 & 14.1 \\
                                  & Ours-Large & \textbf{94.3} & 18.8 \\
        \bottomrule
    \end{tabular}
\end{table}
```

---

### 8. 交叉引用、参考文献与超链接

#### 8.1 标签与交叉引用

LaTeX 的最大生产力优势之一是**全自动动态编号**——无论你在前面增删了多少章节、图表或公式，所有正文引用编号都会自动同步更新，永不出现“见图 3”实际指向“图 4”的尴尬。

- **标签命名约定**：用前缀区分对象类型，方便阅读和自动补全：
  - `sec:` 章节、`fig:` 图片、`tab:` 表格、`eq:` 公式、`alg:` 算法、`lst:` 代码。
- **引用命令**：
  - `\ref{标签}`：输出纯编号（如 `2.1`）。
  - `\eqref{eq:...}`：输出带括号的公式编号（如 `(3)`）。
  - `\pageref{标签}`：输出该标签所在页码。

#### 8.2 超链接与 PDF 书签（`hyperref`）

加载 `\usepackage{hyperref}` 后，目录条目、交叉引用、文献引用与 URL（`\url{https://...}`、`\href{URL}{文字}`）都会变成可点击的 PDF 超链接，并自动生成 PDF 左侧导航书签树。

**关键加载顺序与样式设置**：

- `hyperref` 几乎总是放在导言区**最后加载**（仅有 `cleveref` 等极少数宏包要求放在 `hyperref` 之后），避免与其他宏包重定义内部命令冲突。
- 默认 `hyperref` 会在链接四周画难看的红绿方框，务必加 `colorlinks=true` 改为文字着色（或 `hidelinks` 印刷版隐藏颜色）。

```latex
\usepackage[
    colorlinks=true,
    linkcolor=blue,   % 文内目录与交叉引用颜色
    citecolor=teal,   % 文献引用颜色
    urlcolor=magenta  % 外部网址颜色
]{hyperref}
```

#### 8.3 参考文献管理（BibTeX / BibLaTeX）

学术写作切勿手工维护参考文献列表，应将文献元数据统一保存在 `.bib` 数据库文件中（可从 Google Scholar、DBLP、知网或 Zotero 一键导出 BibTeX 条目）。

**`.bib` 条目示例（保存为 `refs.bib`）：**

```bibtex
@article{vaswani2017attention,
  author  = {Vaswani, Ashish and Shazeer, Noam and Parmar, Niki and others},
  title   = {Attention Is All You Need},
  journal = {Advances in Neural Information Processing Systems},
  volume  = {30},
  year    = {2017}
}

@book{knuth1984texbook,
  author    = {Knuth, Donald E.},
  title     = {The {\TeX}book},
  publisher = {Addison-Wesley},
  year      = {1984}
}
```

**正文中引用与打印文献表（传统 BibTeX 写法，期刊模板最常见）：**

```latex
% 导言区可配：\usepackage[numbers, sort&compress]{natbib}

研究表明 Transformer 架构在序列建模中表现优异~\cite{vaswani2017attention}，
相关排版规范可参考经典著作~\cite{knuth1984texbook}。

% 文末生成参考文献列表（国标常用 gbt7714 样式，英文常用 plain / IEEEtran）
\bibliographystyle{plain}
\bibliography{refs}
```

> **为什么带参考文献需要多轮编译？** 第一遍 `xelatex` 把正文中的 `\cite{key}` 写入 `.aux`；接着 `bibtex` 读 `.aux` 并从 `.bib` 提取格式化条目写入 `.bbl`；第二遍 `xelatex` 把 `.bbl` 拼进文档并生成编号；第三遍 `xelatex` 把最终稳定编号回填进正文的 `[1]` 引用处。**直接用 `latexmk -xelatex` 会自动跑完整个流程**。

---

### 9. 代码清单、算法伪代码与宏封装

#### 9.1 插入源代码（`listings` vs `minted`）

| 宏包 | 工作原理 | 优缺点与选型建议 |
|---|---|---|
| **`listings`** | 纯 LaTeX 词法解析，**零外部依赖** | 任何本地环境与投稿系统开箱即用；默认颜值朴素但通过 `\lstset` 配色后很整洁 |
| **`minted`** | 调用外部 Python `Pygments` 引擎高亮 | 高亮颜值极高、支持语言极全；但需要安装 Python + Pygments 且编译必须加 `-shell-escape` |

```latex
% 导言区配置 listings（零外部依赖通用方案）
\usepackage{xcolor}
\usepackage{listings}

\lstset{
    basicstyle=\ttfamily\small,
    keywordstyle=\color{blue}\bfseries,
    commentstyle=\color{gray}\itshape,
    stringstyle=\color{teal},
    numbers=left,
    numberstyle=\tiny\color{gray},
    frame=single,
    breaklines=true,
    columns=flexible
}

% 正文中嵌入代码块（也可用 \lstinputlisting[language=C]{main.c} 直接引入外部文件）
\begin{lstlisting}[language=C, caption={快速幂示例}, label={lst:qpow}]
long long qpow(long long a, long long b, long long mod) {
    long long res = 1;
    while (b > 0) {
        if (b & 1) res = res * a % mod;
        a = a * a % mod;
        b >>= 1;
    }
    return res;
}
\end{lstlisting}
```

#### 9.2 学术算法伪代码（`algorithm` + `algpseudocode`）

计算机类论文常用 `algorithm`（提供算法浮动体与三线框风格）搭配 `algpseudocode`（来自 `algorithmicx` 宏包）编写语义清晰的伪代码：

```latex
% 导言区：
\usepackage{algorithm}
\usepackage{algpseudocode}
\renewcommand{\algorithmicrequire}{\textbf{输入：}}
\renewcommand{\algorithmicensure}{\textbf{输出：}}

% 正文：
\begin{algorithm}[htbp]
    \caption{有序数组二分查找}
    \label{alg:bsearch}
    \begin{algorithmic}[1] % [1] 表示每行显示行号
        \Require 升序数组 $A[0 \dots n-1]$，目标值 $x$
        \Ensure 目标下标，未找到返回 $-1$
        \State $l \gets 0,\; r \gets n - 1$
        \While{$l \le r$}
            \State $mid \gets \lfloor (l + r) / 2 \rfloor$
            \If{$A[mid] = x$}
                \State \Return $mid$
            \ElsIf{$A[mid] < x$}
                \State $l \gets mid + 1$
            \Else
                \State $r \gets mid - 1$
            \EndIf
        \EndWhile
        \State \Return $-1$
    \end{algorithmic}
\end{algorithm}
```

#### 9.3 自定义宏与多文件模块化组织

- **自定义命令 `\newcommand{\新命令}[参数个数][默认值]{展开内容}`**：把高频出现的复杂符号（如微分算子、期望、向量记号）封装成语义宏——不仅少打字，日后导师要求把向量从加粗改为箭头时，只需改导言区一行定义即可全局生效！覆盖已有命令用 `\renewcommand`。
- **多文件拆分（写毕业论文/长书必备）**：
  - **`\input{chapters/intro}`**：原样原地插入文件内容（类似 C 的 `#include`），不自动分页，且支持嵌套调用。
  - **`\include{chapters/ch1}`**：在插入前后自动执行 `\clearpage` 强制换页，不能嵌套，但支持在导言区用 `\includeonly{chapters/ch2}` **只编译当前正在修改的章节**（其余章节仍保持正确页码与引用），大幅提速编译。

```latex
% 导言区定义高频语义宏
\newcommand{\dd}{\,\mathrm{d}}                       % 无参宏：微分算子
\newcommand{\vect}[1]{\boldsymbol{#1}}               % 单参宏：加粗向量
\newcommand{\norm}[2][2]{\left\lVert #2 \right\rVert_{#1}} % 带默认参数 2 的范数

% 正文中使用：
% $\int_0^1 f(x)\dd x, \quad \norm{\vect{x}}, \quad \norm[\infty]{\vect{x}}$
```

---

### 10. 高频宏包地图与编译排错速查

#### 10.1 常用宏包选型地图

| 宏包 | 核心职责 | 备注 |
|---|---|---|
| `ctex` / `ctexart` | 中文文档类与中文字体/习惯适配 | XeLaTeX 中文排版基石 |
| `amsmath` / `amssymb` / `bm` | 高级数学环境、扩展符号、斜体加粗 | 写公式必装三件套 |
| `geometry` | 页边距与纸张版心设置 | 替代手动调 `\textwidth` |
| `graphicx` / `subcaption` | 插图与多子图并排 | `subcaption` 替代过时的 `subfigure`/`subfig` |
| `booktabs` / `multirow` / `tabularx` | 学术三线表、跨行合并、自适应列宽表 | 论文表格主力 |
| `enumitem` | 精细控制列表缩进、行距与标号 | 比默认列表灵活得多 |
| `fancyhdr` | 自定义页眉与页脚 | 课程报告与学位论文常用 |
| `hyperref` / `cleveref` | 超链接、PDF 书签与智能前缀引用 | `hyperref` 放导言区末尾，`cleveref` 在其后 |
| `xcolor` / `tikz` | 颜色定义与矢量编程绘图 | `tikz` 可直接在文档中画高精度结构图/曲线 |
| `listings` / `algorithm` + `algpseudocode` | 源码高亮与算法伪代码 | 计算机论文标配 |

#### 10.2 常见编译报错与排错速查

| 报错 / 异常现象 | 典型根因 | 排查与解决方法 |
|---|---|---|
| `Undefined control sequence` | 命令拼写错误，或忘记在导言区加载对应宏包（如没加 `amssymb` 却用了 `\mathbb`） | 核对命令拼写，检查对应宏包是否已 `\usepackage` |
| `Missing $ inserted` | 在普通正文里直接写了数学专属符号（最常见是文件名/变量名中的裸下划线 `_`） | 文本下划线转义为 `\_` 或用 `\texttt{}`/`\verb+...+`；数学表达式用 `$...$` 包裹 |
| `Missing } inserted` / `Extra }` | 花括号 `{}`、`\left`/`\right` 或 `\begin`/`\end` 未配对闭合 | 借助编辑器括号高亮从报错行向上回溯检查分组 |
| `Overfull \hbox (xx pt too wide)` | 某行公式、超长 URL 或宽表格超出右边界溢出 | URL 用 `\url{}` 允许断行；长公式改用 `align`/`split` 拆行；宽表格用 `tabularx` 或 `\resizebox{\linewidth}{!}{...}` |
| 正文引用显示 **`[?]`** 或 **`??`** | 尚未完成多轮编译、`\label` 拼错，或 `\label` 错写在了 `\caption` 之前 | 用 `latexmk -xelatex` 跑完整编译；确认 `\label` 紧跟在 `\caption` 之后且与 `\ref`/`\cite` 键名一致 |
| 中文编译报乱码或直接消失 | 用 `pdflatex` 编译了中文文件，或未加载 `ctex` / 缺少对应系统字体 | 改用 **`xelatex`** 引擎 + `ctexart` 文档类，并确保源文件为 UTF-8 编码 |
| `File 'xxx.sty' not found` | TeX 发行版缺少对应宏包（常见于精简版安装） | 使用 `tlmgr install <宏包名>` 安装，或直接安装完整版 TeX Live |
