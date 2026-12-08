# Exercise 14: Contrast: Intersection and Parallelism

## Question
### Given
Point $P=(0,0,1)$, direction vectors $v_1=(2,1,-1)$ and $v_2=(2,1,0)$, and the plane $\Pi: z=0$.

### Find
For each line through $P$ with direction $v_1$ or $v_2$, analyze its position relative to $z=0$. For the intersecting line, find the intersection point; for the parallel line, explain how to recognize parallelism without solving an equation.

## Solution

We are given $P=(0,0,1)$, $v_1=(2,1,-1)$, $v_2=(2,1,0)$, and plane $\Pi: z=0$ (whose normal vector is $n=(0,0,1)$).

### 1. Line $L_1$ with Direction $v_1=(2,1,-1)$

The parametric equation of $L_1$ is:
$$
L_1: (x, y, z) = (0, 0, 1) + t(2, 1, -1) = (2t,\; t,\; 1 - t)
$$

Since $n \cdot v_1 = (0,0,1) \cdot (2,1,-1) = -1 \neq 0$, $L_1$ **intersects** the plane $z=0$ at a single point. Setting $z = 0$:
$$
1 - t = 0 \implies t = 1 \implies Q_1 = (2, 1, 0)
$$

### 2. Line $L_2$ with Direction $v_2=(2,1,0)$

The parametric equation of $L_2$ is:
$$
L_2: (x, y, z) = (0, 0, 1) + s(2, 1, 0) = (2s,\; s,\; 1)
$$

### 3. Recognizing Parallelism of $L_2$ Without Solving an Equation

- The $z$-component of $v_2=(2,1,0)$ is **$0$** (equivalently, $n \cdot v_2 = 0$), so moving along $L_2$ never changes the $z$-coordinate.
- The starting point $P=(0,0,1)$ has $z = 1 \neq 0$, so $P$ does not lie on $z=0$.

Therefore, $L_2$ stays at constant height $z=1$ and is **strictly parallel** to $z=0$ with no intersection.

### Final Result

$$
L_1 \cap \{z=0\} = \{(2, 1, 0)\}, \qquad L_2 \parallel \{z=0\} \text{ (disjoint, since } z_2(s) \equiv 1 \neq 0\text{)}
$$