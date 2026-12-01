# Exercise 8: Linear Combination and Checking the Result

## Question
### Given
The vectors $u=(1,1)$, $v=(2,-1)$, and $w=(5,1)$ in $\mathbb{R}^2$.

### Find
Check whether $w = au + bv$. If so, find $a$ and $b$, reconstruct $w$, and explain the geometric meaning of the existence of such coefficients.

## Solution

We are given $u=(1,1)$, $v=(2,-1)$, and $w=(5,1)$.

### 1. Setting Up and Solving the System for $a$ and $b$

Write $w = au + bv$ componentwise:
$$
a(1, 1) + b(2, -1) = (5, 1) \implies \begin{cases} a + 2b = 5, \\ a - b = 1. \end{cases}
$$

Subtract the second equation from the first:
$$
(a + 2b) - (a - b) = 5 - 1 \implies 3b = 4 \implies b = \frac{4}{3}
$$

Substitute $b = \frac{4}{3}$ into $a - b = 1$:
$$
a = 1 + \frac{4}{3} = \frac{7}{3}
$$

### 2. Reconstruction and Geometric Meaning

Reconstruct $w$ using $a = \frac{7}{3}$ and $b = \frac{4}{3}$:
$$
\frac{7}{3}(1, 1) + \frac{4}{3}(2, -1) = \left(\frac{7 + 8}{3},\; \frac{7 - 4}{3}\right) = \left(\frac{15}{3},\; \frac{3}{3}\right) = (5, 1) = w
$$

Geometrically, because $u$ and $v$ are not parallel (they span $\mathbb{R}^2$), $w$ lies in the plane they span and can be reached by moving $\frac{7}{3}$ units along $u$ and $\frac{4}{3}$ units along $v$ (forming the diagonal of a scaled parallelogram with sides $\frac{7}{3}u$ and $\frac{4}{3}v$).

### Final Result

$$
a = \frac{7}{3}, \qquad b = \frac{4}{3}, \qquad \frac{7}{3}(1,1) + \frac{4}{3}(2,-1) = (5,1)
$$