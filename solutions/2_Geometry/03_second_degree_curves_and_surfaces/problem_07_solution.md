# Exercise 7: Classifying a Second-Degree Equation

## Question
### Given
Four second-degree equations in $\mathbb{R}^2$:
1. $4x^2+9y^2=36$,
2. $x^2-y^2=1$,
3. $x^2-4y=0$,
4. $x^2+y^2+1=0$.

### Find
Determine the type of object described by each equation, and in the last case explain why there are no real points.

## Solution

### 1. Equation $4x^2 + 9y^2 = 36$

Dividing both sides by $36$ gives:
$$
\frac{x^2}{9} + \frac{y^2}{4} = 1
$$
- **Object:** **Ellipse** centered at $(0, 0)$ with semiaxes $a = 3$ and $b = 2$.

### 2. Equation $x^2 - y^2 = 1$

- **Object:** **Equilateral (rectangular) hyperbola** centered at $(0, 0)$ with vertices $(\pm 1, 0)$ and asymptotes $y = \pm x$.

### 3. Equation $x^2 - 4y = 0$

Rewriting as $x^2 = 4y$ (or $y = \frac{1}{4}x^2$):
- **Object:** **Parabola** with vertex at $(0, 0)$, symmetric about the $y$-axis, opening upward ($p = 1$).

### 4. Equation $x^2 + y^2 + 1 = 0$

Rewriting as $x^2 + y^2 = -1$:
- **Object:** **Empty set ($\varnothing$)** in the real plane $\mathbb{R}^2$.
- **Why there are no real points:** For all real numbers $x, y \in \mathbb{R}$, we have $x^2 \ge 0$ and $y^2 \ge 0$, so $x^2 + y^2 + 1 \ge 1 > 0$. The left-hand side can never equal $0$.

### Final Result

$$
\begin{aligned}
1.\; 4x^2+9y^2=36 &: \text{ Ellipse } (a=3, b=2) \\
2.\; x^2-y^2=1 &: \text{ Hyperbola } (a=b=1) \\
3.\; x^2-4y=0 &: \text{ Parabola } (x^2=4y) \\
4.\; x^2+y^2+1=0 &: \text{ Empty set (no real solutions)}
\end{aligned}
$$