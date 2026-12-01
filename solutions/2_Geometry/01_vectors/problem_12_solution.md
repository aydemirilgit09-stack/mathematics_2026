# Exercise 12: A Normal Vector to a Plane

## Question
### Given
The non-collinear points $A=(1,0,2)$, $B=(2,1,0)$, and $C=(0,3,1)$ in $\mathbb{R}^3$.

### Find
Construct two vectors lying in the plane, find a vector $n$ perpendicular to both, and check the perpendicularity using dot products.

## Solution

We are given $A=(1,0,2)$, $B=(2,1,0)$, and $C=(0,3,1)$.

### 1. Two Direction Vectors in the Plane

Form $\overrightarrow{AB}$ and $\overrightarrow{AC}$ lying in the plane passing through $A, B, C$:
$$
\overrightarrow{AB} = B - A = (2 - 1,\; 1 - 0,\; 0 - 2) = (1, 1, -2)
$$
$$
\overrightarrow{AC} = C - A = (0 - 1,\; 3 - 0,\; 1 - 2) = (-1, 3, -1)
$$

### 2. Normal Vector via Cross Product

Compute $n = \overrightarrow{AB} \times \overrightarrow{AC}$:
$$
n = \det \begin{pmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 1 & -2 \\ -1 & 3 & -1 \end{pmatrix} = \big((1)(-1) - (-2)(3)\big)\mathbf{i} - \big((1)(-1) - (-2)(-1)\big)\mathbf{j} + \big((1)(3) - (1)(-1)\big)\mathbf{k}
$$
$$
n = (-1 + 6)\mathbf{i} - (-1 - 2)\mathbf{j} + (3 + 1)\mathbf{k} = (5, 3, 4)
$$

### 3. Perpendicularity Check via Dot Products

Verify that $n = (5, 3, 4)$ is orthogonal to both $\overrightarrow{AB}$ and $\overrightarrow{AC}$:
$$
n \cdot \overrightarrow{AB} = (5)(1) + (3)(1) + (4)(-2) = 5 + 3 - 8 = 0
$$
$$
n \cdot \overrightarrow{AC} = (5)(-1) + (3)(3) + (4)(-1) = -5 + 9 - 4 = 0
$$

Since both dot products are zero and $\overrightarrow{AB}, \overrightarrow{AC}$ are non-parallel, $n = (5, 3, 4)$ is perpendicular to every vector in the plane (a **normal vector** to the plane).

### Final Result

$$
\overrightarrow{AB} = (1, 1, -2), \qquad \overrightarrow{AC} = (-1, 3, -1), \qquad n = (5, 3, 4)
$$