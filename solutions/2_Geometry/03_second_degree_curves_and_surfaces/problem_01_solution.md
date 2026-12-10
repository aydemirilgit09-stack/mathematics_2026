# Exercise 1: Recognizing Curves from Canonical Form

## Question
### Given
The four canonical equations in $\mathbb{R}^2$:
$$
x^2+y^2=9, \qquad \frac{x^2}{16}+\frac{y^2}{9}=1, \qquad y^2=8x, \qquad \frac{x^2}{9}-\frac{y^2}{4}=1.
$$

### Find
For each equation, recognize the curve, identify its most important features, make a sketch, and explain which parts of the equation let you recognize the type of curve.

## Solution

### 1. Circle: $x^2 + y^2 = 9$

- **Recognition clue:** Both $x^2$ and $y^2$ appear with equal positive coefficients ($1$ and $1$) and a positive constant on the right-hand side ($r^2 = 9$).
- **Key features:** Center at $(0, 0)$, radius $r = \sqrt{9} = 3$, and axis intercepts at $(\pm 3, 0)$ and $(0, \pm 3)$.
- **Sketch:** A round closed curve centered at the origin $(0,0)$ where the axes intersect, passing through $(3,0)$, $(0,3)$, $(-3,0)$, and $(0,-3)$.

                 y
                 | (0,3)
             _.-"""-._
           .'    |    `.
          /      |      \
    -----+-------+-------+----- x
      (-3,0)   (0,0)   (3,0)
          \      |      /
           `._   |   _.'
              `-...-'(0,-3)
                 |

### 2. Ellipse: $\frac{x^2}{16} + \frac{y^2}{9} = 1$

- **Recognition clue:** Both $x^2$ and $y^2$ appear with positive signs (sum of squares) equal to $1$, with unequal positive denominators ($16 \neq 9$).
- **Key features:** Center at $(0, 0)$, semiaxis lengths $a = \sqrt{16} = 4$ along the $x$-axis and $b = \sqrt{9} = 3$ along the $y$-axis, vertices at $(\pm 4, 0)$ and $(0, \pm 3)$, and foci at $(\pm\sqrt{7}, 0)$ since $c = \sqrt{16 - 9} = \sqrt{7}$.
- **Sketch:** A closed oval centered at $(0,0)$, stretched horizontally along the $x$-axis between $(-4,0)$ and $(4,0)$, and vertically along the $y$-axis between $(0,-3)$ and $(0,3)$.

                   y
                   | (0,3)
              _.-------._
            .'     |     `.
           /       |       \
    ------+--------+--------+------ x
       (-4,0)    (0,0)    (4,0)
           \       |       /
            `._    |    _.'
               `-------'(0,-3)
                   |

### 3. Parabola: $y^2 = 8x$

- **Recognition clue:** Only one variable is squared ($y^2$), while the other variable ($x$) appears linearly.
- **Key features:** Vertex at $(0, 0)$, axis of symmetry along the $x$-axis ($y = 0$), focus at $(2, 0)$ (since $4p = 8 \implies p = 2$), and directrix $x = -2$.
- **Sketch:** An open U-shaped curve with vertex directly at the origin $(0,0)$, opening symmetrically to the right ($x \ge 0$) through $(2, 4)$ and $(2, -4)$.

            y
            |         .-' (2,4)
            |      .-'
            |   .-'
    --------+--O---------------- x
            | (0,0)   (2,0)
            |   `-.
            |      `-.
            |         `-. (2,-4)

### 4. Hyperbola: $\frac{x^2}{9} - \frac{y^2}{4} = 1$

- **Recognition clue:** Both $x^2$ and $y^2$ appear, but with opposite signs (difference of squares equal to $1$).
- **Key features:** Center at $(0, 0)$, transverse semiaxis $a = \sqrt{9} = 3$ along the $x$-axis, conjugate parameter $b = \sqrt{4} = 2$, vertices ($x$-intercepts) at $(\pm 3, 0)$, asymptotes $y = \pm \frac{2}{3}x$, and foci at $(\pm\sqrt{13}, 0)$.
- **Sketch:** Two separate symmetric curved branches opening left (for $x \le -3$) and right (for $x \ge 3$), approaching the asymptote lines $y = \pm \frac{2}{3}x$.

                 y
          \      |      /   y = (2/3)x
           \     |     /
         `. \    |    / .'
           ) \   |   / (
    ------+---+--O--+---+------ x
        (-3,0)  (0,0)  (3,0)
           ) /   |   \ (
         .' /    |    \ `.
           /     |     \
          /      |      \   y = -(2/3)x

### Final Result

$$
\begin{aligned}
x^2+y^2=9 &: \text{ Circle, center } (0,0),\; r=3 \\
\frac{x^2}{16}+\frac{y^2}{9}=1 &: \text{ Ellipse, center } (0,0),\; a=4,\; b=3 \\
y^2=8x &: \text{ Parabola, vertex } (0,0),\; \text{opens right } (p=2) \\
\frac{x^2}{9}-\frac{y^2}{4}=1 &: \text{ Hyperbola, vertices } (\pm 3,0),\; \text{asymptotes } y=\pm\frac{2}{3}x
\end{aligned}
$$