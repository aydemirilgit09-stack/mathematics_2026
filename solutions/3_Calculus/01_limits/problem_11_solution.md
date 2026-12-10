# Exercise 11: An n-th Root

## Question
### Given
The sequence:
$$a_n = \sqrt[n]{5^n + 2^n}.$$

### Find
Compute $\lim_{n\to\infty}\sqrt[n]{5^n+2^n}$, explain which term dominates, and explain why the transformation looks different from the case of a quotient of polynomials.

## Solution

Factor out the dominant exponential term $5^n$ inside the $n$-th root:
$$\sqrt[n]{5^n + 2^n} = \sqrt[n]{5^n\left(1 + \left(\frac{2}{5}\right)^n\right)} = 5 \cdot \sqrt[n]{1 + \left(\frac{2}{5}\right)^n}.$$

Now analyze the behavior as $n \to \infty$:
- Since $0 < \frac{2}{5} < 1$, we have $\lim_{n\to\infty}\left(\frac{2}{5}\right)^n = 0$.
- Moreover, for all $n \ge 1$:
  $$1 < 1 + \left(\frac{2}{5}\right)^n \le 2 \implies 1 < \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} \le 2^{1/n}.$$
- Since $\lim_{n\to\infty} 2^{1/n} = 1$, the Squeeze Theorem gives $\lim_{n\to\infty}\sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 1$.

Therefore:
$$\lim_{n\to\infty}\sqrt[n]{5^n + 2^n} = 5 \cdot 1 = 5.$$

**Which term dominates and why the transformation differs from polynomial quotients:**
- **$5^n$ dominates $2^n$** because both grow exponentially, and a larger base ($5 > 2$) grows exponentially faster ($\frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n \to 0$).
- Unlike a quotient of polynomials where we divide numerator and denominator by $n^k$ to cancel common powers, here we have a sum inside an $n$-th root, so we **factor out $5^n$ from the sum** so that $\sqrt[n]{5^n} = 5$ comes outside the radical while the remainder becomes $\left(\frac{2}{5}\right)^n \to 0$.

### Final Result

$$\lim_{n\to\infty}\sqrt[n]{5^n + 2^n} = 5$$