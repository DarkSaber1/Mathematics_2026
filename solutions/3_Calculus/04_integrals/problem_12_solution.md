## Problem 12. Symmetry, Sign, and Absolute Value

### Problem Definition
Compare

$$
\int_{-2}^{2} x\,dx
$$

and

$$
\int_{-2}^{2} |x|\,dx.
$$

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

---

### Detailed Mathematical Solution

#### Step 1: Predict the Results from Symmetry and Geometry
The integration interval $[-2, 2]$ is **symmetric about the origin ($x = 0$)**:

1. **For $f(x) = x$ (odd function):**
   - Since $f(-x) = -x = -f(x)$, the graph is symmetric with respect to the **origin**.
   - On $[-2, 0]$, the graph forms a right triangle **below** the $x$-axis (base $2$, height $2$, area $2$).
   - On $[0, 2]$, the graph forms an identical right triangle **above** the $x$-axis (base $2$, height $2$, area $2$).
   - **Prediction:** The negative signed area and positive signed area cancel each other out, so $\int_{-2}^{2} x\,dx = 0$.

2. **For $g(x) = |x|$ (even function):**
   - Since $g(-x) = |-x| = |x| = g(x)$, the graph is symmetric with respect to the **$y$-axis**.
   - The left triangle from $[-2, 0]$ is reflected upward above the $x$-axis, so **both** triangles lie above the $x$-axis.
   - **Prediction:** Both areas add together instead of canceling, so $\int_{-2}^{2} |x|\,dx = 2 \int_{0}^{2} x\,dx = 2 + 2 = 4$.

---

#### Step 2: Compute $\int_{-2}^{2} x\,dx$
Using the antiderivative $\frac{x^2}{2}$:

$$
\int_{-2}^{2} x\,dx = \left[\frac{x^2}{2}\right]_{-2}^{2} = \frac{2^2}{2} - \frac{(-2)^2}{2} = \frac{4}{2} - \frac{4}{2} = 2 - 2 = 0.
$$

This matches our prediction.

---

#### Step 3: Compute $\int_{-2}^{2} |x|\,dx$
Rewrite $|x|$ as a piecewise function and split the integral at $x = 0$:

$$
\int_{-2}^{2} |x|\,dx = \int_{-2}^{0} (-x)\,dx + \int_{0}^{2} x\,dx.
$$

Evaluate each integral separately:

$$
\int_{-2}^{0} (-x)\,dx = \left[-\frac{x^2}{2}\right]_{-2}^{0} = 0 - \left(-\frac{(-2)^2}{2}\right) = 0 - (-2) = 2
$$

$$
\int_{0}^{2} x\,dx = \left[\frac{x^2}{2}\right]_{0}^{2} = \frac{2^2}{2} - 0 = 2
$$

Add the two results:

$$
\int_{-2}^{2} |x|\,dx = 2 + 2 = 4.
$$

This also matches our prediction.

---

#### Step 4: Explain the Difference
- The integral $\int_{-2}^{2} x\,dx = 0$ computes **net signed area**. Because $f(x) = x$ is an **odd function** integrated over a symmetric interval, the negative contribution on $[-2, 0]$ ($-2$) completely cancels the positive contribution on $[0, 2]$ ($+2$).
- The integral $\int_{-2}^{2} |x|\,dx = 4$ computes **total geometric area**. Taking the absolute value turns the odd function into an **even function**, making every part of the integrand nonnegative so the two identical triangular regions ($2$ and $2$) reinforce each other instead of canceling.

---

### Final Results

- **$\int_{-2}^{2} x\,dx = 0$** (odd function over a symmetric interval; signed areas cancel)
- **$\int_{-2}^{2} |x|\,dx = 4$** (even function; total geometric area doubles the integral on $[0, 2]$)