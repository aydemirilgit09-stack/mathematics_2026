# Exercise 15: Recognition and Sketch Without a Given Name

## Question
### Given
Two second-degree equations:
$$
4x^2+9y^2-8x+36y+4=0 \qquad \text{and} \qquad 4x^2+y^2=z^2.
$$

### Find
1. Reduce the first equation to canonical form, recognize the curve, give its most important features, and make a sketch.
2. For the second equation, analyze the cross-sections $z=c$, $x=0$, and $y=0$ first (paying attention to the different scales along the axes), and then identify the surface and make a sketch.

## Solution

### 1. First Equation: $4x^2 + 9y^2 - 8x + 36y + 4 = 0$

Group terms and complete the square:
$$
4(x^2 - 2x) + 9(y^2 + 4y) = -4
$$
$$
4\bigl((x - 1)^2 - 1\bigr) + 9\bigl((y + 2)^2 - 4\bigr) = -4
$$
$$
4(x - 1)^2 - 4 + 9(y + 2)^2 - 36 = -4 \implies 4(x - 1)^2 + 9(y + 2)^2 = 36
$$

Divide by $36$:
$$
\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1
$$

- **Curve type:** **Shifted ellipse**.
- **Key features:**
  - Center: $C = (1, -2)$
  - Semiaxes: $a = \sqrt{9} = 3$ (horizontal, along $x$) and $b = \sqrt{4} = 2$ (vertical, along $y$)
  - Vertices: $(1 \pm 3, -2) = (4, -2)$ and $(-2, -2)$; co-vertices: $(1, -2 \pm 2) = (1, 0)$ and $(1, -4)$
  - Foci: $c = \sqrt{9 - 4} = \sqrt{5} \implies (1 \pm \sqrt{5}, -2)$

> Sketch — Shifted Ellipse $\frac{(x-1)^2}{9} + \frac{(y+2)^2}{4} = 1$ (center $(1,-2)$, $a=3$, $b=2$):
> ```
>          y
>     -2   |   1(1,0)   4
>   ---+---+---+--------+---x
>      |   |  .' `.     |
>      |  (-2,-2) (1,-2)(4,-2)
>      |      `._.'     |
>          |   (1,-4)
> ```

### 2. Second Equation: $4x^2 + y^2 = z^2$

First examine its coordinate cross-sections:
- **Horizontal cross-sections $z = c$:**
  - For $c = 0$: $4x^2 + y^2 = 0 \implies$ a **single point** at the origin $(0, 0, 0)$.
  - For $c \neq 0$: dividing $4x^2 + y^2 = c^2$ by $c^2$ gives:
    $$
    \frac{x^2}{(c/2)^2} + \frac{y^2}{c^2} = 1
    $$
    This is an **ellipse** centered at $(0, 0, c)$ whose semiaxes grow linearly with $|c|$: $a(c) = \frac{|c|}{2}$ along the $x$-axis and $b(c) = |c|$ along the $y$-axis (twice as wide in $y$ as in $x$).
- **Vertical cross-section $x = 0$ (in the $yz$-plane):** $y^2 = z^2 \implies z = \pm y$ — two intersecting lines with slopes $\pm 1$.
- **Vertical cross-section $y = 0$ (in the $xz$-plane):** $4x^2 = z^2 \implies z = \pm 2x$ — two steeper intersecting lines with slopes $\pm 2$.
- **Identification and sketch:** Based on the linearly expanding elliptical cross-sections and straight-line generators through the origin, the surface is an **elliptic double cone** with apex at $(0, 0, 0)$, opening along the $z$-axis and stretched twice as much in the $y$-direction as in the $x$-direction.

> Sketch — Elliptic Double Cone $4x^2 + y^2 = z^2$ (elliptical slices, $b(c) = 2a(c)$):
> ```
>              z
>        .-----^-----.   <-- ellipse slice: a = |c|/2, b = |c|
>         \    |    /
>          \   |   /
>   --------+--O--+----- y  (wider along y, narrower along x)
>          /   |   \
>         /    |    \
>        '-----v-----'
> ```

### Final Result

$$
\begin{aligned}
4x^2+9y^2-8x+36y+4=0 &: \text{ Ellipse } \frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1, \text{ center } (1,-2),\; a=3,\; b=2 \\
4x^2+y^2=z^2 &: \text{ Elliptic cone along } z\text{-axis (horizontal slices: ellipses with } a=\tfrac{|c|}{2},\; b=|c|\text{)}
\end{aligned}
$$