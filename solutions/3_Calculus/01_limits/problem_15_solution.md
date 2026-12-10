# Exercise 15: Observation Versus Proof

## Question
### Given
One sequence and one function chosen from this set:
- Sequence: $a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$ (from Exercise 1).
- Function: $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ as $x \to 3$ (from Exercise 7).

### Find
1. Compute several values of the sequence for increasingly large $n$.
2. Prepare a table of values of the function with arguments approaching $x = 3$ from the left and right.
3. Sketch the behavior of both objects.
4. Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

### 1. Sequence Values: $a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$

Evaluating $a_n$ for increasingly large $n$:

| $n$ | Numerator $4n^2 - 3n + 1$ | Denominator $2n^2 + 5n - 7$ | $a_n$ (approx.) |
| :--- | :--- | :--- | :--- |
| $10$ | $371$ | $243$ | $1.52675$ |
| $50$ | $9851$ | $5243$ | $1.87889$ |
| $100$ | $39701$ | $20493$ | $1.93730$ |
| $1000$ | $3997001$ | $2004993$ | $1.99352$ |
| $10000$ | $399970001$ | $200049993$ | $1.99935$ |

The numerical values steadily rise toward $2$.

### 2. Function Table: $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ around $x = 3$

| $x$ (Left: $x < 3$) | $f(x)$ | $x$ (Right: $x > 3$) | $f(x)$ |
| :--- | :--- | :--- | :--- |
| $2.5$ | $1.5000$ | $3.5$ | $2.5000$ |
| $2.9$ | $1.9000$ | $3.1$ | $2.1000$ |
| $2.99$ | $1.9900$ | $3.01$ | $2.0100$ |
| $2.999$ | $1.9990$ | $3.001$ | $2.0010$ |
| $2.9999$ | $1.9999$ | $3.0001$ | $2.0001$ |

As $x$ approaches $3$ from both sides, $f(x)$ approaches $2$ (even though $f(3)$ itself is undefined).

### 3. Sketches of Both Objects

**Sequence $a_n \to 2$ as $n \to \infty$:**

        a_n
      2 + - - - - - - - - - - - * - * - * -  (horizontal asymptote y = 2)
        |             *   *
      1 +     *   *
        | *
      0 +---+---+---+---+---+---+---+---+---> n
          1   5  10  20  50 100 500 1000

**Function $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ ($f(x) = x - 1$ for $x \neq 3$, hole at $(3, 2)$):**

          y
          |          /
        2 + . . . . o  <-- open circle (hole) at (3, 2)
          |        /.
        1 +       / .
          |      /  .
    ------+-----/---+--------- x
          |    1    3
       -1 +   /

### 4. Observation Versus Analytical Proof

- **Comparison with analytical results:**
  - In Exercise 1, algebraic simplification gives $\lim_{n\to\infty} a_n = \lim_{n\to\infty}\frac{4 - 3/n + 1/n^2}{2 + 5/n - 7/n^2} = 2$, matching the trend in the sequence table.
  - In Exercise 7, factoring gives $\frac{(x-1)(x-3)}{x-3} = x - 1$ for $x \neq 3$, so $\lim_{x\to 3} f(x) = 2$, matching the left- and right-hand table values.
- **Why finite calculations or a sketch do not constitute a proof:**
  1. **Infinitely many untested points:** Any table tests only finitely many values of $n$ or $x$. Between tested points (e.g., for $0 < |x - 3| < 10^{-10}$) or beyond the largest tested $n$, a function or sequence could oscillate wildly, jump, or diverge without appearing in the table.
  2. **Limited precision and resolution:** Numerical rounding can hide tiny discrepancies (e.g., a true limit of $2.00000001$ looks identical to $2$ at four decimal places), and a sketch only visualizes a finite window at finite resolution.
  3. **Definition of a limit:** Proving $\lim_{n\to\infty} a_n = L$ or $\lim_{x\to c} f(x) = L$ requires an algebraic/logical deduction (such as limit laws or an $\varepsilon$-$N$ / $\varepsilon$-$\delta$ argument) valid for **all** sufficiently large $n$ or **all** $x$ within a punctured neighborhood of $c$.

### Final Result

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} = 2, \qquad \lim_{x\to 3}\frac{x^2-4x+3}{x-3} = 2 \quad (\text{verified analytically beyond finite numerical tables})
$$