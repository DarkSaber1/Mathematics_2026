## Problem 13. An Integral Depending on the Upper Limit

### Problem Definition
Let

$$
F(x) = \int_{0}^{x} (t^2 + 1)\,dt.
$$

Determine $F(x)$, compute $F'(x)$, and compare the result with the integrand. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

---

### Detailed Mathematical Solution

#### Step 1: Determine $F(x)$
Find an antiderivative of the integrand $f(t) = t^2 + 1$ with respect to $t$:

$$
\int (t^2 + 1)\,dt = \frac{t^3}{3} + t.
$$

Evaluate this antiderivative from the lower limit $t = 0$ to the upper limit $t = x$:

$$
F(x) = \left[\frac{t^3}{3} + t\right]_{0}^{x} = \left(\frac{x^3}{3} + x\right) - \left(\frac{0^3}{3} + 0\right)
$$

$$
F(x) = \frac{x^3}{3} + x.
$$

---

#### Step 2: Compute $F'(x)$
Differentiate $F(x)$ with respect to $x$ using the Power Rule:

$$
F'(x) = \frac{d}{dx}\left(\frac{x^3}{3} + x\right) = \frac{3x^2}{3} + 1 = x^2 + 1.
$$

---

#### Step 3: Compare $F'(x)$ with the Integrand
Comparing our derivative with the original integrand $f(t) = t^2 + 1$:

$$
F'(x) = x^2 + 1 = f(x).
$$

They are the **exact same function**, simply evaluated at the upper limit $x$ instead of the dummy integration variable $t$. This is a direct illustration of the **First Fundamental Theorem of Calculus**:

$$
\frac{d}{dx}\left(\int_{a}^{x} f(t)\,dt\right) = f(x).
$$

---

#### Step 4: Geometric Explanation of the Rate of Increase
Think of $F(x) = \int_{0}^{x} (t^2 + 1)\,dt$ as the total area accumulated under the curve $y = t^2 + 1$ from $0$ up to $x$.

If we move the right boundary slightly forward from $x$ to $x + \Delta x$, we add a very thin vertical strip of area $\Delta F = F(x + \Delta x) - F(x)$. This thin strip is nearly a rectangle with:

- **Width:** $\Delta x$
- **Height:** $f(x) = x^2 + 1$ (the height of the curve at the right edge)

Therefore, the added area is approximately:

$$
\Delta F \approx f(x) \cdot \Delta x \implies \frac{\Delta F}{\Delta x} \approx f(x).
$$

As $\Delta x \to 0$, the approximation becomes exact, giving $F'(x) = f(x)$. In short, **where the curve is taller, a tiny step to the right sweeps out more new area; where the curve is shorter, the same step sweeps out less new area.** That is why the height of the function equals the local rate of growth of the accumulated area.

---

### Final Results

- **Accumulation function:** $F(x) = \frac{x^3}{3} + x$
- **Derivative:** $F'(x) = x^2 + 1$
- **Comparison:** $F'(x) = f(x)$ (the derivative of the integral recovers the integrand evaluated at the upper limit)