# Exercise 10: Projection of a Point onto a Plane

## Question
### Given
The point $P=(2,1,3)$ and the plane $\Pi: x + y + z = 3$ in $\mathbb{R}^3$.

### Find
Find the orthogonal projection $P'$ of $P$ onto $\Pi$, find the reflection $P''$ of $P$ across $\Pi$, and check that the midpoint of $PP''$ lies on $\Pi$.

## Solution

We are given $P=(2,1,3)$ and $\Pi: x + y + z = 3$, which has normal vector $\mathbf{n} = (1,1,1)$.

### 1. Orthogonal Projection $P'$ onto $\Pi$

Construct the line through $P$ parallel to the normal vector $\mathbf{n}=(1,1,1)$:
$$
L_{\perp}: (x,y,z) = (2, 1, 3) + t(1, 1, 1) = (2 + t,\; 1 + t,\; 3 + t)
$$

Find where $L_{\perp}$ intersects $\Pi: x + y + z = 3$:
$$
(2 + t) + (1 + t) + (3 + t) = 3 \implies 6 + 3t = 3 \implies 3t = -3 \implies t = -1
$$

Substitute $t = -1$ into $L_{\perp}$ to obtain the orthogonal projection $P'$:
$$
P' = (2 - 1,\; 1 - 1,\; 3 - 1) = (1, 0, 2)
$$

### 2. Reflection $P''$ Across $\Pi$

Since $P'$ is the midpoint of $P$ and its reflection $P''$, we have $\overrightarrow{PP''} = 2\overrightarrow{PP'}$ (corresponding to $t = -2$):
$$
P'' = 2P' - P = 2(1, 0, 2) - (2, 1, 3) = (2 - 2,\; 0 - 1,\; 4 - 3) = (0, -1, 1)
$$

### 3. Midpoint Verification

Compute the midpoint $M$ of the segment $PP''$:
$$
M = \frac{P + P''}{2} = \left(\frac{2 + 0}{2},\; \frac{1 + (-1)}{2},\; \frac{3 + 1}{2}\right) = (1, 0, 2) = P'
$$

Check that $M = (1,0,2)$ satisfies the plane equation $x + y + z = 3$:
$$
1 + 0 + 2 = 3 \quad \text{(satisfied)}
$$

### Final Result

$$
P' = (1, 0, 2), \qquad P'' = (0, -1, 1), \qquad \text{Midpoint } M = (1, 0, 2) \in \Pi
$$