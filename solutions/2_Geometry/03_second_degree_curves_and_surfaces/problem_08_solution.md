# Exercise 8: Sphere

## Question
### Given
The second-degree equation in $\mathbb{R}^3$:
$$
x^2+y^2+z^2-4x+2y-6z-2=0.
$$

### Find
Reduce the equation to canonical form, find the center and radius, and give two points on the sphere and check them in the equation.

## Solution

We are given $x^2+y^2+z^2-4x+2y-6z-2=0$.

### 1. Completing the Square (Canonical Form)

Group the terms by coordinate:
$$
(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2
$$

Add $\left(\frac{-4}{2}\right)^2 = 4$, $\left(\frac{2}{2}\right)^2 = 1$, and $\left(\frac{-6}{2}\right)^2 = 9$ to both sides:
$$
(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) = 2 + 4 + 1 + 9
$$
$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16
$$

### 2. Center and Radius

Comparing with $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = R^2$:
- **Center:** $C = (2, -1, 3)$
- **Radius:** $R = \sqrt{16} = 4$

### 3. Two Points on the Sphere and Verification

Shifting by $R = 4$ along the $x$-axis and $z$-axis from $C = (2, -1, 3)$ gives:
$$
P_1 = (2 + 4,\; -1,\; 3) = (6, -1, 3), \qquad P_2 = (2,\; -1,\; 3 + 4) = (2, -1, 7)
$$

- **Checking $P_1 = (6, -1, 3)$:**
  - Canonical form: $(6 - 2)^2 + (-1 + 1)^2 + (3 - 3)^2 = 4^2 + 0 + 0 = 16$ $\checkmark$
  - General form: $6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 0$ $\checkmark$
- **Checking $P_2 = (2, -1, 7)$:**
  - Canonical form: $(2 - 2)^2 + (-1 + 1)^2 + (7 - 3)^2 = 0 + 0 + 4^2 = 16$ $\checkmark$
  - General form: $2^2 + (-1)^2 + 7^2 - 4(2) + 2(-1) - 6(7) - 2 = 4 + 1 + 49 - 8 - 2 - 42 - 2 = 0$ $\checkmark$

### Final Result

$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16, \qquad C = (2, -1, 3), \qquad R = 4
$$