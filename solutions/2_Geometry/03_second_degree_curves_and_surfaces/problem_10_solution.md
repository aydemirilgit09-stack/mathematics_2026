# Exercise 10: Paraboloids

## Question
### Given
Two surfaces in $\mathbb{R}^3$:
$$
z=x^2+y^2 \qquad \text{and} \qquad z=x^2-y^2.
$$

### Find
For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

## Solution

### 1. Elliptic (Circular) Paraboloid: $z = x^2 + y^2$

- **Cross-section $x = 0$ (in the $yz$-plane):** $z = y^2$ — an **upward-opening parabola** with vertex at $(0, 0, 0)$.
- **Cross-section $y = 0$ (in the $xz$-plane):** $z = x^2$ — an **upward-opening parabola** with vertex at $(0, 0, 0)$.
- **Cross-sections $z = c$ (horizontal planes):**
  - For $c < 0$: $x^2 + y^2 = c$ has **no real solutions** (empty).
  - For $c = 0$: $x^2 + y^2 = 0 \implies$ a **single point** $(0, 0, 0)$.
  - For $c > 0$: $x^2 + y^2 = c \implies$ **circles** of radius $\sqrt{c}$ centered on the $z$-axis, expanding as $c$ increases.
- **Qualitative sketch (Bowl opening upward):**

> Sketch — Circular Paraboloid $z = x^2 + y^2$ (bowl shape):
> ```
>          z
>          |    .-------.     <-- circular slice z = c > 0
>          |  .'         `.
>          |  \           /
>          |   \         /
>          |    `.     .'
>   -------+------`---'------- y
>         /       (0,0,0)
>        x
> ```

### 2. Hyperbolic Paraboloid: $z = x^2 - y^2$

- **Cross-section $x = 0$ (in the $yz$-plane):** $z = -y^2$ — a **downward-opening parabola** with vertex at $(0, 0, 0)$.
- **Cross-section $y = 0$ (in the $xz$-plane):** $z = x^2$ — an **upward-opening parabola** with vertex at $(0, 0, 0)$.
- **Cross-sections $z = c$ (horizontal planes):**
  - For $c > 0$: $x^2 - y^2 = c \implies$ **hyperbolas** opening along the $x$-direction.
  - For $c = 0$: $x^2 - y^2 = 0 \implies (x - y)(x + y) = 0 \implies$ **two intersecting straight lines** $y = x$ and $y = -x$ in the plane $z = 0$.
  - For $c < 0$: $y^2 - x^2 = -c \implies$ **hyperbolas** opening along the $y$-direction.
- **Qualitative sketch (Saddle surface):**

> Sketch — Hyperbolic Paraboloid $z = x^2 - y^2$ (saddle shape):
> ```
>          z
>          |   \         /    <-- curves up along x (z = x^2)
>          |    `.     .'
>          |   .-'`---'`-.    <-- saddle point (0,0,0)
>          | .'           `.  <-- curves down along y (z = -y^2)
>   -------+----------------- y
>         /
>        x
> ```

### Final Result

$$
\begin{aligned}
z = x^2 + y^2 &: \text{ Circular (elliptic) paraboloid (bowl shape; horizontal slices are circles for } c > 0\text{)} \\
z = x^2 - y^2 &: \text{ Hyperbolic paraboloid (saddle shape; horizontal slices are hyperbolas for } c \neq 0\text{)}
\end{aligned}
$$