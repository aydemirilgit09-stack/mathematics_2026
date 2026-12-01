# Exercise 3: Vector Normalization

## Question
### Given
The vector $v=(3,4)$ in $\mathbb{R}^2$.

### Find
Find a unit vector $e$ with the same direction and orientation. Check that $\|e\|=1$, reconstruct $v$ in the form $v=\|v\|e$, and explain what changes during normalization and what remains unchanged.

## Solution

We are given $v=(3,4)$.

### 1. Norm of $v$ and Unit Vector $e$

First compute the length of $v$:
$$
\|v\| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5
$$

Divide $v$ by its length $\|v\|$ to obtain the unit vector $e = \frac{v}{\|v\|}$:
$$
e = \frac{1}{5}(3, 4) = \left(\frac{3}{5}, \frac{4}{5}\right)
$$

### 2. Norm Check and Reconstruction

Check that $\|e\| = 1$:
$$
\|e\| = \sqrt{\left(\frac{3}{5}\right)^2 + \left(\frac{4}{5}\right)^2} = \sqrt{\frac{9}{25} + \frac{16}{25}} = \sqrt{\frac{25}{25}} = 1
$$

Reconstruct $v = \|v\|e$:
$$
\|v\|e = 5 \cdot \left(\frac{3}{5}, \frac{4}{5}\right) = (3, 4) = v
$$

### 3. What Changes vs. What Stays the Same

- **Changes:** The **magnitude (length)** changes from $5$ to $1$ (scaling by a positive scalar $\frac{1}{5}$).
- **Unchanged:** The **direction and orientation** remain identical because $\frac{1}{\|v\|} > 0$.

### Final Result

$$
e = \left(\frac{3}{5}, \frac{4}{5}\right), \qquad \|e\| = 1, \qquad 5\left(\frac{3}{5}, \frac{4}{5}\right) = (3,4)
$$