# Exercise 15: Complete Classification of a Line Relative to a Plane

## Question
### Given
Line $L: p + tv$ ($t \in \mathbb{R}$) and plane $\Pi: n \cdot x = d$.

### Find
State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Illustrate each case with a numerical example.

## Solution

Substituting $x = p + tv$ into $n \cdot x = d$ gives:
$$
n \cdot (p + tv) = d \iff (n \cdot v)\,t = d - n \cdot p
$$

The number and nature of solutions for $t$ classify the position of $L$ relative to $\Pi$:

### 1. One Intersection Point

- **Condition:** $n \cdot v \neq 0$.
- **Why:** The equation $(n \cdot v)t = d - n \cdot p$ has a unique solution $t = \frac{d - n \cdot p}{n \cdot v}$, giving a single intersection point $p + tv$.
- **Numerical Example:** Let $L: (0,0,1) + t(1,0,-1)$ and $\Pi: z = 0$ (so $n=(0,0,1)$, $d=0$). Here $n \cdot v = -1 \neq 0$, intersecting at $(1,0,0)$ for $t=1$.

### 2. Parallel with No Common Points

- **Condition:** $n \cdot v = 0 \quad \text{and} \quad n \cdot p \neq d$.
- **Why:** The direction vector is orthogonal to the normal vector, while the initial point $p$ is not on $\Pi$, so there is no $t \in \mathbb{R}$ solving $0 \cdot t = d - n \cdot p \neq 0$.
- **Numerical Example:** Let $L: (0,0,1) + t(1,0,0)$ and $\Pi: z = 0$. Here $n \cdot v = 0$ and $n \cdot p = 1 \neq 0$, so $L$ is strictly parallel to $\Pi$.

### 3. Line Contained in the Plane ($L \subset \Pi$)

- **Condition:** $n \cdot v = 0 \quad \text{and} \quad n \cdot p = d$.
- **Why:** The direction vector is orthogonal to $n$ and at least one point $p$ lies on $\Pi$, so every $t \in \mathbb{R}$ satisfies $(n \cdot v)t = 0$.
- **Numerical Example:** Let $L: (0,0,0) + t(1,0,0)$ and $\Pi: z = 0$. Here $n \cdot v = 0$ and $n \cdot p = 0 = d$, so the entire line lies in $\Pi$.

### Final Result

$$
\begin{aligned}
\text{1. Unique intersection:} &\quad n \cdot v \neq 0 \\
\text{2. Parallel (disjoint):} &\quad n \cdot v = 0 \;\text{ and }\; n \cdot p \neq d \\
\text{3. Line in plane:} &\quad n \cdot v = 0 \;\text{ and }\; n \cdot p = d
\end{aligned}
$$