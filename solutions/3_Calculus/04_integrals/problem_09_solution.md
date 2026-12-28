## Problem 9. Definite Integral and Geometric Area

### Problem Definition
Compute

$$
\int_{-1}^{2} x\,dx.
$$

Then separately compute the areas of the parts of the graph below and above the $x$-axis and explain the difference between the definite integral and geometric area.

---

### Detailed Mathematical Solution

#### Step 1: Compute the Definite Integral
Find an antiderivative of $f(x) = x$, which is $F(x) = \frac{x^2}{2}$, and apply the Fundamental Theorem of Calculus:

$$
\int_{-1}^{2} x\,dx = \left[\frac{x^2}{2}\right]_{-1}^{2} = \frac{2^2}{2} - \frac{(-1)^2}{2} = \frac{4}{2} - \frac{1}{2} = \frac{3}{2}.
$$

---

#### Step 2: Compute the Geometric Areas Separately
The function $f(x) = x$ crosses the $x$-axis at $x = 0$:

- On $[-1, 0]$, $f(x) \le 0$ (the graph is **below** the $x$-axis).
- On $[0, 2]$, $f(x) \ge 0$ (the graph is **above** the $x$-axis).

1. **Area below the $x$-axis ($A_1$, on $[-1, 0]$):**

$$
A_1 = \left|\int_{-1}^{0} x\,dx\right| = \left|\left[\frac{x^2}{2}\right]_{-1}^{0}\right| = \left|0 - \frac{1}{2}\right| = \frac{1}{2}.
$$

*(Geometrically, this is a right triangle with base $1$ and height $1$, so $A_1 = \frac{1}{2} \cdot 1 \cdot 1 = \frac{1}{2}$.)*

2. **Area above the $x$-axis ($A_2$, on $[0, 2]$):**

$$
A_2 = \int_{0}^{2} x\,dx = \left[\frac{x^2}{2}\right]_{0}^{2} = \frac{4}{2} - 0 = 2.
$$

*(Geometrically, this is a right triangle with base $2$ and height $2$, so $A_2 = \frac{1}{2} \cdot 2 \cdot 2 = 2$.)*

3. **Total geometric area ($A_{\text{total}}$):**

$$
A_{\text{total}} = \int_{-1}^{2} |x|\,dx = A_1 + A_2 = \frac{1}{2} + 2 = \frac{5}{2}.
$$

---

#### Step 3: Explain the Difference
- The **definite integral** measures **net signed area** (accumulation): regions above the $x$-axis contribute positively ($+A_2$), while regions below the $x$-axis contribute negatively ($-A_1$). Thus:

$$
\int_{-1}^{2} x\,dx = A_2 - A_1 = 2 - \frac{1}{2} = \frac{3}{2}.
$$

- The **geometric area** is always **nonnegative**: every region counts positively regardless of whether it lies above or below the $x$-axis. Thus:

$$
A_{\text{total}} = A_1 + A_2 = \frac{1}{2} + 2 = \frac{5}{2}.
$$

---

### Final Results

- **Definite integral (net signed area):** $\int_{-1}^{2} x\,dx = \frac{3}{2}$
- **Area below the $x$-axis:** $A_1 = \frac{1}{2}$
- **Area above the $x$-axis:** $A_2 = 2$
- **Total geometric area:** $A_{\text{total}} = \frac{5}{2}$