# Exercise 2: A Line in Space

## Question
### Given
The line in $\mathbb{R}^3$:
$$
L: (x,y,z) = (2,-1,3) + t(1,2,-2), \qquad t \in \mathbb{R}.
$$

### Find
State a point on $L$ and its direction vector, check whether $P=(4,3,-1)$ lies on $L$, and find the point corresponding to $t=-1$.

## Solution

We are given $L: (x,y,z) = (2,-1,3) + t(1,2,-2)$.

### 1. Base Point and Direction Vector

Reading directly from the vector form $\mathbf{r}(t) = \mathbf{p}_0 + t\mathbf{v}$:
- **Point on the line:** $P_0 = (2, -1, 3)$ (at $t = 0$).
- **Direction vector:** $\mathbf{v} = (1, 2, -2)$.

### 2. Checking Whether $P=(4,3,-1)$ Lies on $L$

Set $(x,y,z) = (4,3,-1)$ and solve for a common parameter $t$:
$$
\begin{cases} 2 + t = 4 \implies t = 2, \\ -1 + 2t = 3 \implies 2t = 4 \implies t = 2, \\ 3 - 2t = -1 \implies -2t = -4 \implies t = 2. \end{cases}
$$

Since all three coordinates yield the exact same parameter value $t = 2$, the point $P=(4,3,-1)$ **lies on $L$**.

### 3. Point Corresponding to $t = -1$

Substitute $t = -1$ into the equation of $L$:
$$
(x,y,z) = (2, -1, 3) + (-1)(1, 2, -2) = (2 - 1,\; -1 - 2,\; 3 + 2) = (1, -3, 5)
$$

### Final Result

$$
P_0 = (2,-1,3), \qquad \mathbf{v} = (1,2,-2), \qquad P=(4,3,-1) \in L \text{ ($t=2$)}, \qquad Q_{t=-1} = (1,-3,5)
$$