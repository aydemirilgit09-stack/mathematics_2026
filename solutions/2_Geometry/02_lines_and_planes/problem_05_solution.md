# Exercise 5: Relative Position of Two Lines

## Question
### Given
The lines in $\mathbb{R}^3$:
$$
L_1: (x,y,z) = (1,1,0) + t(1,2,1), \qquad L_2: (x,y,z) = (2,0,1) + s(0,1,-1).
$$

### Find
Determine whether $L_1$ and $L_2$ intersect, are parallel, or are skew. Give the intersection point if they intersect, and justify the classification.

## Solution

We are given $L_1$ with direction $\mathbf{v}_1 = (1,2,1)$ and $L_2$ with direction $\mathbf{v}_2 = (0,1,-1)$.

### 1. Parallelism Check

Compare the direction vectors $\mathbf{v}_1 = (1,2,1)$ and $\mathbf{v}_2 = (0,1,-1)$:
Since the first component of $\mathbf{v}_2$ is $0$ while that of $\mathbf{v}_1$ is $1$, there is no scalar $k$ such that $\mathbf{v}_1 = k\mathbf{v}_2$. Thus, $L_1$ and $L_2$ are **not parallel**.

### 2. Intersection Test

Equate the coordinates of $L_1(t)$ and $L_2(s)$:
$$
\begin{cases} 1 + t = 2, \\ 1 + 2t = s, \\ t = 1 - s. \end{cases}
$$

From the first equation, $t = 1$. Substitute $t = 1$ into the second equation:
$$
s = 1 + 2(1) = 3
$$

Check the third equation with $t = 1$ and $s = 3$:
$$
t = 1, \qquad 1 - s = 1 - 3 = -2 \neq 1
$$

The system is inconsistent, so $L_1$ and $L_2$ have **no intersection point**.

### 3. Classification Justification

Because $L_1$ and $L_2$ are neither parallel nor intersecting in $\mathbb{R}^3$, they are **skew lines**.

### Final Result

$$
\mathbf{v}_1 \nparallel \mathbf{v}_2 \text{ and } L_1 \cap L_2 = \emptyset \implies L_1 \text{ and } L_2 \text{ are skew lines}
$$