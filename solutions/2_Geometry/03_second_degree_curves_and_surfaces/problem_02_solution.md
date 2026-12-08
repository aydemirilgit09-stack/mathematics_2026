# Exercise 2: Circle by Completing the Square

## Question
### Given
The general equation of a circle:
$$
x^2+y^2-6x+4y-3=0.
$$

### Find
Reduce the equation to canonical form, find the center and radius, and substitute two simple points from the circle into both forms of the equation.

## Solution

We are given $x^2+y^2-6x+4y-3=0$.

### 1. Completing the Square (Canonical Form)

Group the $x$-terms and $y$-terms together:
$$
(x^2 - 6x) + (y^2 + 4y) = 3
$$

Complete the square for each variable by adding $\left(\frac{-6}{2}\right)^2 = 9$ and $\left(\frac{4}{2}\right)^2 = 4$ to both sides:
$$
(x^2 - 6x + 9) + (y^2 + 4y + 4) = 3 + 9 + 4
$$
$$
(x - 3)^2 + (y + 2)^2 = 16
$$

### 2. Center and Radius

Comparing with $(x - h)^2 + (y - k)^2 = r^2$:
- **Center:** $C = (3, -2)$
- **Radius:** $r = \sqrt{16} = 4$

### 3. Verification with Two Simple Points

Moving $4$ units right and $4$ units up from the center $(3, -2)$ gives two simple points on the circle:
$$
P_1 = (3 + 4,\; -2) = (7, -2), \qquad P_2 = (3,\; -2 + 4) = (3, 2)
$$

- **Checking $P_1 = (7, -2)$:**
  - Canonical form: $(7 - 3)^2 + (-2 + 2)^2 = 4^2 + 0^2 = 16$ $\checkmark$
  - General form: $7^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 0$ $\checkmark$
- **Checking $P_2 = (3, 2)$:**
  - Canonical form: $(3 - 3)^2 + (2 + 2)^2 = 0^2 + 4^2 = 16$ $\checkmark$
  - General form: $3^2 + 2^2 - 6(3) + 4(2) - 3 = 9 + 4 - 18 + 8 - 3 = 0$ $\checkmark$

### Final Result

$$
(x - 3)^2 + (y + 2)^2 = 16, \qquad C = (3, -2), \qquad r = 4
$$