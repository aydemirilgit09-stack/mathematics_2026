# Exercise 6: Angle Between Planes

## Question
### Given
The planes in $\mathbb{R}^3$:
$$\Pi_1: x + y + z = 1, \qquad \Pi_2: x - y = 2.$$

### Find
Use the normal vectors to decide whether $\Pi_1$ and $\Pi_2$ are parallel. If not, compute the angle between them and explain why the normal vectors alone determine this angle.

## Solution

We are given $\Pi_1: x + y + z = 1$ and $\Pi_2: x - y = 2$.

### 1. Normal Vectors and Parallelism Check

Read the normal vectors from the coefficients of $x, y, z$:
$$\mathbf{n}_1 = (1, 1, 1), \qquad \mathbf{n}_2 = (1, -1, 0)$$

Since the third component of $\mathbf{n}_2$ is $0$ while that of $\mathbf{n}_1$ is $1$, $\mathbf{n}_1$ is not a scalar multiple of $\mathbf{n}_2$. Hence, $\Pi_1$ and $\Pi_2$ are **not parallel** (they intersect along a line).

### 2. Angle Between the Planes

The angle $\theta \in [0, \frac{\pi}{2}]$ between two planes equals the acute (or right) angle between their normal vectors:
$$\mathbf{n}_1 \cdot \mathbf{n}_2 = (1)(1) + (1)(-1) + (1)(0) = 1 - 1 + 0 = 0$$

Since $\mathbf{n}_1 \cdot \mathbf{n}_2 = 0$:
$$\cos\theta = \frac{\vert{}\mathbf{n}_1 \cdot \mathbf{n}_2\vert{}}{\Vert{}\mathbf{n}_1\Vert{}\,\Vert{}\mathbf{n}_2\Vert{}} = 0 \implies \theta = \frac{\pi}{2} = 90^\circ$$

Thus, the two planes are **perpendicular** ($\Pi_1 \perp \Pi_2$).

### 3. Why Normal Vectors Alone Suffice

Rotating any plane in space rotates its normal vector by the exact same angle. Because the normal vector is rigidly perpendicular to every direction in its plane, the dihedral angle between the two planes is identical to the angle between $\mathbf{n}_1$ and $\mathbf{n}_2$ (up to choosing the acute angle via $\vert{}\mathbf{n}_1 \cdot \mathbf{n}_2\vert{}$).

### Final Result

$$\mathbf{n}_1 = (1,1,1), \qquad \mathbf{n}_2 = (1,-1,0), \qquad \mathbf{n}_1 \cdot \mathbf{n}_2 = 0 \implies \theta = 90^\circ \text{ (perpendicular planes)}$$