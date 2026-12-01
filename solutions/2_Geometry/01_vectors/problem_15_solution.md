# Exercise 15: Comparing Directions Using the Cosine of the Angle

## Question
### Given
The vectors $a=(1,2,1)$, $b=(2,4,2)$, and $c=(2,0,3)$ in $\mathbb{R}^3$.

### Find
For each pair $(a,b)$, $(a,c)$, and $(b,c)$, compute $\cos\theta = \frac{u\cdot v}{\|u\|\,\|v\|}$. Order the pairs by increasing angle between the vectors, and explain why for $a$ and $b$ the value is $1$ even though the vectors have different lengths.

## Solution

We are given $a=(1,2,1)$, $b=(2,4,2)$, and $c=(2,0,3)$.

### 1. Norms of the Vectors

$$
\|a\| = \sqrt{1^2 + 2^2 + 1^2} = \sqrt{6}
$$
$$
\|b\| = \sqrt{2^2 + 4^2 + 2^2} = \sqrt{24} = 2\sqrt{6}
$$
$$
\|c\| = \sqrt{2^2 + 0^2 + 3^2} = \sqrt{13}
$$

### 2. Cosine of the Angle for Each Pair

- **Pair $(a, b)$:**
$$
a \cdot b = (1)(2) + (2)(4) + (1)(2) = 2 + 8 + 2 = 12
$$
$$
\cos\theta_{ab} = \frac{a \cdot b}{\|a\|\,\|b\|} = \frac{12}{\sqrt{6}\cdot 2\sqrt{6}} = \frac{12}{12} = 1
$$

- **Pair $(a, c)$:**
$$
a \cdot c = (1)(2) + (2)(0) + (1)(3) = 2 + 0 + 3 = 5
$$
$$
\cos\theta_{ac} = \frac{a \cdot c}{\|a\|\,\|c\|} = \frac{5}{\sqrt{6}\cdot\sqrt{13}} = \frac{5}{\sqrt{78}} \approx 0.5661
$$

- **Pair $(b, c)$:**
$$
b \cdot c = (2)(2) + (4)(0) + (2)(3) = 4 + 0 + 6 = 10
$$
$$
\cos\theta_{bc} = \frac{b \cdot c}{\|b\|\,\|c\|} = \frac{10}{2\sqrt{6}\cdot\sqrt{13}} = \frac{5}{\sqrt{78}} \approx 0.5661
$$

### 3. Ordering by Increasing Angle and Explanation for $(a,b)$

- **Ordering:** Since $\cos\theta$ is strictly decreasing on $[0, \pi]$, a larger cosine corresponds to a smaller angle:
  1. **Smallest angle:** $(a, b)$ with $\cos\theta_{ab} = 1$ ($\theta_{ab} = 0^\circ$).
  2. **Larger angle (tied):** $(a, c)$ and $(b, c)$ have the exact same angle with $\cos\theta_{ac} = \cos\theta_{bc} = \frac{5}{\sqrt{78}}$ ($\theta \approx 55.5^\circ$).
- **Why $\cos\theta_{ab} = 1$ despite different lengths:** Dividing by $\|u\|\,\|v\|$ normalizes both vectors to unit vectors ($\frac{a}{\|a\|} = \frac{b}{\|b\|} = \frac{1}{\sqrt{6}}(1,2,1)$). Because $b = 2a$ is a positive scalar multiple of $a$, they point in the **exact same direction and orientation**, so the angle between them is $0^\circ$ regardless of their lengths.

### Final Result

$$
\cos\theta_{ab} = 1, \qquad \cos\theta_{ac} = \cos\theta_{bc} = \frac{5}{\sqrt{78}}, \qquad \text{Order: } \theta_{ab} < \theta_{ac} = \theta_{bc}
$$