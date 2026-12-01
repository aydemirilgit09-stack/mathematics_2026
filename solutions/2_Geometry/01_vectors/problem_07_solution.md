# Exercise 7: Linear Dependence Without Heavy Computation

## Question
### Given
The vectors $u=(1,2,3)$, $v=(2,4,6)$, and $w=(0,1,1)$ in $\mathbb{R}^3$.

### Find
Identify a specific relation between $u$ and $v$, decide whether the three vectors can be linearly independent, and explain why no long calculation is needed.

## Solution

We are given $u=(1,2,3)$, $v=(2,4,6)$, and $w=(0,1,1)$.

### 1. Relation Between $u$ and $v$

Multiplying $u$ by $2$ gives $v$ directly:
$$
v = 2u
$$

### 2. Linear Dependence Without Long Computation

Any set of vectors containing a vector that is a scalar multiple of another vector in the set is **linearly dependent**. Specifically:
$$
-2u + v + 0w = 0
$$
with a nontrivial coefficient ($-2 \neq 0$ or $1 \neq 0$). Because $v = 2u$ is immediately visible by inspection, row reduction or determinant calculation is unnecessary.

### Final Result

$$
v = 2u \implies \{u, v, w\} \text{ is linearly dependent}
$$