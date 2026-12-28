## Problem 3. A Rational Function

### Problem Definition
Analyze the domain, zeros, asymptotes, and monotonicity of

$$
f(x) = \frac{x + 1}{x - 2}.
$$

Finally, sketch a graph consistent with all the information obtained.

---

### Detailed Mathematical Solution

#### Step 1: Domain
The denominator cannot be zero:

$$
x - 2 \neq 0 \implies x \neq 2.
$$

Therefore, the domain is:

$$
D_f = \mathbb{R} \setminus \{2\} = (-\infty, 2) \cup (2, \infty).
$$

---

#### Step 2: Zeros and $y$-Intercept
- **Zero ($x$-intercept):** Set $f(x) = 0$ (the numerator equals zero while the denominator is nonzero):

$$
x + 1 = 0 \implies x = -1.
$$

  So the $x$-intercept is **$(-1, 0)$**.

- **$y$-intercept:** Evaluate $f(0)$:

$$
f(0) = \frac{0 + 1}{0 - 2} = -\frac{1}{2}.
$$

  So the $y$-intercept is **$\left(0, -\frac{1}{2}\right)$**.

---

#### Step 3: Asymptotes
1. **Vertical asymptote:** Check the one-sided limits as $x \to 2$:

$$
\lim_{x\to 2^-} \frac{x + 1}{x - 2} = \frac{3}{0^-} = -\infty, \qquad \lim_{x\to 2^+} \frac{x + 1}{x - 2} = \frac{3}{0^+} = +\infty.
$$

   Therefore, **$x = 2$** is a vertical asymptote.

2. **Horizontal asymptote:** Evaluate the limits as $x \to \pm\infty$:

$$
\lim_{x\to \pm\infty} \frac{x + 1}{x - 2} = \lim_{x\to \pm\infty} \frac{1 + \frac{1}{x}}{1 - \frac{2}{x}} = 1.
$$

   Therefore, **$y = 1$** is a horizontal asymptote.

---

#### Step 4: Derivative and Monotonicity
Differentiate $f(x)$ using the Quotient Rule:

$$
f'(x) = \frac{1 \cdot (x - 2) - (x + 1) \cdot 1}{(x - 2)^2} = \frac{x - 2 - x - 1}{(x - 2)^2} = -\frac{3}{(x - 2)^2}.
$$

Since $(x - 2)^2 > 0$ for all $x \neq 2$, we have:

$$
f'(x) < 0 \quad \text{for all } x \in D_f.
$$

Because the domain consists of two disjoint intervals, we state monotonicity separately on each interval:

- **Strictly decreasing on:** $(-\infty, 2)$
- **Strictly decreasing on:** $(2, \infty)$
- **Extrema:** None (since $f'(x)$ is never zero and never changes sign on either interval).

---

#### Step 5: Sketching the Graph
The graph is a hyperbola with two branches separated by the vertical asymptote $x = 2$ and bounded horizontally by $y = 1$:

- **Left branch ($x < 2$):** Starts just below the horizontal asymptote $y = 1$ as $x \to -\infty$, decreases through $(-1, 0)$ and $\left(0, -\frac{1}{2}\right)$, and plunges toward $-\infty$ as $x \to 2^-$.
- **Right branch ($x > 2$):** Comes down from $+\infty$ as $x \to 2^+$, decreases continuously, and approaches the horizontal asymptote $y = 1$ from above as $x \to +\infty$.

---

### Final Results

- **Domain:** $\mathbb{R} \setminus \{2\}$
- **Zero:** $(-1, 0)$ (and $y$-intercept $\left(0, -\frac{1}{2}\right)$)
- **Asymptotes:** Vertical at $x = 2$; horizontal at $y = 1$
- **Monotonicity:** Strictly decreasing on $(-\infty, 2)$ and strictly decreasing on $(2, \infty)$
- **Extrema:** None