# Exercise 4: Powers and Oscillation

## Question
### Given
Four sequences:
$$
a_n = \left(\frac{2}{3}\right)^n, \qquad b_n = \left(\frac{3}{2}\right)^n, \qquad c_n = (-1)^n, \qquad d_n = \frac{(-1)^n}{n}.
$$

### Find
For each sequence, analyze and describe the type of behavior as $n \to \infty$ and justify your answer.

## Solution

### 1. $a_n = \left(\frac{2}{3}\right)^n$ — Monotone Convergence to $0$

- **Behavior:** **Converges** to $0$ monotonically (decreasing).
- **Justification:** This is a geometric sequence $r^n$ with base $r = \frac{2}{3}$. Since $0 < \frac{2}{3} < 1$, multiplying repeatedly by $\frac{2}{3}$ shrinks the terms toward $0$, so $\lim_{n\to\infty}\left(\frac{2}{3}\right)^n = 0$.

### 2. $b_n = \left(\frac{3}{2}\right)^n$ — Monotone Divergence to $+\infty$

- **Behavior:** **Diverges** to $+\infty$ (unbounded above, strictly increasing).
- **Justification:** This is a geometric sequence $r^n$ with base $r = \frac{3}{2} = 1.5 > 1$. Each step increases the term by $50\%$, so the terms grow without bound: $\lim_{n\to\infty}\left(\frac{3}{2}\right)^n = +\infty$.

### 3. $c_n = (-1)^n$ — Bounded Oscillation (Divergent)

- **Behavior:** **Diverges by bounded oscillation** between $-1$ and $1$.
- **Justification:** For even indices ($n = 2k$), $c_{2k} = 1$; for odd indices ($n = 2k+1$), $c_{2k+1} = -1$. Because two subsequences converge to different limits ($1 \neq -1$), the sequence cannot approach a single value, even though all terms satisfy $-1 \le c_n \le 1$.

### 4. $d_n = \frac{(-1)^n}{n}$ — Damped Oscillation (Convergent to $0$)

- **Behavior:** **Converges** to $0$ while alternating in sign (damped oscillation).
- **Justification:** For every $n \ge 1$, we have:
  $$
  -\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}.
  $$
  Since $\lim_{n\to\infty}\left(-\frac{1}{n}\right) = 0$ and $\lim_{n\to\infty}\frac{1}{n} = 0$, the **Squeeze Theorem** implies $\lim_{n\to\infty}\frac{(-1)^n}{n} = 0$. Thus, sign oscillation does not prevent convergence when the amplitude shrinks to $0$.

### Final Result

$$
\begin{aligned}
\left(\frac{2}{3}\right)^n &: \text{ Converges to } 0 \\
\left(\frac{3}{2}\right)^n &: \text{ Diverges to } +\infty \\
(-1)^n &: \text{ Diverges (bounded oscillation between } -1 \text{ and } 1\text{)} \\
\frac{(-1)^n}{n} &: \text{ Converges to } 0 \text{ (damped oscillation)}
\end{aligned}
$$