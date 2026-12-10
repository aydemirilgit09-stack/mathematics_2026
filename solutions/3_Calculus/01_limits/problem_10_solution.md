# Exercise 10: Continuity of a Piecewise Function

## Question
### Given
The piecewise function:
$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2.
\end{cases}
$$

### Find
Find $a$ so that $f(x)$ is continuous at $x=2$, and explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

For $f(x)$ to be continuous at $x = 2$, the three quantities must all be equal:
$$
\lim_{x\to 2^-} f(x) = \lim_{x\to 2^+} f(x) = f(2).
$$

Compute each quantity:
1. **Left-hand limit ($x \to 2^-$):** Uses the formula $ax + 1$ for $x < 2$:
   $$
   \lim_{x\to 2^-} f(x) = \lim_{x\to 2^-} (ax + 1) = 2a + 1.
   $$
2. **Right-hand limit ($x \to 2^+$):** Uses the formula $x^2 - 1$ for $x > 2$:
   $$
   \lim_{x\to 2^+} f(x) = \lim_{x\to 2^+} (x^2 - 1) = 2^2 - 1 = 3.
   $$
3. **Function value at $x = 2$:** Uses the formula $x^2 - 1$ for $x \ge 2$:
   $$
   f(2) = 2^2 - 1 = 3.
   $$

**Comparison and solving for $a$:**
- Both the right-hand limit and the function value equal $3$: $\lim_{x\to 2^+} f(x) = f(2) = 3$.
- Matching the left-hand limit to this value requires:
  $$
  2a + 1 = 3 \implies 2a = 2 \implies a = 1.
  $$
- When $a = 1$, $\lim_{x\to 2^-} f(x) = 2(1) + 1 = 3$, so all three quantities agree and equal $3$.

### Final Result

$$
a = 1 \qquad \left(\lim_{x\to 2^-} f(x) = 3,\quad \lim_{x\to 2^+} f(x) = 3,\quad f(2) = 3\right)
$$