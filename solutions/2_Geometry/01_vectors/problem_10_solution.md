# Exercise 10: Triangle Area from Vectors

## Question
### Given
The points $A=(0,0,0)$, $B=(2,1,0)$, and $C=(1,3,2)$ in $\mathbb{R}^3$.

### Find
Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$, compute the area of the parallelogram using the cross product, find the area of the triangle, and explain the factor $\frac{1}{2}$.

## Solution

We are given $A=(0,0,0)$, $B=(2,1,0)$, and $C=(1,3,2)$.

### 1. Edge Vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$

Since $A$ is the origin:
$$
\overrightarrow{AB} = B - A = (2, 1, 0), \qquad \overrightarrow{AC} = C - A = (1, 3, 2)
$$

### 2. Parallelogram Area via Cross Product

Compute the cross product $\overrightarrow{AB} \times \overrightarrow{AC}$:
$$
\overrightarrow{AB} \times \overrightarrow{AC} = \det \begin{pmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 2 & 1 & 0 \\ 1 & 3 & 2 \end{pmatrix} = \big((1)(2) - (0)(3)\big)\mathbf{i} - \big((2)(2) - (0)(1)\big)\mathbf{j} + \big((2)(3) - (1)(1)\big)\mathbf{k} = (2, -4, 5)
$$

The area of the parallelogram spanned by $\overrightarrow{AB}$ and $\overrightarrow{AC}$ is $\|\overrightarrow{AB} \times \overrightarrow{AC}\|$:
$$
\text{Area}_{\text{parallelogram}} = \|\overrightarrow{AB} \times \overrightarrow{AC}\| = \sqrt{2^2 + (-4)^2 + 5^2} = \sqrt{4 + 16 + 25} = \sqrt{45} = 3\sqrt{5}
$$

### 3. Triangle Area and Meaning of the Factor $\frac{1}{2}$

$$
\text{Area}_{\triangle ABC} = \frac{1}{2}\|\overrightarrow{AB} \times \overrightarrow{AC}\| = \frac{3\sqrt{5}}{2}
$$

A diagonal of a parallelogram divides it into two congruent triangles of equal area (sharing the same base and height). Therefore, the triangle has half the area of the parallelogram spanned by the same two edge vectors.

### Final Result

$$
\overrightarrow{AB} = (2,1,0), \quad \overrightarrow{AC} = (1,3,2), \quad \text{Area}_{\text{parallelogram}} = 3\sqrt{5}, \quad \text{Area}_{\triangle ABC} = \frac{3\sqrt{5}}{2}