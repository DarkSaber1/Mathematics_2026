## Problem 10. Definite Integral and Checking the Result

### Problem Definition
Before carrying out the exact calculation, estimate the possible range of values of the integral

$$
\int_{0}^{2} (x^2 + 1)\,dx,
$$

using

$$
1 \le x^2 + 1 \le 5
$$

on $[0, 2]$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

---

### Detailed Mathematical Solution

#### Step 1: Estimate the Range of the Integral
If a continuous function satisfies $m \le f(x) \le M$ on an interval $[a, b]$, then the **Comparison Property of Definite Integrals** guarantees:

$$
m(b - a) \le \int_{a}^{b} f(x)\,dx \le M(b - a).
$$

Here, $a = 0$, $b = 2$ (so the interval length is $b - a = 2 - 0 = 2$), the lower bound is $m = 1$, and the upper bound is $M = 5$.

Multiply each part of the inequality $1 \le x^2 + 1 \le 5$ by the interval length $2$:

$$
1 \cdot (2 - 0) \le \int_{0}^{2} (x^2 + 1)\,dx \le 5 \cdot (2 - 0)
$$

$$
2 \le \int_{0}^{2} (x^2 + 1)\,dx \le 10.
$$

Thus, the exact value of the integral must lie somewhere between **$2$** and **$10$**.

*(Geometrically, the area under the curve on $[0, 2]$ is trapped between a rectangle of width $2$, height $1$ and a rectangle of width $2$, height $5$.)*

---

#### Step 2: Compute the Exact Value of the Integral
Find an antiderivative of $x^2 + 1$:

$$
F(x) = \frac{x^3}{3} + x.
$$

Apply the Fundamental Theorem of Calculus on $[0, 2]$:

$$
\int_{0}^{2} (x^2 + 1)\,dx = \left[\frac{x^3}{3} + x\right]_{0}^{2} = \left(\frac{2^3}{3} + 2\right) - \left(\frac{0^3}{3} + 0\right)
$$

$$
= \frac{8}{3} + 2 = \frac{8}{3} + \frac{6}{3} = \frac{14}{3} \approx 4.67.
$$

---

#### Step 3: Compare with the Estimate
Check whether the exact result lies inside the predicted interval $[2, 10]$:

$$
2 \le \frac{14}{3} \le 10 \quad \left(2 \le 4.67 \le 10\right).
$$

The exact value sits comfortably inside the predicted range, which is consistent with our estimate.

---

#### Step 4: What Type of Error Can This Check Detect?
This sanity check quickly catches **gross computational errors**, such as:

- **Sign errors:** Getting a negative value when the integrand is strictly positive on $[0, 2]$.
- **Missing or wrong coefficients/exponents:** For example, forgetting to divide by $3$ when integrating $x^2$ (giving $8 + 2 = 10$, hitting the unrealistic upper bound of a constant $5$) or forgetting to integrate the constant $1$ (giving $\frac{8}{3} \approx 2.67$, suspiciously close to the lower bound).
- **Swapped limits of integration:** Getting $-\frac{14}{3}$, which violates the lower bound $2$.
- **Decimal or fraction arithmetic slips:** Any result smaller than $2$ or larger than $10$ is immediately proven incorrect.

---

### Final Results

- **Estimated range:** $2 \le \int_{0}^{2} (x^2 + 1)\,dx \le 10$
- **Exact value:** $\int_{0}^{2} (x^2 + 1)\,dx = \frac{14}{3} \approx 4.67$
- **Comparison:** $\frac{14}{3} \in [2, 10]$ (consistent with the estimate)