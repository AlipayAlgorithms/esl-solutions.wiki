## 本规范适用场景

这儿描述的Markdown规范，适用于3种场景：

1. 项目的[README.md](../blob/master/README.md)及其它纳入版本管理的以`.md`为后缀的文件。
1. 项目Wiki，即[Home](Home)及其它子Wiki页面均遵循本规范。
1. 更重要的是，解答本身的Markdown源代码要遵循本规范。

## Markdown语法

Markdown的通用介绍参见：

1. [GitHub Flavored Markdown](https://help.github.com/articles/github-flavored-markdown/)
1. [Markdown Basics](https://help.github.com/articles/markdown-basics/)
1. [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

## Markdown规范

Markdown语法中只有一种撰写方式的，直接参考语法说明。但Markdown有些功能可以有多种撰写方法，对于这些功能我们需要作统一规定：

1. Headers使用不带后缀的Atx-style，而不使用underline-ish style。

  ```md
  <!--- Correct -->
  # H1
  ## H2

  <!--- Wrong -->
  # H1 #
  ## H2 ##

  <!--- Wrong -->
  Alt-H1
  ======
  Alt-H2
  ------
  ```
1. Horizontal rule使用3个连续的hyphen即`---`。

  ```md
  <!--- Correct -->
  ---

  <!--- Wrong -->
  ***
  ___
  ```
1. Strong emphasis (bold)使用`**`，Emphasis (italics)使用`_`。

  ```md
  <!--- Correct -->
  **Strong emphasis, aka bold**
  _Emphasis, aka italics_
  Combined emphasis with **asterisks and _underscores_**.
  ~~Scratch this.~~

  <!--- Wrong -->
  __Strong emphasis, aka bold__
  *Emphasis, aka italics*
  ```
1. 文本不要自己断行，而是依赖于编辑器（GitHub Wiki及IPython Notebook）的line wrap功能。

  ```md
  <!--- Correct -->
  GitHub uses "GitHub Flavored Markdown," or GFM, across the site--in issues, comments, and pull requests. It differs from standard Markdown (SM) in a few significant ways, and adds some additional functionality.

  <!--- Wrong -->
  GitHub uses "GitHub Flavored Markdown," or GFM, across the site--in issues,
  comments, and pull requests. It differs from standard Markdown (SM) in a few
  significant ways, and adds some additional functionality.
  ```
1. Ordered lists使用数字`1`，而不要自行使用别的数字（`2`到`9`）。

  ```md
  <!--- Correct -->
  1. item a
  1. item b

  <!--- Wrong -->
  1. item a
  2. item b
  ```

1. Unordered lists使用`-`，而不使用`*`和`+`。

  ```md
  <!--- Correct -->
  - item a
  - item b

  <!--- Wrong -->
  * item a
  + item b
  ```
1. Table不要手工对齐单元格，那样会给维护带来不必要的困难。注意，Table不是Markdown原生的，但GitHub Wiki及IPython Notebook都支持。

  ```md
  <!--- Correct -->
  Markdown | Less | Pretty
  --- | --- | ---
  *Still* | `renders` | **nicely**
  1 | 2 | 3

  <!--- Wrong -->
  Markdown | Less      | Pretty
  -------- | --------- | ----------
  *Still*  | `renders` | **nicely**
  1        | 2         | 3
  ```
