# Exercise 9: One-Sided Limits and an Asymptote

## Question
### Given
The function:
$$
f(x) = \frac{1}{x - 2}.
$$

### Find
Analyze the left-hand and right-hand limits of $f(x)=\frac1{x-2}$ as $x\to2$, determine whether the two-sided limit exists, interpret the result on a sketch of the graph, and identify the vertical asymptote.

## Solution

### 1. One-Sided Limits as $x \to 2$

- **Left-hand limit ($x \to 2^-$):** As $x$ approaches $2$ from the left ($x < 2$, e.g., $1.9, 1.99, 1.999$), the denominator $x - 2$ is negative and approaches $0^-$, while the numerator stays $1 > 0$:
  $$
  \lim_{x\to 2^-} \frac{1}{x - 2} = -\infty.
  $$
- **Right-hand limit ($x \to 2^+$):** As $x$ approaches $2$ from the right ($x > 2$, e.g., $2.1, 2.01, 2.001$), the denominator $x - 2$ is positive and approaches $0^+$, while the numerator stays $1 > 0$:
  $$
  \lim_{x\to 2^+} \frac{1}{x - 2} = +\infty.
  $$

### 2. Two-Sided Limit and Vertical Asymptote

- **Does $\lim_{x\to 2} f(x)$ exist?** **No.** A two-sided limit exists only if both one-sided limits exist and are equal to the same finite number. Here $\lim_{x\to 2^-} f(x) = -\infty$ and $\lim_{x\to 2^+} f(x) = +\infty$, so the two-sided limit does not exist.
- **Vertical asymptote:** Because at least one one-sided limit at $x = 2$ is $\pm\infty$, the vertical line **$x = 2$** is a **vertical asymptote** of the graph of $f(x)$.

### 3. Graph Sketch

                y
                |        |  /  y = 1/(x-2) -> +inf as x -> 2+
                |        | /
                |        |/
    ------------+--------+-------- x
               /|      x = 2 (vertical asymptote)
              / |        |
             /  |        |
    y -> -inf   |        |

### Final Result

$$
\lim_{x\to 2^-}\frac{1}{x-2} = -\infty, \qquad \lim_{x\to 2^+}\frac{1}{x-2} = +\infty, \qquad \lim_{x\to 2}\frac{1}{x-2} \text{ does not exist}, \qquad \text{vertical asymptote: } x = 2
$$