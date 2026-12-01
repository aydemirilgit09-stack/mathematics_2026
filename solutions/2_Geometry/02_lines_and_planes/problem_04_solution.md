# Exercise 4: Plane Through Three Points

## Question
### Given
The points $A=(1,0,0)$, $B=(0,1,0)$, and $C=(0,0,1)$ in $\mathbb{R}^3$.

### Find
Construct two vectors lying in the plane, use the cross product to find a normal vector, write the equation of the plane, and verify it on $A, B$, and $C$.

## Solution

We are given $A=(1,0,0)$, $B=(0,1,0)$, and $C=(0,0,1)$.

### 1. Two Direction Vectors in the Plane

$$
\overrightarrow{AB} = B - A = (-1, 1, 0), \qquad \overrightarrow{AC} = C - A = (-1, 0, 1)
$$

### 2. Normal Vector via Cross Product

Compute $n = \overrightarrow{AB} \times \overrightarrow{AC}$:
$$
n = \det \begin{pmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ -1 & 1 & 0 \\ -1 & 0 & 1 \end{pmatrix} = \big((1)(1) - (0)(0)\big)\mathbf{i} - \big((-1)(1) - (0)(-1)\big)\mathbf{j} + \big((-1)(0) - (1)(-1)\big)\mathbf{k} = (1, 1, 1)
$$

### 3. Equation of the Plane and Verification on All Three Points

Using $n=(1,1,1)$ and the point $A=(1,0,0)$ in $n \cdot (X - A) = 0$:
$$
1(x - 1) + 1(y - 0) + 1(z - 0) = 0 \implies x + y + z = 1
$$

Verify on $A, B,$ and $C$:
- **At $A=(1,0,0)$:** $1 + 0 + 0 = 1$ (satisfied).
- **At $B=(0,1,0)$:** $0 + 1 + 0 = 1$ (satisfied).
- **At $C=(0,0,1)$:** $0 + 0 + 1 = 1$ (satisfied).

### Final Result

$$
\overrightarrow{AB} = (-1,1,0), \quad \overrightarrow{AC} = (-1,0,1), \quad n = (1,1,1), \quad \text{Plane: } x + y + z = 1
$$