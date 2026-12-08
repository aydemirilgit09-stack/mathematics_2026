# Exercise 12: Intersection Line of Two Planes

## Question
### Given
Two planes:
$$
x+y+z=3,\qquad x-y+z=1.
$$

### Find
A parametric equation of the line that is the intersection of the two planes. Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

We are given the system of planes:
$$
\begin{cases}
x + y + z = 3 & (1) \\
x - y + z = 1 & (2)
\end{cases}
$$

### 1. Direction Vector via the System of Equations

Subtract equation (2) from equation (1):
$$
(x + y + z) - (x - y + z) = 3 - 1 \implies 2y = 2 \implies y = 1
$$

Substitute $y = 1$ into equation (1):
$$
x + 1 + z = 3 \implies x + z = 2
$$

Let $z = t$ ($t \in \mathbb{R}$), then $x = 2 - t$ and $y = 1$:
$$
(x, y, z) = (2 - t,\; 1,\; t) = (2, 1, 0) + t(-1, 0, 1)
$$

From this parametric form, a direction vector is $d_{\text{sys}} = (-1, 0, 1)$.

### 2. Direction Vector via Cross Product of Normal Vectors

The normal vectors of the planes are $n_1 = (1, 1, 1)$ and $n_2 = (1, -1, 1)$:
$$
d_{\text{cross}} = n_1 \times n_2 = (1, 1, 1) \times (1, -1, 1) =
\det \begin{pmatrix}
\mathbf{i} & \mathbf{j} & \mathbf{k} \\
1 & 1 & 1 \\
1 & -1 & 1
\end{pmatrix}
= (1 - (-1))\mathbf{i} - (1 - 1)\mathbf{j} + (-1 - 1)\mathbf{k} = (2, 0, -2)
$$

### 3. Comparison of the Results

We have:
$$
d_{\text{cross}} = (2, 0, -2) = -2(-1, 0, 1) = -2\,d_{\text{sys}}
$$

Both methods yield parallel (collinear) direction vectors pointing along the exact same line; $d_{\text{cross}}$ is simply $-2$ times $d_{\text{sys}}$.

### Final Result

$$
(x, y, z) = (2, 1, 0) + t(-1, 0, 1), \qquad d_{\text{sys}} = (-1, 0, 1), \qquad d_{\text{cross}} = (2, 0, -2) = -2d_{\text{sys}}
$$