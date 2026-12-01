# Exercise 1: Vector Operations and Their Meaning

## Question
### Given
The vectors $u=(2,-1,3)$ and $v=(-1,4,2)$ in $\mathbb{R}^3$.

### Find
Compute $u+v$, $u-v$, and $3u-2v$. Verify that $(u+v)-v=u$, and explain geometrically what adding two vectors means.

## Solution

We are given $u=(2,-1,3)$ and $v=(-1,4,2)$.

### 1. Componentwise Vector Addition, Subtraction, and Scalar Multiplication

Using componentwise addition and subtraction, and scaling each component by a scalar:
$$
u + v = (2 + (-1),\; -1 + 4,\; 3 + 2) = (1, 3, 5)
$$
$$
u - v = (2 - (-1),\; -1 - 4,\; 3 - 2) = (3, -5, 1)
$$
$$
3u - 2v = 3(2,-1,3) - 2(-1,4,2) = (6,-3,9) - (-2,8,4) = (8, -11, 5)
$$

### 2. Verification of $(u+v)-v=u$

Subtracting $v$ componentwise from $u+v=(1,3,5)$:
$$
(u+v) - v = (1 - (-1),\; 3 - 4,\; 5 - 2) = (2, -1, 3) = u
$$

### 3. Geometric Interpretation

- **Vector addition ($u+v$):** Geometrically corresponds to placing the tail of $v$ at the head of $u$ (the **tip-to-tail / triangle rule**) or forming a **parallelogram** with $u$ and $v$ as adjacent sides starting from the same origin; the resulting vector points from the start to the opposite corner.
- **Verification:** Moving along $u$, then along $v$, and finally backward along $-v$ returns to the exact endpoint of $u$.

### Final Result

$$
u+v = (1, 3, 5), \qquad u-v = (3, -5, 1), \qquad 3u-2v = (8, -11, 5), \qquad (u+v)-v = (2,-1,3) = u
$$