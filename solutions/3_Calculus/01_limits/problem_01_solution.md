# Exercise 1: Dominant Terms in a Sequence

## Question
### Given
The rational sequence:
$$
a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}.
$$

### Find
Compute $\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}$ and explain why the highest-degree terms determine the result.

## Solution

Factor out the highest power of $n$ present in the denominator and numerator, which is $n^2$:
$$
\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}
= \frac{n^2\left(4 - \frac{3}{n} + \frac{1}{n^2}\right)}{n^2\left(2 + \frac{5}{n} - \frac{7}{n^2}\right)}
= \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}.
$$

As $n \to \infty$, we have $\frac{1}{n} \to 0$ and $\frac{1}{n^2} \to 0$. Applying the limit laws:
$$
\lim_{n\to\infty}\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}
= \frac{4 - 0 + 0}{2 + 0 - 0}
= \frac{4}{2} = 2.
$$

**Why the highest-degree terms determine the result:**
- For very large $n$, $n^2$ grows much faster than $n$ and the constant $1$.
- Dividing both numerator and denominator by $n^2$ turns every lower-degree term into a multiple of $\frac{1}{n}$ or $\frac{1}{n^2}$, which vanishes as $n \to \infty$, leaving only the ratio of the leading coefficients $\frac{4}{2} = 2$.

### Final Result

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} = 2
$$