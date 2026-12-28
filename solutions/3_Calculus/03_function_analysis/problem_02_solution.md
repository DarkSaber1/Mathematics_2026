## Problem 2. A Parabola from the Perspective of the Derivative

### Problem Definition
For $f(x) = x^2 - 4x + 1$, find the minimum using the derivative. Compare the result with the vertex form and explain why both approaches lead to the same point.

---

### Detailed Mathematical Solution

#### Step 1: Find the Minimum Using the Derivative
Since $f(x)$ is a polynomial, its domain is $D_f = \mathbb{R}$. Compute the first derivative:

$$
f'(x) = 2x - 4.
$$

Set $f'(x) = 0$ to find the critical point:

$$
2x - 4 = 0 \implies x = 2.
$$

Check the sign of $f'(x)$ around $x = 2$:

- For $x < 2$: $f'(x) < 0$ (strictly decreasing)
- For $x > 2$: $f'(x) > 0$ (strictly increasing)

Thus, $f(x)$ attains its **global minimum** at $x = 2$. Evaluate the function at $x = 2$:

$$
f(2) = 2^2 - 4(2) + 1 = 4 - 8 + 1 = -3.
$$

So the minimum point is **$(2, -3)$**.

---

#### Step 2: Compare with the Vertex Form
Complete the square to rewrite $f(x)$ in vertex form $f(x) = a(x - h)^2 + k$:

$$
f(x) = (x^2 - 4x + 4) - 4 + 1 = (x - 2)^2 - 3.
$$

Since $(x - 2)^2 \ge 0$ for all real numbers $x$, the smallest possible value of $f(x)$ occurs when $(x - 2)^2 = 0$, i.e., at $x = 2$, giving $f(2) = -3$.

The vertex is **$(2, -3)$**, which matches the derivative method exactly.

---

#### Step 3: Why Both Approaches Lead to the Same Point
Geometrically, the vertex of a parabola is the unique turning point where the curve stops decreasing and starts increasing. At this point, the tangent line to the parabola is **horizontal** (slope equals $0$).

- The **derivative method** locates this point analytically by solving $f'(x) = 0$ for where the slope is zero.
- The **vertex form** locates this point algebraically by isolating the nonnegative square term $(x - h)^2$, whose minimum value is $0$ at $x = h$. Differentiating $a(x - h)^2 + k$ gives $2a(x - h)$, which vanishes at the exact same point $x = h$.

---

### Final Results

- **Minimum (via derivative):** $(2, -3)$
- **Vertex form:** $f(x) = (x - 2)^2 - 3$, vertex $(2, -3)$
- **Conclusion:** Both methods find the unique point where the parabola has a horizontal tangent line and switches from decreasing to increasing.