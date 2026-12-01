# Exercise 13: Do Four Points Lie in One Plane?

## Question
### Given
The points $A=(0,0,0)$, $B=(1,2,0)$, $C=(0,1,1)$, and $D=(2,5,1)$ in $\mathbb{R}^3$.

### Find
1. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$.
2. Find $n = \overrightarrow{AB} \times \overrightarrow{AC}$.
3. Construct $\overrightarrow{AD}$ and check whether $\overrightarrow{AD} \cdot n = 0$.
4. Decide whether $D$ lies in the plane determined by $A, B, C$, and justify the criterion.

## Solution

We are given $A=(0,0,0)$, $B=(1,2,0)$, $C=(0,1,1)$, and $D=(2,5,1)$.

### 1. Vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$

Since $A=(0,0,0)$:
$$
\overrightarrow{AB} = B - A = (1, 2, 0), \qquad \overrightarrow{AC} = C - A = (0, 1, 1)
$$

### 2. Normal Vector $n = \overrightarrow{AB} \times \overrightarrow{AC}$

$$
n = \det \begin{pmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 2 & 0 \\ 0 & 1 & 1 \end{pmatrix} = \big((2)(1) - (0)(1)\big)\mathbf{i} - \big((1)(1) - (0)(0)\big)\mathbf{j} + \big((1)(1) - (2)(0)\big)\mathbf{k} = (2, -1, 1)
$$

### 3. Vector $\overrightarrow{AD}$ and Coplanarity Check $\overrightarrow{AD} \cdot n$

Construct $\overrightarrow{AD}$:
$$
\overrightarrow{AD} = D - A = (2, 5, 1)
$$

Compute the scalar triple product $\overrightarrow{AD} \cdot n$:
$$
\overrightarrow{AD} \cdot n = (2)(2) + (5)(-1) + (1)(1) = 4 - 5 + 1 = 0
$$

### 4. Conclusion and Geometric Criterion

- **Decision:** Yes, $D$ **lies in the plane** determined by $A, B, C$.
- **Justification:** Because $n = \overrightarrow{AB} \times \overrightarrow{AC} \neq (0,0,0)$ is perpendicular to the plane through $A, B, C$, a point $D$ lies in that same plane if and only if the displacement vector $\overrightarrow{AD}$ from $A$ to $D$ is orthogonal to the plane's normal vector $n$, i.e., $\overrightarrow{AD} \cdot n = 0$.

### Final Result

$$
\overrightarrow{AB} = (1,2,0), \quad \overrightarrow{AC} = (0,1,1), \quad n = (2,-1,1), \quad \overrightarrow{AD} \cdot n = 0 \implies A, B, C, D \text{ are coplanar}
$$