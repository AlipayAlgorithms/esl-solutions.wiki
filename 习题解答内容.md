本项目虽然叫esl-solutions，但内容包括读书笔记及习题解答2种类型。

## 头部信息

不管是读书笔记还是习题解答，都需要提供一个固定的头部，内容包括作者、日期、参考文献等。格式如下：

注意，作者要使用GitHub登录名，而且提供GitHub链接。

```md
---
Item | Description 
--- | ---
<!-- 这儿放读书笔记ID或习题号，以及极简描述，参见下面的几小节 -->
Authors | [PengjuYan](https://github.com/PengjuYan)
Date | 2015/7/10
Reference | [Bias–variance tradeoff](https://en.wikipedia.org/wiki/Bias%E2%80%93variance_tradeoff)
```

## 读书笔记头部信息

我们对正文的任何有价值的笔记都可以记录在代码中。被讨论的内容可以是正文、图、表格、公式。

### 对正文的笔记

```md
---
Item | Description 
--- | ---
Note | [ch:2] [(p:30:-3)-(p:31:3)]
Content | bias-understanding
Authors | [PengjuYan](https://github.com/PengjuYan)
<!-- rest of the metadata -->
```

### 对图的笔记

```md
---
Item | Description 
--- | ---
Note | [ch:4] [p:112] [fig:4.7]
Content | blue-dots
Authors | [PengjuYan](https://github.com/PengjuYan)
<!-- rest of the metadata -->
```

### 对表格的笔记

```md
---
Item | Description 
--- | ---
Note | [ch:3] [p:50] [tab:3.2]
Content | z-score
Authors | [PengjuYan](https://github.com/PengjuYan)
<!-- rest of the metadata -->
```

### 对公式的笔记

```md
---
Item | Description 
--- | ---
Note | [ch:4] [p:119] [eq:4.18] [p:120] [eq:4.19]
Content | likelihood
Authors | [PengjuYan](https://github.com/PengjuYan)
<!-- rest of the metadata -->
```

## 习题解答头部信息

习题解答的头部信息相对简单，只需给出题号和内容说明即可。

```md
---
Item | Description 
--- | ---
Exercise | ex 2.1
Content | by-matrix
Authors | [PengjuYan](https://github.com/PengjuYan)
<!-- rest of the metadata -->
```

## 笔记内容格式

笔记内容就是普通的Markdown文本，可以分多段，可以包括公式推导。

```md
第10行指的是……，因为
$$f(x) = x^2$$
```

## 解答内容格式

解答内容与笔记内容格式类似，但需要包含原始的题目。解题过程中要输入很多公式，所以把题目抄一遍不会带来什么工作量。

```md
**Ex. 3.1** Show that the $F$ statistic (3.13) for dropping a single coefficient from a model is equal to the square of the corresponding $z$-score (3.12).

**证明**

$F$ statistic的公式为
$$F = \frac{}{}$$
$z$-score的公式为
$$z = \frac{}{}$$
两者的关系为……
```

## 样例

一个读书笔记样例如下：

```md
---
Item | Description 
--- | ---
Note | [ch:2] [(p:30:-3)-(p:31:3)]
Content | bias-understanding
Authors | [PengjuYan](https://github.com/PengjuYan)
Date | 2015/7/10
Reference | [Bias–variance tradeoff](https://en.wikipedia.org/wiki/Bias%E2%80%93variance_tradeoff)

统计机器学习包括supervized learning和unsupervized learning 2大类。

第2段。

第3段。
```

一个习题解答样例如下：

```md
---
Item | Description 
--- | ---
Exercise | ex 2.1
Content | by-matrix
Authors | [PengjuYan](https://github.com/PengjuYan)
Date | 2015/7/10
Reference | [Bias–variance tradeoff](https://en.wikipedia.org/wiki/Bias%E2%80%93variance_tradeoff)

**Ex. 3.1** Show that the $F$ statistic (3.13) for dropping a single coefficient from a model is equal to the square of the corresponding $z$-score (3.12).

**证明**

$F$ statistic的公式为
$$F = \frac{}{}$$
$z$-score的公式为
$$z = \frac{}{}$$
两者的关系为……
```
