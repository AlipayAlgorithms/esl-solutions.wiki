注意，此处commit message是针对**创作小组**之外的开发者制定的。对于**创作小组**成员，代码的push需要经过code review流程，因此他们需要在commit message的最后附上review request的URL。

## Commit message内容

Commit message使用英文，内容包括：

1. 一句话描述（summary），以句点结尾。Summary需要包含如下内容：
  1. 表明是读书笔记还是习题解答；
  1. 代码头部信息（参见[习题解答内容](习题解答内容)）中的Content；
  1. 如果是对以往笔记的修改，则添加enhancement字样。
1. 如果包括对之前解答和笔记的修改，在Details段里描述修改细节。

## 题目首次解答commit message规范

一个题目首次解答的commit message格式如下：

```
ex 2.1: by-matrix.

Details:

1. Details of the solution.
2. If you changed solutions to other exercises or other notes, describe it here.
```

## 答案修改commit message规范

对已有答案进行修改的commit message格式如下：

```
ex 2.1 enhancement: new-method-xxx.

Details:

1. The new method is based on ...
2. Matrix operation is adopted instead of group of equations.
```

## 读书笔记commit message规范

为了方便安排顺序和方便检索，读书笔记的commit message的summary为包含如下元素的ID：

1. 章；
1. 页；
1. 行、图号、表号、公式号；
1. 关键描述。

下面的示例是指对第2章、从第30页倒数第3行到第31页第3行的正文的笔记：

```
note [ch:2] [(p:30:-3)-(p:31:3)] bias-understanding.

Details:

...
```

对图的笔记的summary可以如下：

```
note [ch:4] [p:112] [fig:4.7] blue-dots.
```

对表的笔记的summary可以如下：

```
note [ch:3] [p:50] [tab:3.2] z-score.
```

对公式的笔记的summary可以如下：

```
note [ch:4] [p:119] [eq:4.18] [p:120] [eq:4.19] likelihood.
```

## 读书笔记修改commit message规范

对已有读书笔记进行修改的commit message需要包含原笔记的ID和enhancement字样，格式如下：

```
note enhancement [ch:2] [(p:30:-3)-(p:31:3)] bias-understanding.

Details:

...
```
