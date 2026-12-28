## Problem 8. The Second Derivative

### Problem Definition
For

$$
f(x) = x^4 - 4x^2
$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

---

### Detailed Mathematical Solution

#### Step 1: Domain, Symmetry, and Zeros
Since $f(x)$ is a polynomial, its domain is $D_f = \mathbb{R}$. Because $f(-x) = (-x)^4 - 4(-x)^2 = x^4 - 4x^2 = f(x)$, $f$ is an **even function** (symmetric about the $y$-axis).

Find the zeros by factoring:

$$
x^4 - 4x^2 = x^2(x^2 - 4) = x^2(x - 2)(x + 2) = 0 \implies x = -2, \; 0, \; 2.
$$

So the $x$-intercepts are $(-2, 0)$, $(0, 0)$, and $(2, 0)$.

---

#### Step 2: First Derivative and Local Extrema
Compute $f'(x)$:

$$
f'(x) = 4x^3 - 8x = 4x(x^2 - 2) = 4x(x - \sqrt{2})(x + \sqrt{2}).
$$

Set $f'(x) = 0$ to find the critical points:

$$
x = -\sqrt{2}, \quad x = 0, \quad x = \sqrt{2}.
$$

Evaluate $f(x)$ at each critical point:

- $f(0) = 0 \implies (0, 0)$
- $f(\pm\sqrt{2}) = (\sqrt{2})^4 - 4(\sqrt{2})^2 = 4 - 8 = -4 \implies (-\sqrt{2}, -4)$ and $(\sqrt{2}, -4)$

Compute the second derivative to apply the **Second Derivative Test**:

$$
f''(x) = 12x^2 - 8 = 4(3x^2 - 2).
$$

Evaluate $f''(x)$ at each critical point:

- At $x = -\sqrt{2}$: $f''(-\sqrt{2}) = 12(2) - 8 = 16 > 0 \implies$ **local (and global) minimum** at $(-\sqrt{2}, -4)$
- At $x = 0$: $f''(0) = -8 < 0 \implies$ **local maximum** at $(0, 0)$
- At $x = \sqrt{2}$: $f''(\sqrt{2}) = 12(2) - 8 = 16 > 0 \implies$ **local (and global) minimum** at $(\sqrt{2}, -4)$

---

#### Step 3: Convexity, Concavity, and Inflection Points
Set $f''(x) = 0$:

$$
4(3x^2 - 2) = 0 \implies x^2 = \frac{2}{3} \implies x = \pm\sqrt{\frac{2}{3}} = \pm\frac{\sqrt{6}}{3} \approx \pm 0.816.
$$

Evaluate $f(x)$ at $x = \pm\sqrt{\frac{2}{3}}$:

$$
f\!\left(\pm\sqrt{\frac{2}{3}}\right) = \left(\frac{2}{3}\right)^2 - 4\left(\frac{2}{3}\right) = \frac{4}{9} - \frac{24}{9} = -\frac{20}{9} \approx -2.222.
$$

Sign analysis of $f''(x) = 4(3x^2 - 2)$:

| Interval / Point | Sign of $f''(x)$ | Curvature of $f(x)$ |
| :--- | :---: | :--- |
| $\left(-\infty, -\frac{\sqrt{6}}{3}\right)$ | Positive ($+$) | **Convex (concave up)** |
| $x = -\frac{\sqrt{6}}{3}$ | $0$ | **Inflection point** at $\left(-\frac{\sqrt{6}}{3}, -\frac{20}{9}\right)$ |
| $\left(-\frac{\sqrt{6}}{3}, \frac{\sqrt{6}}{3}\right)$ | Negative ($-$) | **Concave (concave down)** |
| $x = \frac{\sqrt{6}}{3}$ | $0$ | **Inflection point** at $\left(\frac{\sqrt{6}}{3}, -\frac{20}{9}\right)$ |
| $\left(\frac{\sqrt{6}}{3}, \infty\right)$ | Positive ($+$) | **Convex (concave up)** |

---

#### Step 4: Sketching the Graph
The graph has a symmetric **W-shape**:
- Comes down from $+\infty$ as $x \to -\infty$, crosses the $x$-axis at $(-2, 0)$, and reaches its left global minimum at **$(-\sqrt{2}, -4)$** (concave up throughout).
- Changes curvature at the left inflection point **$\left(-\frac{\sqrt{6}}{3}, -\frac{20}{9}\right)$** and arches up to the local maximum at **$(0, 0)$** (concave down).
- Changes curvature again at the right inflection point **$\left(\frac{\sqrt{6}}{3}, -\frac{20}{9}\right)$**, drops to the right global minimum at **$(\sqrt{2}, -4)$**, then rises through $(2, 0)$ toward $+\infty$ (concave up).

---

### Final Results

- **Local (and global) minima:** $(-\sqrt{2}, -4)$ and $(\sqrt{2}, -4)$
- **Local maximum:** $(0, 0)$
- **Convex (concave up):** $\left(-\infty, -\frac{\sqrt{6}}{3}\right)$ and $\left(\frac{\sqrt{6}}{3}, \infty\right)$
- **Concave (concave down):** $\left(-\frac{\sqrt{6}}{3}, \frac{\sqrt{6}}{3}\right)$
- **Inflection points:** $\left(-\frac{\sqrt{6}}{3}, -\frac{20}{9}\right)$ and $\left(\frac{\sqrt{6}}{3}, -\frac{20}{9}\right)$