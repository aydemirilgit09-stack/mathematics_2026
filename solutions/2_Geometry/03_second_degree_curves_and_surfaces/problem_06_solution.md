# Exercise 6: Shifted Ellipse

## Question
### Given
The second-degree equation:
$$
4x^2+9y^2-16x+18y-11=0.
$$

### Find
Reduce the equation to canonical form, give the center and semiaxis lengths, and check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form obtained.

## Solution

We are given $4x^2+9y^2-16x+18y-11=0$.

### 1. Completing the Square (Canonical Form)

Group the $x$-terms and $y$-terms and factor out the leading coefficients:
$$
4(x^2 - 4x) + 9(y^2 + 2y) = 11
$$

Complete each square inside the parentheses:
$$
4\bigl((x - 2)^2 - 4\bigr) + 9\bigl((y + 1)^2 - 1\bigr) = 11
$$
$$
4(x - 2)^2 - 16 + 9(y + 1)^2 - 9 = 11
$$
$$
4(x - 2)^2 + 9(y + 1)^2 = 36
$$

Divide both sides by $36$:
$$
\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1
$$

### 2. Center and Semiaxis Lengths

Comparing with $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$:
- **Center:** $C = (2, -1)$
- **Semiaxis lengths:** $a = \sqrt{9} = 3$ (horizontal) and $b = \sqrt{4} = 2$ (vertical)

### 3. Center Substitution Check

In the completed-square form, $4(x - 2)^2 + 9(y + 1)^2 - 36 = 0$, so evaluating the left-hand side at the center $(x, y) = (2, -1)$ must yield $-36$:
$$
4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 = 16 + 9 - 32 - 18 - 11 = -36 \quad \checkmark
$$

This matches $-36$ (the negative of the constant term on the right-hand side before dividing by $36$).

### Final Result

$$
\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1, \qquad C = (2, -1), \qquad a = 3, \qquad b = 2
$$