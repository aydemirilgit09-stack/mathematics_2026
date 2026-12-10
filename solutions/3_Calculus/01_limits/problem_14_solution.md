# Exercise 14: A $0/0$ Limit with Trigonometry

## Question
### Given
The trigonometric limit:
$$
\lim_{x\to 0}\frac{1 - \cos x}{x^2}.
$$

### Find
Compute $\lim_{x\to 0}\frac{1-\cos x}{x^2}$ without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit $\lim_{u\to 0}\frac{\sin u}{u} = 1$.

## Solution

Direct substitution at $x = 0$ gives $\frac{1 - 1}{0} = \frac{0}{0}$.

Use the half-angle trigonometric identity $1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$:
$$
\frac{1 - \cos x}{x^2}
= \frac{2\sin^2\left(\frac{x}{2}\right)}{x^2}.
$$

Rewrite $x^2 = 4\left(\frac{x}{2}\right)^2$ so that the denominator matches $\left(\frac{x}{2}\right)^2$:
$$
\frac{2\sin^2\left(\frac{x}{2}\right)}{4\left(\frac{x}{2}\right)^2}
= \frac{1}{2}\left(\frac{\sin(x/2)}{x/2}\right)^2 \qquad (x \neq 0).
$$

Let $u = \frac{x}{2}$. As $x \to 0$, $u \to 0$, and using $\lim_{u\to 0}\frac{\sin u}{u} = 1$:
$$
\lim_{x\to 0}\frac{1 - \cos x}{x^2}
= \frac{1}{2}\left(\lim_{u\to 0}\frac{\sin u}{u}\right)^2
= \frac{1}{2}(1)^2
= \frac{1}{2}.
$$

### Final Result

$$
\lim_{x\to 0}\frac{1 - \cos x}{x^2} = \frac{1}{2}
$$