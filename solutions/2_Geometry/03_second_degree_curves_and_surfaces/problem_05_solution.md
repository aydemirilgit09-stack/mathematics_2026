# Exercise 5: Hyperbola and Asymptotes

## Question
### Given
The hyperbola equation:
$$
\frac{x^2}{16}-\frac{y^2}{9}=1.
$$

### Find
The intercepts with the $x$-axis, the asymptotes, make a sketch, and explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

We are given $\frac{x^2}{16}-\frac{y^2}{9}=1$.

### 1. Intercepts with the $x$-Axis

Set $y = 0$:
$$
\frac{x^2}{16} = 1 \implies x^2 = 16 \implies x = \pm 4
$$

Thus, the $x$-intercepts (vertices) are $(4, 0)$ and $(-4, 0)$. (Setting $x = 0$ gives $-\frac{y^2}{9} = 1$, so there are no $y$-intercepts.)

### 2. Asymptotes

Comparing with $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$, we have $a = 4$ and $b = 3$. Setting the right-hand side to $0$:
$$
\frac{x^2}{16} - \frac{y^2}{9} = 0 \implies y^2 = \frac{9}{16}x^2 \implies y = \pm \frac{3}{4}x
$$

### 3. Behavior Far from the Center and Sketch

Solving the hyperbola equation for $y$:
$$
y = \pm \frac{3}{4}x\sqrt{1 - \frac{16}{x^2}}
$$

- As $|x| \to \infty$, the term $\frac{16}{x^2} \to 0$, so $\sqrt{1 - \frac{16}{x^2}} \to 1$.
- Hence, far from the origin, the two curved branches (bounded by $x \le -4$ and $x \ge 4$, with vertices at $(-4,0)$ and $(4,0)$) bend outward and get arbitrarily close to the straight asymptote lines $y = \frac{3}{4}x$ and $y = -\frac{3}{4}x$ without ever touching them.

                 y
          \      |      /   y = (3/4)x
           \     |     /
         `. \    |    / .'
           ) \   |   / (
    ------+---+--O--+---+------ x
        (-4,0)  (0,0)  (4,0)
           ) /   |   \ (
         .' /    |    \ `.
           /     |     \
          /      |      \   y = -(3/4)x

### Final Result

$$
x\text{-intercepts: } (\pm 4, 0), \qquad \text{asymptotes: } y = \pm \frac{3}{4}x
$$