# Exercise 4: Dot Product and Perpendicularity

## Question
### Given
The vectors $u=(1,2,-1)$ and $v=(2,-1,3)$, and the vector $w=(2,-1,a)$.

### Find
Compute $u\cdot v$ and determine whether $u$ and $v$ are perpendicular. Find $a$ so that $w\perp u$, and check the result.

## Solution

We are given $u=(1,2,-1)$, $v=(2,-1,3)$, and $w=(2,-1,a)$.

### 1. Dot Product of $u$ and $v$ and Perpendicularity Test

Using the algebraic dot product formula $u\cdot v = u_1 v_1 + u_2 v_2 + u_3 v_3$:
$$
u \cdot v = (1)(2) + (2)(-1) + (-1)(3) = 2 - 2 - 3 = -3
$$

Since $u \cdot v = -3 \neq 0$, the vectors $u$ and $v$ are **not perpendicular**.

### 2. Finding $a$ for $w \perp u$

Two nonzero vectors are perpendicular if and only if their dot product is zero ($w \cdot u = 0$):
$$
w \cdot u = (2)(1) + (-1)(2) + (a)(-1) = 2 - 2 - a = -a
$$

Setting $-a = 0$ gives:
$$
a = 0
$$

### 3. Verification

For $a = 0$, we have $w = (2,-1,0)$:
$$
w \cdot u = (2)(1) + (-1)(2) + (0)(-1) = 2 - 2 + 0 = 0
$$

Since the dot product is $0$, $w = (2,-1,0)$ is indeed perpendicular to $u$.

### Final Result

$$
u \cdot v = -3 \neq 0 \text{ (not perpendicular)}, \qquad a = 0, \qquad w = (2,-1,0) \text{ satisfies } w \cdot u = 0
$$