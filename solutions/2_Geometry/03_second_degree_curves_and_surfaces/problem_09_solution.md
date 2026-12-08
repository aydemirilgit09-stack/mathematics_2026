# Exercise 9: Ellipsoid and Its Cross-Sections

## Question
### Given
The ellipsoid equation:
$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
$$

### Find
Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $|c|<4$.

## Solution

We are given $\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1$.

### 1. Semiaxis Lengths

Comparing with $\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1$:
$$
a = \sqrt{9} = 3, \qquad b = \sqrt{4} = 2, \qquad c = \sqrt{16} = 4
$$

### 2. Cross-Section $z = 0$

Setting $z = 0$ gives:
$$
\frac{x^2}{9} + \frac{y^2}{4} = 1
$$
- This is an **ellipse in the $xy$-plane** centered at $(0, 0, 0)$ with semiaxes $3$ (along $x$) and $2$ (along $y$).

### 3. Behavior of Cross-Sections $z = c$ for $|c| < 4$

Setting $z = c$ (with $|c| < 4$) gives:
$$
\frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}
$$
Dividing by $k(c) = 1 - \frac{c^2}{16} > 0$:
$$
\frac{x^2}{9\left(1 - \frac{c^2}{16}\right)} + \frac{y^2}{4\left(1 - \frac{c^2}{16}\right)} = 1
$$

- Each slice $z = c$ for $|c| < 4$ is a **similar horizontal ellipse** with semiaxes $a(c) = 3\sqrt{1 - \frac{c^2}{16}}$ and $b(c) = 2\sqrt{1 - \frac{c^2}{16}}$.
- The cross-section is **largest at $c = 0$** and **shrinks symmetrically** as $|c|$ increases toward $4$, collapsing to the single vertices $(0, 0, 4)$ and $(0, 0, -4)$ at $|c| = 4$ (and becoming empty for $|c| > 4$).

### Final Result

$$
a = 3, \qquad b = 2, \qquad c = 4, \qquad z=0 \text{ slice: } \frac{x^2}{9}+\frac{y^2}{4}=1 \text{ (ellipse)}
$$