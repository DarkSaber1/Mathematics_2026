## Problem 2. Powers, Roots, and the Domain

### Problem Definition
Compute

$$
\int\left(2\sqrt{x} + \frac{3}{x^2} - x^{1/3}\right)\,dx.
$$

First rewrite the terms as powers, determine the domain of the original expression, and verify the result by differentiation.

---

### Detailed Mathematical Solution

#### Step 1: Determine the Domain of the Original Expression
Examine each term in the integrand:

- $2\sqrt{x}$ requires $x \ge 0$ (even root in the real numbers).
- $\frac{3}{x^2}$ requires $x \neq 0$ (division by zero is undefined).
- $-x^{1/3}$ is defined for all $x \in \mathbb{R}$ (odd root).

Taking the intersection of these conditions gives the domain:

$$
D = (0, \infty).
$$

---

#### Step 2: Rewrite the Terms as Powers
Express each term in the form $k x^n$:

$$
2\sqrt{x} = 2x^{1/2}
$$

$$
\frac{3}{x^2} = 3x^{-2}
$$

$$
-x^{1/3} = -x^{1/3}
$$

So the integral becomes:

$$
\int\left(2x^{1/2} + 3x^{-2} - x^{1/3}\right)\,dx.
$$

---

#### Step 3: Integrate Term by Term Using the Power Rule
Apply $\int x^n \, dx = \frac{x^{n+1}}{n+1}$ (valid since none of the exponents equal $-1$):

$$
\int 2x^{1/2}\,dx = 2 \cdot \frac{x^{3/2}}{3/2} = \frac{4}{3}x^{3/2}
$$

$$
\int 3x^{-2}\,dx = 3 \cdot \frac{x^{-1}}{-1} = -3x^{-1} = -\frac{3}{x}
$$

$$
\int (-x^{1/3})\,dx = -\frac{x^{4/3}}{4/3} = -\frac{3}{4}x^{4/3}
$$

Combining all terms and adding the constant of integration $C \in \mathbb{R}$ (on $x > 0$):

$$
\int\left(2\sqrt{x} + \frac{3}{x^2} - x^{1/3}\right)\,dx = \frac{4}{3}x^{3/2} - \frac{3}{x} - \frac{3}{4}x^{4/3} + C.
$$

---

#### Step 4: Verify by Differentiation
Differentiate the result with respect to $x$:

$$
\frac{d}{dx}\left(\frac{4}{3}x^{3/2} - 3x^{-1} - \frac{3}{4}x^{4/3} + C\right) = \frac{4}{3}\cdot\frac{3}{2}x^{1/2} - 3(-1)x^{-2} - \frac{3}{4}\cdot\frac{4}{3}x^{1/3} + 0
$$

$$
= 2x^{1/2} + 3x^{-2} - x^{1/3} = 2\sqrt{x} + \frac{3}{x^2} - x^{1/3}.
$$

The derivative matches the original integrand identically, confirming the result.

---

### Final Results

- **Domain:** $x \in (0, \infty)$
- **Power form:** $\int\left(2x^{1/2} + 3x^{-2} - x^{1/3}\right)\,dx$
- **Integral:** $\frac{4}{3}x^{3/2} - \frac{3}{x} - \frac{3}{4}x^{4/3} + C$ (for $x > 0$, $C \in \mathbb{R}$)