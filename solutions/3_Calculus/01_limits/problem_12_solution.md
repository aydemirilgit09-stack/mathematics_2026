# Exercise 12: Exponential Function Limit

## Question
### Given
The limit expression:
$$
\lim_{x\to 0}(1 + 3x)^{1/x}.
$$

### Find
Compute $\lim_{x\to 0}(1+3x)^{1/x}$, connect the result with the limit from Exercise 5, and show the appropriate transformation.

## Solution

Direct substitution at $x = 0$ produces the indeterminate form $1^\infty$.

To connect with the classical $e$-limit from Exercise 5 ($\lim_{n\to\infty}\left(1 + \frac{1}{n}\right)^n = e$, or equivalently $\lim_{t\to 0}(1 + t)^{1/t} = e$), rewrite the exponent $\frac{1}{x}$ as $\frac{3}{3x}$:
$$
(1 + 3x)^{1/x}
= (1 + 3x)^{\frac{3}{3x}}
= \left[(1 + 3x)^{\frac{1}{3x}}\right]^3.
$$

Substitute $t = 3x$. As $x \to 0$, we also have $t \to 0$, and:
$$
\lim_{t\to 0}(1 + t)^{1/t} = e.
$$

Since the power function $u \mapsto u^3$ is continuous at $u = e$:
$$
\lim_{x\to 0}(1 + 3x)^{1/x}
= \left[\lim_{t\to 0}(1 + t)^{1/t}\right]^3
= e^3.
$$

### Final Result

$$
\lim_{x\to 0}(1 + 3x)^{1/x} = e^3
$$