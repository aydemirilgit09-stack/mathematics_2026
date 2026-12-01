# Exercise 11: Decomposition into Parallel and Perpendicular Components

## Question
### Given
The vector $u=(3,4)$ and the direction vector $v=(1,2)$ in $\mathbb{R}^2$.

### Find
Decompose $u$ into components $u_{\parallel}$ (parallel to $v$) and $u_{\perp}$ (perpendicular to $v$). Check that $u = u_{\parallel} + u_{\perp}$ and $u_{\perp} \cdot v = 0$, and explain why these are two independent checks of correctness.

## Solution

We are given $u=(3,4)$ and $v=(1,2)$.

### 1. Parallel Component $u_{\parallel}$ (Orthogonal Projection)

Using the projection formula $u_{\parallel} = \mathrm{proj}_v\,u = \frac{u \cdot v}{\|v\|^2} v$:
$$
u \cdot v = (3)(1) + (4)(2) = 3 + 8 = 11
$$
$$
\|v\|^2 = 1^2 + 2^2 = 5
$$
$$
u_{\parallel} = \frac{11}{5}(1, 2) = \left(\frac{11}{5}, \frac{22}{5}\right)
$$

### 2. Perpendicular Component $u_{\perp}$

Subtracting $u_{\parallel}$ from $u$:
$$
u_{\perp} = u - u_{\parallel} = (3, 4) - \left(\frac{11}{5}, \frac{22}{5}\right) = \left(\frac{15 - 11}{5},\; \frac{20 - 22}{5}\right) = \left(\frac{4}{5}, -\frac{2}{5}\right)
$$

### 3. Two Independent Verification Checks

1. **Reconstruction Check ($u = u_{\parallel} + u_{\perp}$):**
$$
u_{\parallel} + u_{\perp} = \left(\frac{11}{5}, \frac{22}{5}\right) + \left(\frac{4}{5}, -\frac{2}{5}\right) = \left(\frac{15}{5}, \frac{20}{5}\right) = (3, 4) = u
$$

2. **Orthogonality Check ($u_{\perp} \cdot v = 0$):**
$$
u_{\perp} \cdot v = \left(\frac{4}{5}\right)(1) + \left(-\frac{2}{5}\right)(2) = \frac{4}{5} - \frac{4}{5} = 0
$$

- **Why they are independent:** Many pairs of vectors add up to $u$ without being orthogonal to $v$ (e.g., $(2,4) + (1,0) = (3,4)$), and many vectors are orthogonal to $v$ without summing with $u_{\parallel}$ to give $u$ (e.g., any nonzero multiple of $u_{\perp}$). Only when **both** conditions hold simultaneously (along with $u_{\parallel}$ being a scalar multiple of $v$) is the orthogonal decomposition uniquely verified.

### Final Result

$$
u_{\parallel} = \left(\frac{11}{5}, \frac{22}{5}\right), \qquad u_{\perp} = \left(\frac{4}{5}, -\frac{2}{5}\right), \qquad u_{\parallel} + u_{\perp} = (3,4), \qquad u_{\perp}\cdot v = 0
$$