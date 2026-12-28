## Problem 14. A Piecewise-Defined Function

### Problem Definition
Let

$$
f(x) = \begin{cases} x + 1, & -1 \le x < 1, \\ 2, & 1 \le x \le 3. \end{cases}
$$

Sketch the graph, decide where to split the integral, compute

$$
\int_{-1}^{3} f(x)\,dx
$$

and verify the result geometrically.

---

### Detailed Mathematical Solution

#### Step 1: Understand the Graph and Decide Where to Split the Integral
Examine each piece of $f(x)$ on its interval:

- **On $[-1, 1)$:** $f(x) = x + 1$ is a straight line segment with slope $1$, starting at $(-1, 0)$ and approaching $(1, 2)$.
- **On $[1, 3]$:** $f(x) = 2$ is a horizontal line segment starting at $(1, 2)$ and ending at $(3, 2)$.

Notice that both pieces meet at $(1, 2)$, so $f(x)$ is continuous on $[-1, 3]$. However, the algebraic formula changes at **$x = 1$**, so we must split the integral at **$x = 1$** using the additivity property:

$$
\int_{-1}^{3} f(x)\,dx = \int_{-1}^{1} (x + 1)\,dx + \int_{1}^{3} 2\,dx.
$$

---

#### Step 2: Compute Each Integral Separately

1. **First integral on $[-1, 1]$:**

$$
\int_{-1}^{1} (x + 1)\,dx = \left[\frac{x^2}{2} + x\right]_{-1}^{1} = \left(\frac{1^2}{2} + 1\right) - \left(\frac{(-1)^2}{2} + (-1)\right)
$$

$$
= \left(\frac{1}{2} + 1\right) - \left(\frac{1}{2} - 1\right) = \frac{3}{2} - \left(-\frac{1}{2}\right) = \frac{4}{2} = 2.
$$

2. **Second integral on $[1, 3]$:**

$$
\int_{1}^{3} 2\,dx = \bigl[2x\bigr]_{1}^{3} = 2(3) - 2(1) = 6 - 2 = 4.
$$

3. **Total value:**

$$
\int_{-1}^{3} f(x)\,dx = 2 + 4 = 6.
$$

---

#### Step 3: Verify the Result Geometrically
Since $f(x) \ge 0$ on the entire interval $[-1, 3]$, the definite integral equals the exact geometric area under the graph:

- **On $[-1, 1]$:** The region is a **right triangle** with vertices $(-1, 0)$, $(1, 0)$, and $(1, 2)$:
  - Base: $b = 1 - (-1) = 2$
  - Height: $h = 2$
  - Area: $A_1 = \frac{1}{2} \cdot b \cdot h = \frac{1}{2} \cdot 2 \cdot 2 = 2$.

- **On $[1, 3]$:** The region is a **rectangle** with width $2$ and height $2$:
  - Width: $w = 3 - 1 = 2$
  - Height: $h = 2$
  - Area: $A_2 = w \cdot h = 2 \cdot 2 = 4$.

Adding the two geometric areas gives:

$$
A_{\text{total}} = A_1 + A_2 = 2 + 4 = 6.
$$

This matches our integral calculation exactly. *(As an extra check, the entire shape is a right trapezoid with parallel bases $4$ and $2$ and height $2$, whose area is $\frac{4 + 2}{2} \cdot 2 = 6$.)*

---

### Final Results

- **Split point:** $x = 1$
- **Sub-integrals:** $\int_{-1}^{1} (x + 1)\,dx = 2$ and $\int_{1}^{3} 2\,dx = 4$
- **Total integral:** $\int_{-1}^{3} f(x)\,dx = 6$
- **Geometric verification:** Triangle area ($2$) $+$ Rectangle area ($4$) $= 6$