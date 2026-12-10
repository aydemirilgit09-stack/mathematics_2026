# Exercise 3: A Square Root and Removing an Indeterminate Form

## Question
### Given
The sequence:
$$
a_n = \sqrt{n^2+5n} - n.
$$

### Find
Compute $\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)$ using the conjugate expression and explain why this transformation removes the difficulty.

## Solution

As $n \to \infty$, both $\sqrt{n^2+5n} \to \infty$ and $n \to \infty$, creating an $\infty - \infty$ indeterminate form.

Multiply and divide by the conjugate expression $\sqrt{n^2+5n} + n$:
$$
\begin{aligned}
\sqrt{n^2+5n} - n
&= \frac{\left(\sqrt{n^2+5n} - n\right)\left(\sqrt{n^2+5n} + n\right)}{\sqrt{n^2+5n} + n} \\
&= \frac{(n^2 + 5n) - n^2}{\sqrt{n^2+5n} + n} \\
&= \frac{5n}{\sqrt{n^2+5n} + n}.
\end{aligned}
$$

Now factor out $n = \sqrt{n^2}$ (for $n > 0$) from the denominator:
$$
\frac{5n}{\sqrt{n^2\left(1 + \frac{5}{n}\right)} + n}
= \frac{5n}{n\sqrt{1 + \frac{5}{n}} + n}
= \frac{5}{\sqrt{1 + \frac{5}{n}} + 1}.
$$

Taking the limit as $n \to \infty$ (since $\frac{5}{n} \to 0$):
$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)
= \frac{5}{\sqrt{1 + 0} + 1}
= \frac{5}{2}.
$$

**Why this transformation removes the difficulty:**
- Using the identity $(A - B)(A + B) = A^2 - B^2$ eliminates the square root in the numerator and cancels the dominant $n^2$ terms, converting the unstable difference $\infty - \infty$ into a stable quotient with a sum of positive terms ($\infty + \infty$) in the denominator.

### Final Result

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right) = \frac{5}{2}
$$