# Exercise 7: A Line Relative to a Plane

## Question
### Given
The line $L: (x,y,z) = (1,1,0) + t(1,-1,0)$ and the plane $\Pi: x + y + z = 2$ in $\mathbb{R}^3$.

### Find
Determine whether $L$ intersects $\Pi$ at a single point, is parallel to $\Pi$ with no intersection, or lies entirely inside $\Pi$. Explain the role of the dot product $\mathbf{v} \cdot \mathbf{n}$.

## Solution

We are given $L$ with base point $P_0 = (1,1,0)$ and direction vector $\mathbf{v} = (1,-1,0)$, and $\Pi$ with normal vector $\mathbf{n} = (1,1,1)$.

### 1. Dot Product Test ($\mathbf{v} \cdot \mathbf{n}$)

Compute the dot product between the line's direction vector $\mathbf{v}$ and the plane's normal vector $\mathbf{n}$:
$$
\mathbf{v} \cdot \mathbf{n} = (1)(1) + (-1)(1) + (0)(1) = 1 - 1 + 0 = 0
$$

Because $\mathbf{v} \cdot \mathbf{n} = 0$, the direction of $L$ is perpendicular to $\mathbf{n}$, which means $L$ is **parallel to the plane $\Pi$** (either strictly parallel with no common points, or completely contained in $\Pi$).

### 2. Testing a Point of $L$ in $\Pi$

Substitute the base point $P_0 = (1,1,0)$ (at $t=0$) into the plane equation $x + y + z = 2$:
$$
1 + 1 + 0 = 2
$$

Since $P_0$ satisfies the plane equation and $L$ moves strictly along $\mathbf{v} \perp \mathbf{n}$, every point $(1+t, 1-t, 0)$ satisfies $(1+t) + (1-t) + 0 = 2$. Therefore, the line **$L$ lies entirely in the plane $\Pi$**.

### 3. Role of $\mathbf{v} \cdot \mathbf{n}$

- If $\mathbf{v} \cdot \mathbf{n} \neq 0$, the line is not parallel to the plane and must pierce it at **one unique point**.
- If $\mathbf{v} \cdot \mathbf{n} = 0$, the line's direction is tangent/parallel to the plane, reducing the problem to checking whether **any single point** of $L$ satisfies the plane equation.

### Final Result

$$
\mathbf{v} \cdot \mathbf{n} = 0 \text{ and } P_0(1,1,0) \in \Pi \implies L \subset \Pi \text{ (the line lies in the plane)}
$$