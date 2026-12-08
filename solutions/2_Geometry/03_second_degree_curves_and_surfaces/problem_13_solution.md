# Exercise 13: Intersection of a Sphere and a Plane

## Question
### Given
The sphere $x^2+y^2+z^2=25$ and the horizontal plane $z=3$.

### Find
The equation of the intersection curve and its radius, and describe what happens for a general plane $z=c$ depending on the value of $c$.

## Solution

We are given the sphere $x^2 + y^2 + z^2 = 25$ (center $(0,0,0)$, radius $R = 5$) and the plane $z = 3$.

### 1. Intersection with $z = 3$

Substitute $z = 3$ into the sphere equation:
$$
x^2 + y^2 + 3^2 = 25 \implies x^2 + y^2 + 9 = 25 \implies x^2 + y^2 = 16
$$

- **Equation of the intersection curve:**
$$
\begin{cases}
x^2 + y^2 = 16 \\
z = 3
\end{cases}
$$
- **Radius:** This is a horizontal circle centered at $(0, 0, 3)$ with radius $r = \sqrt{16} = 4$.

### 2. General Plane $z = c$

Substituting $z = c$ gives $x^2 + y^2 = 25 - c^2$:
- **$|c| < 5$:** $25 - c^2 > 0 \implies$ the intersection is a **circle** in the plane $z = c$ centered at $(0, 0, c)$ with radius $r(c) = \sqrt{25 - c^2}$ (largest at $c = 0$ with $r = 5$, shrinking as $|c| \to 5$).
- **$|c| = 5$ ($c = 5$ or $c = -5$):** $25 - c^2 = 0 \implies$ the plane is **tangent** to the sphere, intersecting at a **single point**: $(0, 0, 5)$ or $(0, 0, -5)$.
- **$|c| > 5$:** $25 - c^2 < 0 \implies$ **empty intersection** (the plane misses the sphere completely).

### Final Result

$$
x^2 + y^2 = 16 \text{ in } z = 3 \quad (r = 4); \qquad \text{for } z = c: \begin{cases} \text{circle of radius } \sqrt{25 - c^2}, & |c| < 5 \\ \text{single point } (0, 0, \pm 5), & |c| = 5 \\ \varnothing, & |c| > 5 \end{cases}
$$