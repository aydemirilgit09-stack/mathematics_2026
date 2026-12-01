# Exercise 3: Plane Through a Point with a Given Normal Vector

## Question
### Given
The point $P=(1,-2,3)$ and the normal vector $n=(2,1,-1)$ in $\mathbb{R}^3$.

### Find
Find the equation of the plane through $P$ perpendicular to $n$. Check the result by substituting $P$, and explain the geometric role of the normal vector.

## Solution

We are given $P=(1,-2,3)$ and $n=(2,1,-1)$.

### 1. Point-Normal Equation of the Plane

A point $X=(x,y,z)$ lies on the plane if and only if $\overrightarrow{PX}$ is perpendicular to $n$, i.e., $n \cdot (X - P) = 0$:
$$
2(x - 1) + 1(y - (-2)) - 1(z - 3) = 0
$$
$$
2(x - 1) + (y + 2) - (z - 3) = 0
$$
$$
2x - 2 + y + 2 - z + 3 = 0 \implies 2x + y - z + 3 = 0
$$

### 2. Verification by Substitution and Role of the Normal Vector

- **Check at $P=(1,-2,3)$:**
$$
2(1) + (-2) - (3) + 3 = 2 - 2 - 3 + 3 = 0
$$
The equation holds.
- **Role of $n$:** The normal vector $n=(2,1,-1)$ fixes the **orientation (tilt)** of the plane in $\mathbb{R}^3$ by requiring every displacement vector lying in the plane to be orthogonal to $n$, while the point $P$ pins down the plane's exact position (determining the constant term $+3$).

### Final Result

$$
2x + y - z + 3 = 0 \quad (\text{or } 2x + y - z = -3)
$$