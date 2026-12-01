# Exercise 14: Closest Point on a Line

## Question
### Given
A point $P=(4,1)$ and a line $L$ through the origin $O=(0,0)$ with direction vector $v=(1,2)$ in $\mathbb{R}^2$.

### Find
Using orthogonal projection, find the closest point $Q$ on the line $L$ to $P$, compute the distance from $P$ to $L$, and verify that $\overrightarrow{QP}$ is perpendicular to $v$.

## Solution

Let $p = \overrightarrow{OP} = (4,1)$ be the position vector of $P$, and let $v = (1,2)$ be the direction vector of the line $L$ passing through the origin.

### 1. Closest Point $Q$ via Orthogonal Projection

The closest point $Q$ on $L$ to $P$ has position vector $q = \mathrm{proj}_v\,p$:
$$
p \cdot v = (4)(1) + (1)(2) = 4 + 2 = 6
$$
$$
\|v\|^2 = 1^2 + 2^2 = 5
$$
$$
q = \mathrm{proj}_v\,p = \frac{6}{5}(1, 2) = \left(\frac{6}{5}, \frac{12}{5}\right)
$$

Thus, the closest point on the line is $Q = \left(\frac{6}{5}, \frac{12}{5}\right)$.

### 2. Distance from $P$ to the Line

Construct the perpendicular error vector $\overrightarrow{QP} = p - q$:
$$
\overrightarrow{QP} = (4, 1) - \left(\frac{6}{5}, \frac{12}{5}\right) = \left(\frac{20 - 6}{5},\; \frac{5 - 12}{5}\right) = \left(\frac{14}{5}, -\frac{7}{5}\right)
$$

The shortest distance from $P$ to the line is $\|\overrightarrow{QP}\|$:
$$
d(P, L) = \|\overrightarrow{QP}\| = \sqrt{\left(\frac{14}{5}\right)^2 + \left(-\frac{7}{5}\right)^2} = \sqrt{\frac{196 + 49}{25}} = \sqrt{\frac{245}{25}} = \frac{7\sqrt{5}}{5}
$$

### 3. Perpendicularity Verification

Check that $\overrightarrow{QP} \perp v$:
$$
\overrightarrow{QP} \cdot v = \left(\frac{14}{5}\right)(1) + \left(-\frac{7}{5}\right)(2) = \frac{14}{5} - \frac{14}{5} = 0
$$

Because $\overrightarrow{QP} \cdot v = 0$, the segment $QP$ meets the line at a right angle, confirming by the Pythagorean theorem that $Q$ minimizes the distance to $P$.

### Final Result

$$
Q = \left(\frac{6}{5}, \frac{12}{5}\right), \qquad d(P, L) = \frac{7\sqrt{5}}{5}, \qquad \overrightarrow{QP} \cdot v = 0
$$