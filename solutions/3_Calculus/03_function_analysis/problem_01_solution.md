## Problem 1. A Cubic Polynomial

### Problem Definition
Analyze the monotonicity and extrema of

$$
f(x) = x^3 - 3x^2 + 2.
$$

Sketch the graph based on the results and mark the critical points.

---

### Detailed Mathematical Solution

#### Step 1: Domain and First Derivative
Since $f(x)$ is a polynomial, its domain is all real numbers:

$$
D_f = \mathbb{R}.
$$

Compute the first derivative using the Power Rule:

$$
f'(x) = 3x^2 - 6x = 3x(x - 2).
$$

---

#### Step 2: Find the Critical Points
Set $f'(x) = 0$:

$$
3x(x - 2) = 0 \implies x = 0 \quad \text{or} \quad x = 2.
$$

Evaluate the function $f(x)$ at each critical point:

- At $x = 0$: $f(0) = 0^3 - 3(0)^2 + 2 = 2 \implies (0, 2)$
- At $x = 2$: $f(2) = 2^3 - 3(2)^2 + 2 = 8 - 12 + 2 = -2 \implies (2, -2)$

---

#### Step 3: Sign Analysis of $f'(x)$ and Monotonicity
The critical points $x = 0$ and $x = 2$ divide the real line into three intervals. Since $f'(x) = 3x(x - 2)$ is an upward-opening parabola, it is positive outside the roots and negative between them:

| Interval / Point | Sign of $f'(x) = 3x(x-2)$ | Behavior of $f(x)$ |
| :--- | :---: | :--- |
| $(-\infty, 0)$ | Positive ($+$) | Strictly increasing |
| $x = 0$ | $0$ | **Local maximum** at $(0, 2)$ |
| $(0, 2)$ | Negative ($-$) | Strictly decreasing |
| $x = 2$ | $0$ | **Local minimum** at $(2, -2)$ |
| $(2, \infty)$ | Positive ($+$) | Strictly increasing |

- **Strictly increasing on:** $(-\infty, 0)$ and $(2, \infty)$
- **Strictly decreasing on:** $(0, 2)$

---

#### Step 4: Additional Features for Sketching the Graph
1. **End behavior:**
   - As $x \to -\infty$, $f(x) \to -\infty$.
   - As $x \to +\infty$, $f(x) \to +\infty$.
2. **Inflection point (optional check):**
   - $f''(x) = 6x - 6 = 0 \implies x = 1$.
   - $f(1) = 1 - 3 + 2 = 0$, so $(1, 0)$ is the inflection point (and also an $x$-intercept).
3. **Graph sketch:**
   - The curve rises from $-\infty$ up to the local maximum at **$(0, 2)$**.
   - It then falls through the inflection point $(1, 0)$ down to the local minimum at **$(2, -2)$**.
   - Finally, it rises again toward $+\infty$.

---

### Final Results

- **Increasing:** $(-\infty, 0) \cup (2, \infty)$
- **Decreasing:** $(0, 2)$
- **Local maximum:** $(0, 2)$
- **Local minimum:** $(2, -2)$