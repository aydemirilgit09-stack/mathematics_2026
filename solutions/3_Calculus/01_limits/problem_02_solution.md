# Exercise 2: Different Growth Rates

## Question
### Given
Two rational sequences:
$$
a_n = \frac{3n+1}{n^2+4} \qquad \text{and} \qquad b_n = \frac{2n^3-n}{5n^2+1}.
$$

### Find
Compute $\lim_{n\to\infty}\frac{3n+1}{n^2+4}$ and $\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}$, compare the two cases, and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

### 1. First Limit: $\lim_{n\to\infty}\frac{3n+1}{n^2+4}$

Divide numerator and denominator by $n^2$ (the highest power in the denominator):
$$
\frac{3n + 1}{n^2 + 4}
= \frac{\frac{3}{n} + \frac{1}{n^2}}{1 + \frac{4}{n^2}}.
$$

As $n \to \infty$, $\frac{3}{n} \to 0$, $\frac{1}{n^2} \to 0$, and $\frac{4}{n^2} \to 0$:
$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4} = \frac{0 + 0}{1 + 0} = 0.
$$

### 2. Second Limit: $\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}$

Divide numerator and denominator by $n^2$:
$$
\frac{2n^3 - n}{5n^2 + 1}
= \frac{2n - \frac{1}{n}}{5 + \frac{1}{n^2}}.
$$

As $n \to \infty$, the numerator $2n - \frac{1}{n} \to +\infty$ while the denominator $5 + \frac{1}{n^2} \to 5 > 0$:
$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = +\infty.
$$

### 3. Comparison and General Observation

- **Comparison:** In the first sequence, the denominator grows quadratically ($n^2$) while the numerator grows only linearly ($3n$), pulling the ratio down to $0$. In the second sequence, the numerator grows cubically ($2n^3$) and outpaces the quadratic denominator ($5n^2$), causing the sequence to diverge to $+\infty$.
- **General Rule for Rational Sequences $\frac{P(n)}{Q(n)}$ (with $\deg P = p$, $\deg Q = q$, and leading coefficients $a_p, b_q \neq 0$):**
  1. If $p < q$: $\lim_{n\to\infty} \frac{P(n)}{Q(n)} = 0$.
  2. If $p = q$: $\lim_{n\to\infty} \frac{P(n)}{Q(n)} = \frac{a_p}{b_q}$.
  3. If $p > q$: $\lim_{n\to\infty} \frac{P(n)}{Q(n)} = \pm\infty$ (the sequence diverges to $+\infty$ or $-\infty$ depending on the sign of $\frac{a_p}{b_q}$).

### Final Result

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4} = 0, \qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = +\infty
$$