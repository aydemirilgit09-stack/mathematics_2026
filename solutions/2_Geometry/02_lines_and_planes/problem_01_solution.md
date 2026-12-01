# Exercise 1: Line Through Two Points

## Question
### Given
The points $A=(1,2)$ and $B=(4,-1)$ in $\mathbb{R}^2$.

### Find
Find the equation of the line through $A$ and $B$ in parametric and general form. Identify a direction vector and an example of a normal vector, and check that both points satisfy the obtained equation.

## Solution

We are given $A=(1,2)$ and $B=(4,-1)$.

### 1. Direction Vector and Parametric Form

Construct the direction vector $\mathbf{v} = \overrightarrow{AB}$:
$$
\mathbf{v} = B - A = (4 - 1,\; -1 - 2) = (3, -3)
$$

Using $A=(1,2)$ as the base point and $\mathbf{v}=(3,-3)$ as the direction vector, the parametric equation of the line is:
$$
(x, y) = (1, 2) + t(3, -3) \iff \begin{cases} x = 1 + 3t, \\ y = 2 - 3t, \end{cases} \quad t \in \mathbb{R}
$$

### 2. General Form and Normal Vector

Eliminate the parameter $t$ by adding the two parametric equations:
$$
x + y = (1 + 3t) + (2 - 3t) = 3 \implies x + y - 3 = 0
$$

From the general form $Ax + By + C = 0$, the coefficients $(A, B)$ form a normal vector perpendicular to the line:
$$
\mathbf{n} = (1, 1)
$$
(Indeed, $\mathbf{n} \cdot \mathbf{v} = (1)(3) + (1)(-3) = 0$.)

### 3. Verification on Points $A$ and $B$

- **Point $A=(1,2)$:** $1 + 2 - 3 = 0$ (satisfied; corresponds to $t = 0$).
- **Point $B=(4,-1)$:** $4 + (-1) - 3 = 0$ (satisfied; corresponds to $t = 1$).

### Final Result

$$
\text{Parametric: } \begin{cases} x = 1 + 3t, \\ y = 2 - 3t, \end{cases} \quad \text{General: } x + y - 3 = 0, \quad \mathbf{v} = (3, -3), \quad \mathbf{n} = (1, 1)
$$