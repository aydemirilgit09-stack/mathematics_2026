# Exercise 9: Cross Product as a Perpendicular Direction

## Question
### Given
The vectors $u=(1,2,0)$ and $v=(0,1,3)$ in $\mathbb{R}^3$.

### Find
Compute $u\times v$, check perpendicularity to $u$ and $v$ using dot products, compute $v\times u$, and compare the results.

## Solution

We are given $u=(1,2,0)$ and $v=(0,1,3)$.

### 1. Computing $u \times v$

Using the determinant / component formula for the cross product in $\mathbb{R}^3$:
$$
u \times v = \det \begin{pmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 2 & 0 \\ 0 & 1 & 3 \end{pmatrix} = \big((2)(3) - (0)(1)\big)\mathbf{i} - \big((1)(3) - (0)(0)\big)\mathbf{j} + \big((1)(1) - (2)(0)\big)\mathbf{k} = (6, -3, 1)
$$

### 2. Perpendicularity Verification via Dot Products

Check that $u \times v = (6, -3, 1)$ is orthogonal to both $u$ and $v$:
$$
(u \times v) \cdot u = (6)(1) + (-3)(2) + (1)(0) = 6 - 6 + 0 = 0
$$
$$
(u \times v) \cdot v = (6)(0) + (-3)(1) + (1)(3) = 0 - 3 + 3 = 0
$$

Both dot products equal $0$, confirming $(u \times v) \perp u$ and $(u \times v) \perp v$.

### 3. Computing $v \times u$ and Comparison

By anticommutativity of the cross product ($v \times u = -(u \times v)$):
$$
v \times u = \det \begin{pmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 0 & 1 & 3 \\ 1 & 2 & 0 \end{pmatrix} = \big((1)(0) - (3)(2)\big)\mathbf{i} - \big((0)(0) - (3)(1)\big)\mathbf{j} + \big((0)(2) - (1)(1)\big)\mathbf{k} = (-6, 3, -1)
$$

Comparing $u \times v = (6, -3, 1)$ and $v \times u = (-6, 3, -1)$: they have the **same length** and lie along the **same line perpendicular to the plane of $u$ and $v$**, but point in **opposite orientations** ($v \times u = -(u \times v)$).

### Final Result

$$
u \times v = (6, -3, 1), \qquad v \times u = (-6, 3, -1) = -(u \times v), \qquad (u\times v)\cdot u = (u\times v)\cdot v = 0
$$