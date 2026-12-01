# Exercise 2: Distance as the Length of a Vector

## Question
### Given
The points $A=(1,2,3)$ and $B=(4,-2,6)$ in $\mathbb{R}^3$.

### Find
1. Construct $\overrightarrow{AB}$.
2. Compute its length.
3. Compute the distance between the points using the coordinate formula.
4. Explain why both calculations give the same result.

## Solution

We are given $A=(1,2,3)$ and $B=(4,-2,6)$.

### 1. Displacement Vector $\overrightarrow{AB}$

Subtracting coordinates of the initial point $A$ from the terminal point $B$:
$$
\overrightarrow{AB} = B - A = (4 - 1,\; -2 - 2,\; 6 - 3) = (3, -4, 3)
$$

### 2. Length of $\overrightarrow{AB}$

Using the Euclidean norm formula $\|\mathbf{w}\| = \sqrt{w_1^2 + w_2^2 + w_3^2}$:
$$
\|\overrightarrow{AB}\| = \sqrt{3^2 + (-4)^2 + 3^2} = \sqrt{9 + 16 + 9} = \sqrt{34}
$$

### 3. Distance via Coordinate Formula

Using the distance formula $d(A,B) = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2 + (z_B - z_A)^2}$:
$$
d(A,B) = \sqrt{(4 - 1)^2 + (-2 - 2)^2 + (6 - 3)^2} = \sqrt{3^2 + (-4)^2 + 3^2} = \sqrt{34}
$$

### 4. Geometric and Algebraic Equivalence

- The components of $\overrightarrow{AB}$ are literally the coordinate differences $(x_B - x_A, y_B - y_A, z_B - z_A)$.
- Taking the Euclidean length of $\overrightarrow{AB}$ squares each coordinate difference, sums them, and takes the square root—which is identical to the coordinate distance formula by repeated application of the Pythagorean theorem in $\mathbb{R}^3$.

### Final Result

$$
\overrightarrow{AB} = (3, -4, 3), \qquad \|\overrightarrow{AB}\| = d(A,B) = \sqrt{34}
$$