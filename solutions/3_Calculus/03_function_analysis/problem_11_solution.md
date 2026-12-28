## Problem 11. A Parameter and the Number of Extrema

### Problem Definition
For

$$
f_a(x) = x^3 - 3ax
$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

---

### Detailed Mathematical Solution

#### Step 1: Domain and First Derivative
For every real parameter $a \in \mathbb{R}$, $f_a(x)$ is a cubic polynomial with domain $D_f = \mathbb{R}$.

Compute the first derivative with respect to $x$:

$$
f_a'(x) = 3x^2 - 3a = 3(x^2 - a).
$$

To find the critical points, solve $f_a'(x) = 0$:

$$
x^2 - a = 0 \implies x^2 = a.
$$

The number of real solutions depends on the sign of the parameter $a$, giving **three distinct cases**: $a < 0$, $a = 0$, and $a > 0$.

---

#### Step 2: Case Analysis

##### Case 1: $a < 0$
Since $x^2 \ge 0$ for all real $x$ and $a < 0$, the equation $x^2 = a$ has **no real solutions**.

- **Number of critical points:** $0$
- **Sign of $f_a'(x)$:** Since $x^2 - a > 0$ for all $x \in \mathbb{R}$, we have $f_a'(x) > 0$ everywhere.
- **Behavior:** $f_a(x)$ is **strictly increasing on $\mathbb{R}$** and has **no local extrema**.

---

##### Case 2: $a = 0$
The function becomes $f_0(x) = x^3$, and $f_0'(x) = 3x^2 = 0$ has **one repeated real solution**: $x = 0$.

- **Number of critical points:** $1$ (at $x = 0$)
- **Sign of $f_0'(x)$:** $f_0'(x) = 3x^2 > 0$ for all $x \neq 0$, and $f_0'(0) = 0$.
- **Character:** Because $f_0'(x)$ does not change sign across $x = 0$, the point $(0, 0)$ is **not a local extremum**. Since $f_0''(x) = 6x$ changes sign at $x = 0$, **$(0, 0)$ is a horizontal inflection point (saddle point)**.
- **Behavior:** $f_0(x)$ is strictly increasing on $\mathbb{R}$.

---

##### Case 3: $a > 0$
The equation $x^2 = a$ has **two distinct real solutions**:

$$
x_1 = -\sqrt{a} \quad \text{and} \quad x_2 = \sqrt{a}.
$$

Evaluate the function at both critical points:

- $f_a(-\sqrt{a}) = (-\sqrt{a})^3 - 3a(-\sqrt{a}) = -a\sqrt{a} + 3a\sqrt{a} = 2a\sqrt{a}$
- $f_a(\sqrt{a}) = (\sqrt{a})^3 - 3a(\sqrt{a}) = a\sqrt{a} - 3a\sqrt{a} = -2a\sqrt{a}$

Factor $f_a'(x) = 3(x - \sqrt{a})(x + \sqrt{a})$. Since this is an upward-opening parabola, it is positive outside the roots and negative between them:

| Interval / Point | Sign of $f_a'(x)$ | Behavior of $f_a(x)$ |
| :--- | :---: | :--- |
| $(-\infty, -\sqrt{a})$ | Positive ($+$) | Strictly increasing |
| $x = -\sqrt{a}$ | $0$ | **Local maximum** at $(-\sqrt{a}, 2a\sqrt{a})$ |
| $(-\sqrt{a}, \sqrt{a})$ | Negative ($-$) | Strictly decreasing |
| $x = \sqrt{a}$ | $0$ | **Local minimum** at $(\sqrt{a}, -2a\sqrt{a})$ |
| $(\sqrt{a}, \infty)$ | Positive ($+$) | Strictly increasing |

- **Number of critical points:** $2$
- **Character:** One **local maximum** at $(-\sqrt{a}, 2a\sqrt{a})$ and one **local minimum** at $(\sqrt{a}, -2a\sqrt{a})$.

---

#### Step 3: Why the Structure of the Graph Changes
Geometrically, adding the term $-3ax$ shifts the derivative parabola $y = 3x^2 - 3a$ vertically:
- When **$a < 0$**, the parabola lies completely **above** the $x$-axis, so the slope $f_a'(x)$ is always positive and the cubic climbs smoothly without ever flattening out.
- When **$a = 0$**, the parabola just **touches** the $x$-axis at the origin, creating a single moment of zero slope (a horizontal inflection point) without reversing direction.
- When **$a > 0$**, the parabola dips **below** the $x$-axis, producing two roots where the slope changes sign—transforming the monotonic curve into an S-shaped cubic with a local maximum and a local minimum.

---

### Final Results

| Parameter Case | Critical Points | Character / Extrema |
| :--- | :---: | :--- |
| **$a < 0$** | $0$ | No extrema; strictly increasing on $\mathbb{R}$ |
| **$a = 0$** | $1$ ($x = 0$) | No extremum; horizontal inflection point at $(0, 0)$ |
| **$a > 0$** | $2$ ($x = \pm\sqrt{a}$) | Local maximum at $(-\sqrt{a}, 2a\sqrt{a})$; local minimum at $(\sqrt{a}, -2a\sqrt{a})$ |