# Exercise 8: A Square Root in a Function Limit

## Question
### Given
The limit expression:
$$
\lim_{x\to 4}\frac{\sqrt{x} - 2}{x - 4}.
$$

### Find
Compute $\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}$ by rationalizing the numerator and compare the idea with Exercise 3 involving a sequence.

## Solution

Direct substitution at $x = 4$ gives the indeterminate form $\frac{0}{0}$. Multiply numerator and denominator by the conjugate of the numerator, $\sqrt{x} + 2$:
$$
\frac{\sqrt{x} - 2}{x - 4}
= \frac{(\sqrt{x} - 2)(\sqrt{x} + 2)}{(x - 4)(\sqrt{x} + 2)}
= \frac{x - 4}{(x - 4)(\sqrt{x} + 2)}.
$$

For $x \neq 4$ (with $x \ge 0$), cancel the common factor $(x - 4)$:
$$
\frac{\sqrt{x} - 2}{x - 4} = \frac{1}{\sqrt{x} + 2} \qquad (x \ge 0,\; x \neq 4).
$$

Now take the limit as $x \to 4$:
$$
\lim_{x\to 4}\frac{\sqrt{x} - 2}{x - 4}
= \lim_{x\to 4}\frac{1}{\sqrt{x} + 2}
= \frac{1}{\sqrt{4} + 2}
= \frac{1}{2 + 2} = \frac{1}{4}.
$$

### Comparison with Exercise 3

- **Shared idea:** Both problems use the difference-of-squares identity $(\sqrt{A} - \sqrt{B})(\sqrt{A} + \sqrt{B}) = A - B$ via a conjugate expression to eliminate a square root and expose a removable factor/term.
- **Difference in context:** Exercise 3 removed an $\infty - \infty$ indeterminate form as $n \to \infty$ by rationalizing $\sqrt{n^2+5n} - n$, whereas Exercise 8 removes a $\frac{0}{0}$ indeterminate form as $x \to 4$ by rationalizing $\sqrt{x} - 2$ and canceling $(x - 4)$.

### Final Result

$$
\lim_{x\to 4}\frac{\sqrt{x} - 2}{x - 4} = \frac{1}{4}
$$