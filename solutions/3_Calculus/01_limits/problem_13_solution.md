# Exercise 13: Fundamental Trigonometric Limit

## Question
### Given
The fundamental trigonometric limit:
$$
\lim_{x\to 0}\frac{\sin x}{x} = 1,
$$
and two limit expressions:
$$
\lim_{x\to 0}\frac{\sin 5x}{x}, \qquad \lim_{x\to 0}\frac{\sin 2x}{\sin 3x}.
$$

### Find
Compute both limits and show in each case how to reduce the expression to the fundamental limit $\lim_{u\to 0}\frac{\sin u}{u} = 1$.

## Solution

### 1. First Limit: $\lim_{x\to 0}\frac{\sin 5x}{x}$

Multiply numerator and denominator by $5$ so that the denominator matches the argument $5x$ inside $\sin(5x)$:
$$
\frac{\sin 5x}{x} = 5 \cdot \frac{\sin 5x}{5x} \qquad (x \neq 0).
$$

Let $u = 5x$. As $x \to 0$, we have $u \to 0$, so:
$$
\lim_{x\to 0}\frac{\sin 5x}{x}
= 5 \lim_{u\to 0}\frac{\sin u}{u}
= 5 \cdot 1 = 5.
$$

### 2. Second Limit: $\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}$

Divide numerator and denominator by $x$ (for $x \neq 0$) and match the arguments $2x$ and $3x$:
$$
\frac{\sin 2x}{\sin 3x}
= \frac{\frac{\sin 2x}{x}}{\frac{\sin 3x}{x}}
= \frac{2 \cdot \frac{\sin 2x}{2x}}{3 \cdot \frac{\sin 3x}{3x}}
= \frac{2}{3} \cdot \frac{\frac{\sin 2x}{2x}}{\frac{\sin 3x}{3x}}.
$$

As $x \to 0$, both $2x \to 0$ and $3x \to 0$, so $\lim_{x\to 0}\frac{\sin 2x}{2x} = 1$ and $\lim_{x\to 0}\frac{\sin 3x}{3x} = 1$. By the quotient rule for limits:
$$
\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}
= \frac{2}{3} \cdot \frac{1}{1}
= \frac{2}{3}.
$$

### Final Result

$$
\lim_{x\to 0}\frac{\sin 5x}{x} = 5, \qquad \lim_{x\to 0}\frac{\sin 2x}{\sin 3x} = \frac{2}{3}
$$