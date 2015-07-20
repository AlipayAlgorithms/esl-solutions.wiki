Markdown是代码的主体，LaTeX公式嵌入期间。

## 嵌入形式

行内（inline）公式使用`$`进行包括，行间公式使用`$$`进行包括，无论`$`和`$$`是否可以省略。

```md
<!-- Correct -->
行内公式$f(x)$
行间公式1
$$f(x)$$
行音公式2
$$\begin{align}
f(x) &= x^2 \\
&= x \times x
\end{align}$$

<!-- Wrong -->
行间公式1
\begin{equation}f(x)\end{equation}
行音公式2
\begin{align}
f(x) &= x^2 \\
&= x \times x
\end{align}
```
