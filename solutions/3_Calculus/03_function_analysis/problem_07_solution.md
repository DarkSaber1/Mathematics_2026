## Problem 7. A Trigonometric Function

### Problem Definition
On $[0, 2\pi]$, find the intervals of monotonicity and the extrema of

$$
f(x) = \sin x + \cos x.
$$

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

---

### Detailed Mathematical Solution

#### Step 1: First Derivative and Critical Points
Compute the first derivative of $f(x)$:

$$
f'(x) = \cos x - \sin x.
$$

Set $f'(x) = 0$ on $[0, 2\pi]$:

$$
\cos x - \sin x = 0 \implies \sin x = \cos x.
$$

Since $\cos x \neq 0$ at any solution (if $\cos x = 0$, then $\sin x = \pm 1 \neq 0$), we can divide both sides by $\cos x$:

$$
\tan x = 1.
$$

On the interval $[0, 2\pi]$, the solutions are:

$$
x = \frac{\pi}{4} \quad \text{and} \quad x = \frac{5\pi}{4}.
$$

---

#### Step 2: Sign Analysis of $f'(x)$ and Monotonicity
The critical points $\frac{\pi}{4}$ and $\frac{5\pi}{4}$ divide $[0, 2\pi]$ into three subintervals. Test a simple point in each subinterval:

- **On $\left[0, \frac{\pi}{4}\right)$:** test $x = 0 \implies f'(0) = \cos 0 - \sin 0 = 1 - 0 = 1 > 0$ (increasing)
- **On $\left(\frac{\pi}{4}, \frac{5\pi}{4}\right)$:** test $x = \pi \implies f'(\pi) = \cos \pi - \sin \pi = -1 - 0 = -1 < 0$ (decreasing)
- **On $\left(\frac{5\pi}{4}, 2\pi\right]$:** test $x = 2\pi \implies f'(2\pi) = \cos 2\pi - \sin 2\pi = 1 - 0 = 1 > 0$ (increasing)

| Interval / Point | Sign of $f'(x) = \cos x - \sin x$ | Behavior of $f(x)$ |
| :--- | :---: | :--- |
| $\left[0, \frac{\pi}{4}\right)$ | Positive ($+$) | Strictly increasing |
| $x = \frac{\pi}{4}$ | $0$ | Local (and global) maximum |
| $\left(\frac{\pi}{4}, \frac{5\pi}{4}\right)$ | Negative ($-$) | Strictly decreasing |
| $x = \frac{5\pi}{4}$ | $0$ | Local (and global) minimum |
| $\left(\frac{5\pi}{4}, 2\pi\right]$ | Positive ($+$) | Strictly increasing |

- **Strictly increasing on:** $\left[0, \frac{\pi}{4}\right]$ and $\left[\frac{5\pi}{4}, 2\pi\right]$
- **Strictly decreasing on:** $\left[\frac{\pi}{4}, \frac{5\pi}{4}\right]$

---

#### Step 3: Evaluate at Critical Points and Endpoints
Compute $f(x) = \sin x + \cos x$ at both critical points and both endpoints of $[0, 2\pi]$:

1. **Left endpoint ($x = 0$):**

$$
f(0) = \sin 0 + \cos 0 = 0 + 1 = 1.
$$

2. **First critical point ($x = \frac{\pi}{4}$):**

$$
f\!\left(\frac{\pi}{4}\right) = \sin\frac{\pi}{4} + \cos\frac{\pi}{4} = \frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2} = \sqrt{2} \approx 1.414.
$$

3. **Second critical point ($x = \frac{5\pi}{4}$):**

$$
f\!\left(\frac{5\pi}{4}\right) = \sin\frac{5\pi}{4} + \cos\frac{5\pi}{4} = -\frac{\sqrt{2}}{2} - \frac{\sqrt{2}}{2} = -\sqrt{2} \approx -1.414.
$$

4. **Right endpoint ($x = 2\pi$):**

$$
f(2\pi) = \sin 2\pi + \cos 2\pi = 0 + 1 = 1.
$$

---

#### Step 4: Comparison of Values and Classification of Extrema

| Point | Type | Value of $f(x)$ | Classification |
| :--- | :--- | :---: | :--- |
| $x = 0$ | Left endpoint | $1$ | Local minimum (since $f$ increases to its right) |
| $x = \frac{\pi}{4}$ | Critical point | $\sqrt{2}$ | **Global (and local) maximum** |
| $x = \frac{5\pi}{4}$ | Critical point | $-\sqrt{2}$ | **Global (and local) minimum** |
| $x = 2\pi$ | Right endpoint | $1$ | Local maximum (since $f$ increases to its left) |

Comparing all four values: $-\sqrt{2} < 1 < \sqrt{2}$.

---

### Final Results

- **Increasing:** $\left[0, \frac{\pi}{4}\right]$ and $\left[\frac{5\pi}{4}, 2\pi\right]$
- **Decreasing:** $\left[\frac{\pi}{4}, \frac{5\pi}{4}\right]$
- **Global maximum:** $\left(\frac{\pi}{4}, \sqrt{2}\right)$
- **Global minimum:** $\left(\frac{5\pi}{4}, -\sqrt{2}\right)$
- **Endpoint values:** $f(0) = f(2\pi) = 1$ (endpoint local minimum at $x = 0$, endpoint local maximum at $x = 2\pi$)