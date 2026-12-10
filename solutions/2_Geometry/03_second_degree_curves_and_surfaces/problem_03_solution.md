# Exercise 3: Ellipse

## Question
### Given
The ellipse equation:
$$
\frac{x^2}{25}+\frac{y^2}{9}=1.
$$

### Find
The semiaxis lengths, the intercepts with the coordinate axes, make a sketch, and explain along which axis the ellipse is more stretched and how this is visible in the equation.

## Solution

We are given $\frac{x^2}{25}+\frac{y^2}{9}=1$.

### 1. Semiaxis Lengths

Comparing with the canonical form $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$:
$$
a^2 = 25 \implies a = 5 \quad (\text{along the } x\text{-axis}), \qquad b^2 = 9 \implies b = 3 \quad (\text{along the } y\text{-axis})
$$

### 2. Intercepts with the Coordinate Axes

- **$x$-intercepts (set $y = 0$):**
$$
\frac{x^2}{25} = 1 \implies x = \pm 5 \implies (5, 0) \text{ and } (-5, 0)
$$
- **$y$-intercepts (set $x = 0$):**
$$
\frac{y^2}{9} = 1 \implies y = \pm 3 \implies (0, 3) \text{ and } (0, -3)
$$

### 3. Direction of Stretching and Sketch

- The ellipse is **more stretched along the $x$-axis** because the denominator under $x^2$ is larger than the denominator under $y^2$ ($25 > 9$, so $a = 5 > b = 3$).
- Geometrically, it is a smooth closed oval centered at the origin $(0, 0)$, symmetric about both coordinate axes, extending horizontally between $(-5, 0)$ and $(5, 0)$ and vertically between $(0, -3)$ and $(0, 3)$.

                    y
                    | (0,3)
              _.---------._
            .'      |      `.
           /        |        \
    ------+---------+---------+------ x
       (-5,0)     (0,0)     (5,0)
           \        |        /
            `._     |     _.'
               `---------'(0,-3)
                    |

### Final Result

$$
a = 5, \qquad b = 3, \qquad x\text{-intercepts: } (\pm 5, 0), \qquad y\text{-intercepts: } (0, \pm 3)
$$