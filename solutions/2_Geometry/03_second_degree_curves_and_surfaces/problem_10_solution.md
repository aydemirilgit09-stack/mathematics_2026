# Exercise 10: Paraboloids

## Question
### Given
Two surfaces in $\mathbb{R}^3$:
$$
z=x^2+y^2 \qquad \text{and} \qquad z=x^2-y^2.
$$

### Find
For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, and describe the qualitative shape of each surface.

## Solution

### 1. Elliptic (Circular) Paraboloid: $z = x^2 + y^2$

- **Cross-section $x = 0$ (in the $yz$-plane):** $z = y^2$ — an **upward-opening parabola** with vertex at $(0, 0, 0)$.
- **Cross-section $y = 0$ (in the $xz$-plane):** $z = x^2$ — an **upward-opening parabola** with vertex at $(0, 0, 0)$.
- **Cross-sections $z = c$ (horizontal planes):**
  - For $c < 0$: $x^2 + y^2 = c$ has **no real solutions** (empty).
  - For $c = 0$: $x^2 + y^2 = 0 \implies$ a **single point** $(0, 0, 0)$.
  - For $c > 0$: $x^2 + y^2 = c \implies$ **circles** of radius $\sqrt{c}$ centered on the $z$-axis, expanding as $c$ increases.
- **Qualitative shape:** A smooth **bowl (cup)** opening upward from the vertex $(0, 0, 0)$.

### 2. Hyperbolic Paraboloid: $z = x^2 - y^2$

- **Cross-section $x = 0$ (in the $yz$-plane):** $z = -y^2$ — a **downward-opening parabola** with vertex at $(0, 0, 0)$.
- **Cross-section $y = 0$ (in the $xz$-plane):** $z = x^2$ — an **upward-opening parabola** with vertex at $(0, 0, 0)$.
- **Cross-sections $z = c$ (horizontal planes):**
  - For $c > 0$: $x^2 - y^2 = c \implies$ **hyperbolas** opening along the $x$-direction.
  - For $c = 0$: $x^2 - y^2 = 0 \implies (x - y)(x + y) = 0 \implies$ **two intersecting straight lines** $y = x$ and $y = -x$ in the plane $z = 0$.
  - For $c < 0$: $y^2 - x^2 = -c \implies$ **hyperbolas** opening along the $y$-direction.
- **Qualitative shape:** A **saddle surface** curving upward along the $x$-axis and downward along the $y$-axis, with a saddle point at $(0, 0, 0)$.

### Final Result

$$
\begin{aligned}
z = x^2 + y^2 &: \text{ Circular (elliptic) paraboloid (bowl shape; horizontal slices are circles for } c > 0\text{)} \\
z = x^2 - y^2 &: \text{ Hyperbolic paraboloid (saddle shape; horizontal slices are hyperbolas for } c \neq 0\text{)}
\end{aligned}
$$