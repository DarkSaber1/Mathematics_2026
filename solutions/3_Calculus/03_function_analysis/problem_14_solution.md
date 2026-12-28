## Problem 14. Reconstructing Information from the Derivative

### Problem Definition
It is known that

$$
f'(x) = (x - 1)(x + 2).
$$

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

$$
g(x) = \frac{x^3}{3} + \frac{x^2}{2} - 2x
$$

verify that $g'(x) = (x - 1)(x + 2)$, and compare the specific graph with the earlier qualitative sketch.

---

### Detailed Mathematical Solution

#### Step 1: Critical Points and Sign Analysis of $f'(x)$
Set $f'(x) = 0$:

$$
(x - 1)(x + 2) = 0 \implies x = -2 \quad \text{or} \quad x = 1.
$$

Since $f'(x) = (x - 1)(x + 2) = x^2 + x - 2$ is an upward-opening parabola, it is positive outside its roots and negative between them:

| Interval / Point | Sign of $x + 2$ | Sign of $x - 1$ | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :---: | :--- |
| $(-\infty, -2)$ | Negative ($-$) | Negative ($-$) | **Positive ($+$)** | Strictly increasing |
| $x = -2$ | $0$ | Negative ($-$) | **$0$** | **Local maximum** |
| $(-2, 1)$ | Positive ($+$) | Negative ($-$) | **Negative ($-$)** | Strictly decreasing |
| $x = 1$ | Positive ($+$) | $0$ | **$0$** | **Local minimum** |
| $(1, \infty)$ | Positive ($+$) | Positive ($+$) | **Positive ($+$)** | Strictly increasing |

- **Strictly increasing on:** $(-\infty, -2)$ and $(1, \infty)$
- **Strictly decreasing on:** $(-2, 1)$
- **Local maximum:** at **$x = -2$**
- **Local minimum:** at **$x = 1$**

*(Note: Knowing only $f'(x)$ determines the $x$-coordinates of the extrema and the shape of $f(x)$, but not its vertical position—any vertical shift $f(x) + C$ has the exact same derivative.)*

---

#### Step 2: Qualitative Shape of $f(x)$
Also note the second derivative:

$$
f''(x) = \frac{d}{dx}[x^2 + x - 2] = 2x + 1.
$$

Setting $f''(x) = 0$ gives an **inflection point** at **$x = -\frac{1}{2}$** (switching from concave down on $\left(-\infty, -\frac{1}{2}\right)$ to concave up on $\left(-\frac{1}{2}, \infty\right)$).

Qualitatively, any function $f(x)$ with this derivative is an **S-shaped cubic curve** that:
1. Rises from $-\infty$ up to a local maximum at $x = -2$.
2. Falls through an inflection point at $x = -\frac{1}{2}$ down to a local minimum at $x = 1$.
3. Rises again toward $+\infty$ for $x > 1$.

---

#### Step 3: Verify $g'(x)$ for $g(x) = \frac{x^3}{3} + \frac{x^2}{2} - 2x$
Differentiate $g(x)$ term by term using the Power Rule:

$$
g'(x) = \frac{3x^2}{3} + \frac{2x}{2} - 2 = x^2 + x - 2.
$$

Factor the quadratic:

$$
x^2 + x - 2 = (x - 1)(x + 2).
$$

This matches $f'(x) = (x - 1)(x + 2)$ exactly.

---

#### Step 4: Compare the Specific Graph of $g(x)$ with the Qualitative Sketch
Because $g'(x) = f'(x)$, $g(x)$ shares the exact same monotonicity, inflection $x$-coordinate, and extrema $x$-coordinates as our qualitative sketch—now anchored at specific $y$-values (fixing the integration constant to $C = 0$, so $g(0) = 0$):

- **Local maximum:**
  $$
  g(-2) = \frac{(-2)^3}{3} + \frac{(-2)^2}{2} - 2(-2) = -\frac{8}{3} + 2 + 4 = \frac{10}{3} \approx 3.333 \implies \left(-2, \frac{10}{3}\right)
  $$
- **Local minimum:**
  $$
  g(1) = \frac{1^3}{3} + \frac{1^2}{2} - 2(1) = \frac{1}{3} + \frac{1}{2} - 2 = -\frac{7}{6} \approx -1.167 \implies \left(1, -\frac{7}{6}\right)
  $$
- **Inflection point:**
  $$
  g\!\left(-\frac{1}{2}\right) = -\frac{1}{24} + \frac{1}{8} + 1 = \frac{13}{12} \approx 1.083 \implies \left(-\frac{1}{2}, \frac{13}{12}\right)
  $$
- **$y$-intercept:** $g(0) = 0 \implies (0, 0)$.

---

### Final Results

- **Increasing:** $(-\infty, -2) \cup (1, \infty)$
- **Decreasing:** $(-2, 1)$
- **Extrema locations:** Local maximum at $x = -2$; local minimum at $x = 1$
- **Specific function $g(x)$:** Matches $g'(x) = (x - 1)(x + 2)$ and anchors the qualitative sketch with local maximum $\left(-2, \frac{10}{3}\right)$, local minimum $\left(1, -\frac{7}{6}\right)$, and $g(0) = 0$