# Exercise 12: Recognizing a Surface from Cross-Sections

## Question
### Given
A surface in $\mathbb{R}^3$ satisfying:
- the cross-section $z=0$ is a single point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

### Find
Propose a simple equation for such a surface and justify your choice.

## Solution

### 1. Proposed Equation

A simple equation describing this surface is the circular paraboloid:
$$
z = x^2 + y^2
$$
(More generally, $z = k(x^2 + y^2)$ for any constant $k > 0$.)

### 2. Verification of All Three Conditions

- **Cross-section $z = 0$:** Substituting $z = 0$ gives $x^2 + y^2 = 0$, whose only real solution is $(x, y, z) = (0, 0, 0)$ — a single point at the origin.
- **Horizontal cross-sections $z = c$ ($c > 0$):** Substituting $z = c$ gives $x^2 + y^2 = c$, which is a circle centered on the $z$-axis with radius $r(c) = \sqrt{c}$. Because $\sqrt{c}$ increases strictly with $c > 0$, the circles grow wider as $z$ increases (and for $c < 0$, $x^2 + y^2 = c$ has no real solutions, so the surface exists only for $z \ge 0$).
- **Vertical cross-sections through the $Oz$ axis:** Any vertical plane containing the $Oz$ axis has the form $ax + by = 0$ (such as $x = 0$ or $y = 0$). Setting $x = 0$ gives $z = y^2$, and setting $y = 0$ gives $z = x^2$; in general, parametrizing the line through the origin in the $xy$-plane by $(x, y) = (t\cos\theta, t\sin\theta)$ yields $z = t^2$, which is an upward-opening parabola in every vertical plane through $Oz$.

### Final Result

$$
z = x^2 + y^2 \quad (\text{circular paraboloid})
$$