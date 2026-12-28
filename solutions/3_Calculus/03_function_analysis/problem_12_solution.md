## Problem 12. A Function with an Absolute Value

### Problem Definition
Analyze

$$
f(x) = |x^2 - 4|.
$$

First sketch $x^2 - 4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

---

### Detailed Mathematical Solution

#### Step 1: Analyze the Inner Function $g(x) = x^2 - 4$
Before applying the absolute value, examine the parabola $g(x) = x^2 - 4$:

- **Domain:** $D_g = \mathbb{R}$.
- **Zeros ($x$-intercepts):** $x^2 - 4 = 0 \implies (x - 2)(x + 2) = 0 \implies x = -2$ and $x = 2$.
- **Vertex ($y$-intercept / minimum):** Since $g(x)$ opens upward and is symmetric about the $y$-axis, its vertex is at $(0, -4)$.
- **Sign of $g(x)$:**
  - $g(x) > 0$ on $(-\infty, -2) \cup (2, \infty)$ (above the $x$-axis)
  - $g(x) = 0$ at $x = -2$ and $x = 2$
  - $g(x) < 0$ on $(-2, 2)$ (below the $x$-axis)

---

#### Step 2: Effect of the Absolute Value
Applying the absolute value leaves all nonnegative parts unchanged and **reflects all negative parts across the $x$-axis**:

$$
f(x) = |x^2 - 4| = \begin{cases} x^2 - 4, & x \le -2 \text{ or } x \ge 2 \\ 4 - x^2, & -2 < x < 2. \end{cases}
$$

- On $(-\infty, -2]$ and $[2, \infty)$, the graph coincides with the upward-opening parabola $y = x^2 - 4$.
- On $(-2, 2)$, the downward dip from $(-2, 0)$ through $(0, -4)$ to $(2, 0)$ is **flipped upward** into an arch passing through **$(0, 4)$**.

---

#### Step 3: Monotonicity and Extrema
Differentiate $f(x)$ on each open interval where it is smooth:

$$
f'(x) = \begin{cases} 2x, & x < -2 \text{ or } x > 2 \\ -2x, & -2 < x < 2. \end{cases}
$$

| Interval / Point | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :--- |
| $(-\infty, -2)$ | Negative ($-$) | Strictly decreasing |
| $x = -2$ | Does not exist | **Local & global minimum** at $(-2, 0)$ |
| $(-2, 0)$ | Positive ($+$) | Strictly increasing |
| $x = 0$ | $0$ | **Local maximum** at $(0, 4)$ |
| $(0, 2)$ | Negative ($-$) | Strictly decreasing |
| $x = 2$ | Does not exist | **Local & global minimum** at $(2, 0)$ |
| $(2, \infty)$ | Positive ($+$) | Strictly increasing |

---

#### Step 4: Points Where the Derivative Does Not Exist
The derivative $f'(x)$ fails to exist at the zeros of $x^2 - 4$: **$x = -2$** and **$x = 2$**.

Check the one-sided derivatives algebraically:

1. **At $x = -2$:**
   - Left-hand derivative: $f'_-(-2) = 2(-2) = -4$
   - Right-hand derivative: $f'_+(-2) = -2(-2) = +4$
   - Since $-4 \neq 4$, **$f'(-2)$ does not exist**.

2. **At $x = 2$:**
   - Left-hand derivative: $f'_-(2) = -2(2) = -4$
   - Right-hand derivative: $f'_+(2) = 2(2) = +4$
   - Since $-4 \neq 4$, **$f'(2)$ does not exist**.

**Geometric justification:** Reflecting the middle portion of the parabola upward across the $x$-axis preserves the steepness of the curve at $x = \pm 2$ while abruptly **reversing the sign of the slope** (from $-4$ to $+4$ at both points). This creates two **sharp corners (cusps)** at $(-2, 0)$ and $(2, 0)$ where no unique tangent line exists. Therefore, $f$ is continuous everywhere, yet not differentiable at $x = -2$ and $x = 2$.

---

### Final Results

- **Domain:** $\mathbb{R}$
- **Symmetry:** Even (symmetric about the $y$-axis)
- **Zeros / Global minima:** $(-2, 0)$ and $(2, 0)$
- **Local maximum:** $(0, 4)$
- **Increasing:** $(-2, 0) \cup (2, \infty)$
- **Decreasing:** $(-\infty, -2) \cup (0, 2)$
- **Non-differentiable points:** $x = -2$ and $x = 2$ (sharp corners with one-sided slopes $-4$ and $+4$)