## Problem 9. A Logarithm and the Chain Rule

### Problem Definition
For

$$
f(x) = \ln(x^2 + 1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x < 0$, $x = 0$, and $x > 0$, and describe qualitatively how the function behaves around zero.

---

### Detailed Mathematical Solution

#### Step 1: Check the Domain
Since $x^2 \ge 0$ for all real $x$, we have $x^2 + 1 \ge 1 > 0$ everywhere. Therefore, the natural logarithm is defined for all real numbers:

$$
D_f = \mathbb{R}.
$$

---

#### Step 2: Compute the Derivative Using the Chain Rule
Identify the outer and inner functions:

- **Outer function:** $g(u) = \ln u \implies g'(u) = \frac{1}{u}$
- **Inner function:** $u(x) = x^2 + 1 \implies u'(x) = 2x$

By the **Chain Rule** ($f'(x) = g'(u(x)) \cdot u'(x)$):

$$
f'(x) = \frac{1}{x^2 + 1} \cdot 2x = \frac{2x}{x^2 + 1}.
$$

---

#### Step 3: Sign Analysis of $f'(x)$
Observe the denominator $x^2 + 1$: it is **strictly positive** ($x^2 + 1 > 0$) for every real number $x$. Therefore, the sign of $f'(x)$ is determined entirely by the numerator $2x$:

| Interval / Point | Sign of $2x$ | Sign of $x^2 + 1$ | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :---: | :--- |
| $x < 0$ | Negative ($-$) | Positive ($+$) | **Negative ($-$)** | Decreasing |
| $x = 0$ | $0$ | Positive ($+$) | **Zero ($0$)** | Horizontal tangent (critical point) |
| $x > 0$ | Positive ($+$) | Positive ($+$) | **Positive ($+$)** | Increasing |

---

#### Step 4: Qualitative Behavior Around Zero
- To the **left of $0$** ($x < 0$), $f'(x) < 0$, so the function $f(x)$ is **strictly decreasing** as $x$ approaches $0$.
- **At $x = 0$**, $f'(0) = 0$, so the tangent line is horizontal at the point $(0, f(0)) = (0, \ln 1) = (0, 0)$.
- To the **right of $0$** ($x > 0$), $f'(x) > 0$, so the function $f(x)$ is **strictly increasing** as $x$ moves away from $0$.

Because $f(x)$ switches from decreasing to increasing at $x = 0$, the function has a **local (and global) minimum** at $(0, 0)$. Moreover, since $f(-x) = \ln((-x)^2 + 1) = f(x)$, the graph is symmetric about the $y$-axis (an even function).

---

### Final Results

- **Derivative:** $f'(x) = \frac{2x}{x^2 + 1}$
- **Signs:** $f'(x) < 0$ for $x < 0$, $f'(0) = 0$, and $f'(x) > 0$ for $x > 0$
- **Behavior around $0$:** Decreases toward $(0, 0)$, has a horizontal tangent and global minimum at $(0, 0)$, then increases