# Exercise 6: Projection and Perpendicular Component

## Question
### Given
The vector $u=(4,2)$ and the direction vector $v=(1,1)$ in $\mathbb{R}^2$.

### Find
Find the projection $\mathrm{proj}_v\,u$, compute $r=u-\mathrm{proj}_v\,u$, verify that $r\cdot v=0$, and explain this result geometrically.

## Solution

We are given $u=(4,2)$ and $v=(1,1)$.

### 1. Orthogonal Projection $\mathrm{proj}_v\,u$

Using the projection formula $\mathrm{proj}_v\,u = \frac{u \cdot v}{\|v\|^2} v$:
$$
u \cdot v = (4)(1) + (2)(1) = 6
$$
$$
\|v\|^2 = 1^2 + 1^2 = 2
$$
$$
\mathrm{proj}_v\,u = \frac{6}{2}(1, 1) = 3(1, 1) = (3, 3)
$$

### 2. Perpendicular Component $r = u - \mathrm{proj}_v\,u$

Subtracting the projection from $u$:
$$
r = u - \mathrm{proj}_v\,u = (4, 2) - (3, 3) = (1, -1)
$$

### 3. Perpendicularity Check and Geometric Meaning

Check the dot product $r \cdot v$:
$$
r \cdot v = (1)(1) + (-1)(1) = 1 - 1 = 0
$$

Since $r \cdot v = 0$, $r$ is perpendicular to $v$. Geometrically, $u$ is split into a component $(3,3)$ parallel to the line along $v$ and a component $(1,-1)$ perpendicular to that line, forming a right triangle with hypotenuse $u$.

### Final Result

$$
\mathrm{proj}_v\,u = (3, 3), \qquad r = (1, -1), \qquad r \cdot v = 0
$$