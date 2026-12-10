# Exercise 5: The Classical Limit Leading to the Number $e$

## Question
### Given
The sequence:
$$
a_n = \left(1 + \frac{1}{n}\right)^n.
$$

### Find
Compute $\lim_{n\to\infty}\left(1+\frac1n\right)^n$, calculate several values for increasing $n$, compare the observed behavior with the value of the limit, and explain why a few values do not constitute a proof.

## Solution

### 1. Analytical Value of the Limit

By the classical definition of Euler's number $e$:
$$
\lim_{n\to\infty}\left(1 + \frac{1}{n}\right)^n = e \approx 2.718281828\ldots
$$

### 2. Numerical Values for Increasing $n$

Evaluating $a_n = \left(1 + \frac{1}{n}\right)^n$ for increasing values of $n$:

| $n$ | Expression | Approximate Value |
| :--- | :--- | :--- |
| $1$ | $(1 + 1)^1$ | $2.00000$ |
| $2$ | $(1 + 0.5)^2$ | $2.25000$ |
| $10$ | $(1 + 0.1)^{10}$ | $2.59374$ |
| $100$ | $(1 + 0.01)^{100}$ | $2.70481$ |
| $1000$ | $(1 + 0.001)^{1000}$ | $2.71692$ |
| $10000$ | $(1 + 0.0001)^{10000}$ | $2.71815$ |

### 3. Comparison and Why Finite Calculations Are Not a Proof

- **Comparison:** The terms $a_n$ increase steadily as $n$ grows, approaching $e \approx 2.71828$ from below. The increments become smaller and smaller as $n$ increases.
- **Why a few values do not constitute a proof:**
  - A limit describes the behavior of $a_n$ for **all** sufficiently large $n \to \infty$, whereas computing finitely many values only checks a tiny initial segment of the sequence.
  - From finite data alone, one cannot rule out that the sequence might stop increasing, oscillate, or converge to a slightly different number (such as $2.7183$) for huge $n$ (e.g., $n > 10^{100}$). A rigorous proof requires showing mathematically that the sequence is strictly increasing and bounded above (monotone convergence theorem).

### Final Result

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e \approx 2.71828
$$