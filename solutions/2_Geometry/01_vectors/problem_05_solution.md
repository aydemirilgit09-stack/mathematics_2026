# Exercise 5: Angle Between Vectors

## Question
### Given
The vectors $u=(1,1,0)$ and $v=(1,0,1)$.

### Find
1. Use the sign of $u\cdot v$ to predict the type of angle.
2. Compute the angle $\theta$ between $u$ and $v$.
3. Compare the result with the prediction.

## Solution

We are given $u=(1,1,0)$ and $v=(1,0,1)$.

### 1. Qualitative Prediction from the Dot Product

Compute $u \cdot v$:
$$
u \cdot v = (1)(1) + (1)(0) + (0)(1) = 1
$$

Because $u \cdot v = 1 > 0$ and $\cos\theta = \frac{u\cdot v}{\|u\|\,\|v\|}$, we have $\cos\theta > 0$, which predicts an **acute angle** ($0^\circ < \theta < 90^\circ$, or $0 < \theta < \frac{\pi}{2}$ radians).

### 2. Exact Angle Calculation

Compute the norms of $u$ and $v$:
$$
\|u\| = \sqrt{1^2 + 1^2 + 0^2} = \sqrt{2}, \qquad \|v\| = \sqrt{1^2 + 0^2 + 1^2} = \sqrt{2}
$$

Apply the angle formula:
$$
\cos\theta = \frac{u \cdot v}{\|u\|\,\|v\|} = \frac{1}{\sqrt{2}\cdot\sqrt{2}} = \frac{1}{2}
$$

Hence:
$$
\theta = \arccos\left(\frac{1}{2}\right) = \frac{\pi}{3} \text{ radians} = 60^\circ
$$

### 3. Comparison with Prediction

The computed angle $\theta = 60^\circ$ ($\frac{\pi}{3}$) lies strictly between $0^\circ$ and $90^\circ$, which matches the initial prediction of an **acute angle**.

### Final Result

$$
u \cdot v = 1 > 0 \text{ (acute predicted)}, \qquad \theta = \frac{\pi}{3} = 60^\circ
$$