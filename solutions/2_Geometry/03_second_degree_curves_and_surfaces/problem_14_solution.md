# Exercise 14: Cone and Cylinder

## Question
### Given
Two surfaces in $\mathbb{R}^3$:
$$
x^2+y^2=z^2 \qquad \text{and} \qquad x^2+y^2=4.
$$

### Find
For each surface, describe the cross-sections $z=c$, $x=0$, and $y=0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

## Solution

### 1. Circular Cone: $x^2 + y^2 = z^2$

- **Cross-sections $z = c$:** $x^2 + y^2 = c^2$.
  - For $c = 0$: a **single point** $(0, 0, 0)$ (the apex/vertex).
  - For $c \neq 0$: a **circle** centered at $(0, 0, c)$ of radius $r(c) = |c|$.
- **Cross-section $x = 0$ (in the $yz$-plane):** $y^2 = z^2 \implies z = \pm y$ — **two intersecting straight lines** passing through the origin.
- **Cross-section $y = 0$ (in the $xz$-plane):** $x^2 = z^2 \implies z = \pm x$ — **two intersecting straight lines** passing through the origin.
- **Shape:** A double right circular cone with vertex at $(0,0,0)$ opening symmetrically upward and downward along the $z$-axis.

### 2. Circular Cylinder: $x^2 + y^2 = 4$

- **Cross-sections $z = c$:** $x^2 + y^2 = 4$ for every $c \in \mathbb{R}$ — a **circle** centered at $(0, 0, c)$ of constant radius $r = 2$.
- **Cross-section $x = 0$ (in the $yz$-plane):** $y^2 = 4 \implies y = \pm 2$ — **two parallel vertical lines** in the $yz$-plane.
- **Cross-section $y = 0$ (in the $xz$-plane):** $x^2 = 4 \implies x = \pm 2$ — **two parallel vertical lines** in the $xz$-plane.
- **Shape:** An infinite vertical circular cylinder of radius $2$ centered along the $z$-axis.

### 3. Sketches and Comparison of Cross-Section Radii

> Sketch — Double Cone ($x^2+y^2=z^2$) vs. Cylinder ($x^2+y^2=4$):
> ```
>         Double Cone (r = |z|)          Circular Cylinder (r = 2)
>                  z                                 z
>            .-----^-----.                     .-----^-----.
>             \    |    /                      |     |     |
>              \   |   /                       |     |     |
>   ------------+--O--+--------- y      -------+-----+-----+---- y
>              /   |   \                 (-2)  |     |     |  (2)
>             /    |    \                      |     |     |
>            '-----v-----'                     '-----v-----'
> ```

- In $x^2 + y^2 = z^2$, the variable $z$ appears explicitly on the right-hand side, coupling the radial distance $\sqrt{x^2 + y^2} = |z|$ linearly to the height $|z|$.
- In $x^2 + y^2 = 4$, the variable $z$ does not appear in the equation at all (it is free), so every horizontal slice at any height $z = c$ imposes the exact same condition $x^2 + y^2 = 4$ of constant radius $2$.

### Final Result

$$
\begin{aligned}
x^2+y^2=z^2 &: \text{ Double cone, } z=c \text{ gives circles of radius } r(c)=|c|,\; x=0 \text{ and } y=0 \text{ give intersecting lines} \\
x^2+y^2=4 &: \text{ Circular cylinder, } z=c \text{ gives circles of constant radius } r=2,\; x=0 \text{ and } y=0 \text{ give parallel lines}
\end{aligned}
$$