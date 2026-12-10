# Exercise 7: Limit at a Point and Canceling a Factor

## Question
### Given
The limit expression:
$$
\lim_{x\to 3}\frac{x^2 - 4x + 3}{x - 3}.
$$

### Find
Compute $\lim_{x\to3}\frac{x^2-4x+3}{x-3}$ and explain why the value of the function at $x=3$ is not needed to compute the limit.

## Solution

Factor the quadratic numerator:
$$
x^2 - 4x + 3 = (x - 1)(x - 3).
$$

For $x \neq 3$, the factor $(x - 3)$ is nonzero and can be canceled:
$$
\frac{x^2 - 4x + 3}{x - 3} = \frac{(x - 1)(x - 3)}{x - 3} = x - 1 \qquad (x \neq 3).
$$

Since $\frac{x^2 - 4x + 3}{x - 3}$ agrees with $x - 1$ for all $x \neq 3$, taking the limit as $x \to 3$ gives:
$$
\lim_{x\to 3}\frac{x^2 - 4x + 3}{x - 3} = \lim_{x\to 3}(x - 1) = 3 - 1 = 2.
$$

**Why $f(3)$ is not needed:**
- By definition, $\lim_{x\to c} f(x)$ describes the behavior of $f(x)$ for $x$ **arbitrarily close to $c$ but not equal to $c$** ($0 < |x - c| < \delta$).
- Here $f(3)$ is undefined (giving $\frac{0}{0}$), yet the limit still exists and equals $2$ because values near $x = 3$ approach $2$. Even when $f(c)$ is defined, it does not have to equal the limit.

### Final Result

$$
\lim_{x\to 3}\frac{x^2 - 4x + 3}{x - 3} = 2
$$