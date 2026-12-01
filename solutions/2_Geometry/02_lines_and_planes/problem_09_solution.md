# Exercise 9: Distances

## Question
### Given
1. Point $P=(2,3)$ and line $L: 3x + 4y - 10 = 0$ in $\mathbb{R}^2$.
2. Point $Q=(2,-1,3)$ and plane $\Pi: 2x - 2y + z - 4 = 0$ in $\mathbb{R}^3$.

### Find
Compute both distances, compare the two formulas, and explain their common connection with the normal direction.

## Solution

### 1. Distance from $P=(2,3)$ to Line $3x + 4y - 10 = 0$

Using the point-to-line distance formula $d(P, L) = \frac{|Ax_0 + By_0 + C|}{\sqrt{A^2 + B^2}}$ with $(A, B) = (3, 4)$ and $C = -10$:
$$
d(P, L) = \frac{|3(2) + 4(3) - 10|}{\sqrt{3^2 + 4^2}} = \frac{|6 + 12 - 10|}{\sqrt{9 + 16}} = \frac{|8|}{\sqrt{25}} = \frac{8}{5} = 1.6
$$

### 2. Distance from $Q=(2,-1,3)$ to Plane $2x - 2y + z - 4 = 0$

Using the point-to-plane distance formula $d(Q, \Pi) = \frac{|Ax_0 + By_0 + Cz_0 + D|}{\sqrt{A^2 + B^2 + C^2}}$ with $(A, B, C) = (2, -2, 1)$ and $D = -4$:
$$
d(Q, \Pi) = \frac{|2(2) - 2(-1) + 1(3) - 4|}{\sqrt{2^2 + (-2)^2 + 1^2}} = \frac{|4 + 2 + 3 - 4|}{\sqrt{4 + 4 + 1}} = \frac{|5|}{\sqrt{9}} = \frac{5}{3}
$$

### 3. Comparison and Connection with the Normal Direction

Both formulas share the exact same vector form:
$$
d(X_0, \mathcal{H}) = \frac{|\mathbf{n} \cdot (X_0 - X_1)|}{\|\mathbf{n}\|} = \left|\frac{\mathbf{n}}{\|\mathbf{n}\|} \cdot (X_0 - X_1)\right|
$$
where $X_1$ is any point on the line/plane and $\mathbf{n}$ is its normal vector. Geometrically, both measure the **length of the orthogonal projection** of the displacement vector $X_0 - X_1$ onto the **unit normal vector** $\frac{\mathbf{n}}{\|\mathbf{n}\|}$.

### Final Result

$$
d(P, L) = \frac{8}{5}, \qquad d(Q, \Pi) = \frac{5}{3}
$$