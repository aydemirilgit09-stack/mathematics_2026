# Exercise 13: Closest Point on a Plane

## Question
### Given
Plane $\Pi: x+2y+2z=4$ and point $P=(3,0,0)$.

### Find
The point $Q$ on $\Pi$ closest to $P$. Give the distance and check that the segment joining $P$ and $Q$ is perpendicular to $\Pi$.

## Solution

We are given $P=(3,0,0)$ and plane $\Pi: x + 2y + 2z = 4$ with normal vector $n = (1, 2, 2)$.

### 1. Closest Point $Q$ (Orthogonal Projection)

The line through $P$ in the direction of $n$ is:
$$
r(t) = (3, 0, 0) + t(1, 2, 2) = (3 + t,\; 2t,\; 2t)
$$

Substitute into $x + 2y + 2z = 4$:
$$
(3 + t) + 2(2t) + 2(2t) = 4 \implies 3 + 9t = 4 \implies 9t = 1 \implies t = \frac{1}{9}
$$

Thus, the closest point on $\Pi$ is:
$$
Q = \left(3 + \frac{1}{9},\; \frac{2}{9},\; \frac{2}{9}\right) = \left(\frac{28}{9},\; \frac{2}{9},\; \frac{2}{9}\right)
$$

### 2. Distance from $P$ to $\Pi$

Using $\|n\| = \sqrt{1^2 + 2^2 + 2^2} = \sqrt{9} = 3$:
$$
d(P, \Pi) = \|Q - P\| = |t|\,\|n\| = \frac{1}{9} \cdot 3 = \frac{1}{3}
$$

### 3. Perpendicularity Check

The segment vector from $P$ to $Q$ is:
$$
\overrightarrow{PQ} = Q - P = \left(-\frac{1}{9},\; \frac{2}{9},\; \frac{2}{9}\right) = \frac{1}{9}(-1, 2, 2)
$$

Since $\overrightarrow{PQ}$ is a scalar multiple of the normal vector $n = (1, 2, 2)$, it is parallel to $n$ and therefore **perpendicular to the plane $\Pi$**.

### Final Result

$$
Q = \left(\frac{28}{9},\; \frac{2}{9},\; \frac{2}{9}\right), \qquad d(P, \Pi) = \frac{1}{3}, \qquad \overrightarrow{PQ} \parallel n \implies \overrightarrow{PQ} \perp \Pi
$$