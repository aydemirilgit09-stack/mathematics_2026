# Exercise 6: From a Sequence to a Function — Limit at Infinity

## Question
### Given
The rational function:
$$f(x) = \frac{3x^2 - x + 1}{5x^2 + 4x - 2}.$$

### Find
Compute $\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}$, compare the method with Exercise 1, and explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Solution

Factor out $x^2$ from the numerator and denominator:
$$\frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \frac{x^2\left(3 - \frac{1}{x} + \frac{1}{x^2}\right)}{x^2\left(5 + \frac{4}{x} - \frac{2}{x^2}\right)} = \frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}}.$$

As $x \to \infty$, we have $\frac{1}{x} \to 0$ and $\frac{1}{x^2} \to 0$. Therefore:
$$\lim_{x\to\infty}\frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \frac{3 - 0 + 0}{5 + 0 - 0} = \frac{3}{5}.$$

### Comparison with Exercise 1

- **What stays the same:** The algebraic technique and limit logic are identical—dividing by the highest power of the variable ($x^2$ instead of $n^2$) causes all $\frac{1}{\text{variable}^k}$ terms to vanish and leaves the ratio of the leading coefficients ($\frac{3}{5}$).
- **What changes:** In Exercise 1, $n$ is a positive integer ($n = 1, 2, 3, \ldots$) approaching $+\infty$ along discrete steps; in Exercise 6, $x \in \mathbb{R}$ is a continuous real variable growing without bound along the real line (meaning the limit at $+\infty$ describes a horizontal asymptote $y = \frac{3}{5}$ of the function graph).

### Final Result

$$\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} = \frac{3}{5}$$