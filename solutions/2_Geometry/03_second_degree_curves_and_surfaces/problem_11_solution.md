# Exercise 11: Two Similar Surfaces

## Question
### Given
Two second-degree surfaces in $\mathbb{R}^3$:
$$
x^2+y^2-z^2=1 \qquad \text{and} \qquad x^2+y^2-z^2=-1.
$$

### Find
For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

### 1. Cross-Sections of $x^2 + y^2 - z^2 = 1$

Setting $z = c$ gives:
$$
x^2 + y^2 = 1 + c^2
$$
Since $1 + c^2 \ge 1 > 0$ for **every** $c \in \mathbb{R}$, a circular cross-section exists at every height $z = c$ with radius $r(c) = \sqrt{1 + c^2}$:
- At $c = 0$: $x^2 + y^2 = 1 \implies$ circle of minimum radius $r(0) = 1$ (the "waist").
- At $c = \pm 1$: $x^2 + y^2 = 2 \implies$ circles of radius $r(\pm 1) = \sqrt{2}$.
- At $c = \pm 2$: $x^2 + y^2 = 5 \implies$ circles of radius $r(\pm 2) = \sqrt{5}$.

### 2. Cross-Sections of $x^2 + y^2 - z^2 = -1$

Setting $z = c$ gives:
$$
x^2 + y^2 = c^2 - 1
$$
A real cross-section exists **only when $c^2 - 1 \ge 0$**, i.e., $|c| \ge 1$:
- For $|c| < 1$ (for example $c = 0$, $c = \pm\frac{1}{2}$): $c^2 - 1 < 0 \implies$ **no real points** (empty gap between $z = -1$ and $z = 1$).
- At $c = \pm 1$: $x^2 + y^2 = 0 \implies$ single points $(0, 0, 1)$ and $(0, 0, -1)$ (radius $r(\pm 1) = 0$).
- At $c = \pm 2$: $x^2 + y^2 = 3 \implies$ circles of radius $r(\pm 2) = \sqrt{3}$.
- At $c = \pm 3$: $x^2 + y^2 = 8 \implies$ circles of radius $r(\pm 3) = \sqrt{8} = 2\sqrt{2}$.

### 3. Qualitative Comparison and Sketches

- **$x^2 + y^2 - z^2 = 1$ (Hyperboloid of One Sheet):** A single connected hourglass-like tube symmetric around the $z$-axis, narrowest at $z = 0$ ($r = 1$) and flaring outward as $|z|$ grows.
- **$x^2 + y^2 - z^2 = -1$ (Hyperboloid of Two Sheets):** Two separate bowl-like sheets—one above $z = 1$ opening upward and one below $z = -1$ opening downward—with no points in the strip $-1 < z < 1$.

> Sketch — One Sheet ($x^2+y^2-z^2=1$) vs. Two Sheets ($x^2+y^2-z^2=-1$):
> ```
>       One Sheet (connected)          Two Sheets (separated)
>                z                              z
>         \     |     /                  \     |     /
>          )    |    (                    `.   |   .'   <-- z = 1
>   -------+----O----+--- y                 `--*--'
>          )    |    (               (empty gap: -1 < z < 1)
>         /     |     \                     .--*--.
>          waist r = 1                    .'   |   `.   <-- z = -1
>                                        /     |     \
> ```

### Final Result

$$
\begin{aligned}
x^2+y^2-z^2=1 &: \text{ Hyperboloid of one sheet, } r(c)=\sqrt{1+c^2} \text{ for all } c \in \mathbb{R} \\
x^2+y^2-z^2=-1 &: \text{ Hyperboloid of two sheets, } r(c)=\sqrt{c^2-1} \text{ for } |c| \ge 1 \text{ (empty for } |c| < 1\text{)}
\end{aligned}
$$