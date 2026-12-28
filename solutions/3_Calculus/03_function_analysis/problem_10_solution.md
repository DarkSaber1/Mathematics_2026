## Problem 10. Complete Function Analysis

### Problem Definition
Perform a complete analysis of

$$
f(x) = \frac{x}{x^2 + 1}.
$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

---

### Detailed Mathematical Solution

#### Step 1: Domain
The denominator $x^2 + 1$ is strictly positive ($x^2 + 1 \ge 1 > 0$) for all real numbers $x$. Therefore, there are no restrictions and no vertical asymptotes:

$$
D_f = \mathbb{R}.
$$

---

#### Step 2: Symmetry
Test $f(-x)$:

$$
f(-x) = \frac{-x}{(-x)^2 + 1} = -\frac{x}{x^2 + 1} = -f(x).
$$

Therefore, $f(x)$ is an **odd function**, and its graph is symmetric with respect to the **origin $(0, 0)$**.

---

#### Step 3: Zeros and Sign
Set $f(x) = 0$:

$$
\frac{x}{x^2 + 1} = 0 \implies x = 0.
$$

- **Unique zero ($x$- and $y$-intercept):** $(0, 0)$.
- **Sign:** Since $x^2 + 1 > 0$ everywhere, $f(x) < 0$ for $x < 0$ and $f(x) > 0$ for $x > 0$.

---

#### Step 4: Limits and Asymptotes
Evaluate the limits as $x \to \pm\infty$:

$$
\lim_{x\to \pm\infty} \frac{x}{x^2 + 1} = \lim_{x\to \pm\infty} \frac{\frac{1}{x}}{1 + \frac{1}{x^2}} = 0.
$$

- **Horizontal asymptote:** $y = 0$ (the $x$-axis) as $x \to \pm\infty$.
  - As $x \to +\infty$, $f(x) \to 0^+$.
  - As $x \to -\infty$, $f(x) \to 0^-$.
- **Vertical / oblique asymptotes:** None.

---

#### Step 5: First Derivative, Monotonicity, and Extrema
Differentiate $f(x)$ using the **Quotient Rule**:

$$
f'(x) = \frac{1 \cdot (x^2 + 1) - x \cdot (2x)}{(x^2 + 1)^2} = \frac{1 - x^2}{(x^2 + 1)^2} = \frac{(1 - x)(1 + x)}{(x^2 + 1)^2}.
$$

Set $f'(x) = 0$:

$$
1 - x^2 = 0 \implies x = -1 \quad \text{or} \quad x = 1.
$$

Evaluate $f(x)$ at the critical points:

- $f(-1) = \frac{-1}{(-1)^2 + 1} = -\frac{1}{2} \implies \left(-1, -\frac{1}{2}\right)$
- $f(1) = \frac{1}{1^2 + 1} = \frac{1}{2} \implies \left(1, \frac{1}{2}\right)$

Since $(x^2 + 1)^2 > 0$ everywhere, the sign of $f'(x)$ depends only on $1 - x^2$:

| Interval / Point | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :--- |
| $(-\infty, -1)$ | Negative ($-$) | Strictly decreasing |
| $x = -1$ | $0$ | **Local & global minimum** at $\left(-1, -\frac{1}{2}\right)$ |
| $(-1, 1)$ | Positive ($+$) | Strictly increasing |
| $x = 1$ | $0$ | **Local & global maximum** at $\left(1, \frac{1}{2}\right)$ |
| $(1, \infty)$ | Negative ($-$) | Strictly decreasing |

- **Strictly increasing on:** $(-1, 1)$
- **Strictly decreasing on:** $(-\infty, -1)$ and $(1, \infty)$
- **Global minimum:** $\left(-1, -\frac{1}{2}\right)$
- **Global maximum:** $\left(1, \frac{1}{2}\right)$

---

#### Step 6: Second Derivative, Convexity, and Inflection Points
Differentiate $f'(x) = \frac{1 - x^2}{(x^2 + 1)^2}$ using the **Quotient Rule** and **Chain Rule**:

$$
f''(x) = \frac{(-2x)(x^2 + 1)^2 - (1 - x^2) \cdot 2(x^2 + 1)(2x)}{(x^2 + 1)^4}.
$$

Factor out $2x(x^2 + 1)$ from the numerator and cancel $(x^2 + 1)$:

$$
f''(x) = \frac{2x\bigl[-(x^2 + 1) - 2(1 - x^2)\bigr]}{(x^2 + 1)^3} = \frac{2x(x^2 - 3)}{(x^2 + 1)^3} = \frac{2x(x - \sqrt{3})(x + \sqrt{3})}{(x^2 + 1)^3}.
$$

Set $f''(x) = 0$:

$$
2x(x^2 - 3) = 0 \implies x = -\sqrt{3}, \quad x = 0, \quad x = \sqrt{3}.
$$

Evaluate $f(x)$ at each point:

- $f(-\sqrt{3}) = \frac{-\sqrt{3}}{3 + 1} = -\frac{\sqrt{3}}{4} \approx -0.433$
- $f(0) = 0$
- $f(\sqrt{3}) = \frac{\sqrt{3}}{3 + 1} = \frac{\sqrt{3}}{4} \approx 0.433$

Since $(x^2 + 1)^3 > 0$ everywhere, the sign of $f''(x)$ depends only on $2x(x^2 - 3)$:

| Interval / Point | Sign of $f''(x)$ | Curvature of $f(x)$ |
| :--- | :---: | :--- |
| $(-\infty, -\sqrt{3})$ | Negative ($-$) | **Concave (concave down)** |
| $x = -\sqrt{3}$ | $0$ | **Inflection point** at $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$ |
| $(-\sqrt{3}, 0)$ | Positive ($+$) | **Convex (concave up)** |
| $x = 0$ | $0$ | **Inflection point** at $(0, 0)$ |
| $(0, \sqrt{3})$ | Negative ($-$) | **Concave (concave down)** |
| $x = \sqrt{3}$ | $0$ | **Inflection point** at $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$ |
| $(\sqrt{3}, \infty)$ | Positive ($+$) | **Convex (concave up)** |

---

#### Step 7: Sketch of the Graph
- Starts just below the $x$-axis ($y \to 0^-$) as $x \to -\infty$, curving downward (concave down).
- Changes curvature at the inflection point $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$ and curves upward (concave up) down to the global minimum at **$\left(-1, -\frac{1}{2}\right)$**.
- Rises through the origin **$(0, 0)$** (also an inflection point with slope $f'(0) = 1$), switching to concave down.
- Reaches the global maximum at **$\left(1, \frac{1}{2}\right)$**, then decreases.
- Changes curvature at $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$ to concave up and approaches the positive $x$-axis from above ($y \to 0^+$) as $x \to +\infty$.

---

### Final Results

- **Domain:** $\mathbb{R}$
- **Symmetry:** Odd (symmetric about the origin)
- **Zero:** $(0, 0)$
- **Asymptotes:** Horizontal at $y = 0$; no vertical or oblique asymptotes
- **Increasing / Decreasing:** Increasing on $(-1, 1)$; decreasing on $(-\infty, -1) \cup (1, \infty)$
- **Extrema:** Global minimum $\left(-1, -\frac{1}{2}\right)$; global maximum $\left(1, \frac{1}{2}\right)$
- **Convex (up) / Concave (down):** Up on $(-\sqrt{3}, 0) \cup (\sqrt{3}, \infty)$; down on $(-\infty, -\sqrt{3}) \cup (0, \sqrt{3})$
- **Inflection points:** $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$, $(0, 0)$, and $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$