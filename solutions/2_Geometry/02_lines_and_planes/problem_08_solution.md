# Exercise 8: Intersection Point of a Line and a Plane

## Question
### Given
The line $L: (x,y,z) = (1,0,2) + t(1,2,-1)$ and the plane $\Pi: x + y + z = 4$ in $\mathbb{R}^3$.

### Find
Find the intersection point of $L$ and $\Pi$, and check the result by substituting it into both descriptions.

## Solution

We are given $L: (x,y,z) = (1 + t,\; 2t,\; 2 - t)$ and $\Pi: x + y + z = 4$.

### 1. Solving for the Parameter $t$

Substitute the parametric coordinates of $L$ into the equation of $\Pi$:
$$
(1 + t) + (2t) + (2 - t) = 4
$$
$$
3 + 2t = 4 \implies 2t = 1 \implies t = \frac{1}{2}
$$

### 2. Computing the Intersection Point $P$

Substitute $t = \frac{1}{2}$ back into the parametric equation of $L$:
$$
P = \left(1 + \frac{1}{2},\; 2\left(\frac{1}{2}\right),\; 2 - \frac{1}{2}\right) = \left(\frac{3}{2},\; 1,\; \frac{3}{2}\right)
$$

### 3. Verification in Both Descriptions

- **In the plane equation $\Pi$:**
$$
x + y + z = \frac{3}{2} + 1 + \frac{3}{2} = 3 + 1 = 4 \quad \text{(satisfied)}
$$
- **In the line equation $L$:**
$$
(1,0,2) + \frac{1}{2}(1,2,-1) = \left(1 + \frac{1}{2},\; 0 + 1,\; 2 - \frac{1}{2}\right) = \left(\frac{3}{2}, 1, \frac{3}{2}\right) \quad \text{(satisfied at } t = \tfrac{1}{2}\text{)}
$$

### Final Result

$$
t = \frac{1}{2}, \qquad P = \left(\frac{3}{2},\; 1,\; \frac{3}{2}\right)
$$