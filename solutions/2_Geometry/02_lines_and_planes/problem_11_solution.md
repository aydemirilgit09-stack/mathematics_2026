# Exercise 11: Plane Containing a Line and a Point

## Question
### Given
The line $L:(x,y,z)=(1,0,2)+t(1,1,-1)$ and the point $P=(0,2,1)$.

### Find
The equation of the plane containing $L$ and $P$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

We are given point $A=(1,0,2)$ and direction vector $d_1=(1,1,-1)$ on $L$, and point $P=(0,2,1)$.

### 1. Two Independent Vectors in the Plane and Normal Vector

A first vector in the plane is the direction of $L$:
$$
d_1 = (1, 1, -1)
$$

A second vector in the plane connects $A$ to $P$:
$$
d_2 = P - A = (0 - 1,\; 2 - 0,\; 1 - 2) = (-1, 2, -1)
$$

Compute the normal vector $n = d_1 \times d_2$:
$$
n = (1, 1, -1) \times (-1, 2, -1) =
\det \begin{pmatrix}
\mathbf{i} & \mathbf{j} & \mathbf{k} \\
1 & 1 & -1 \\
-1 & 2 & -1
\end{pmatrix}
= (-1 - (-2))\mathbf{i} - (-1 - 1)\mathbf{j} + (2 - (-1))\mathbf{k} = (1, 2, 3)
$$

### 2. Equation of the Plane

Using $n=(1,2,3)$ and $A=(1,0,2)$:
$$
1(x - 1) + 2(y - 0) + 3(z - 2) = 0 \implies x + 2y + 3z - 7 = 0
$$

### 3. Verification for Point $P$ and the Entire Line $L$

- **For point $P=(0,2,1)$:**
$$
0 + 2(2) + 3(1) - 7 = 4 + 3 - 7 = 0 \quad \checkmark
$$
- **For any point on $L$, $(x,y,z) = (1+t, t, 2-t)$:**
$$
(1 + t) + 2(t) + 3(2 - t) - 7 = 1 + t + 2t + 6 - 3t - 7 = 0 \quad \text{for all } t \in \mathbb{R} \quad \checkmark
$$

### Final Result

$$
n = (1, 2, 3), \qquad x + 2y + 3z - 7 = 0
$$