## Problem 2. Powers, Roots, and the Domain

### Problem Definition
For

$$
f(x) = 2\sqrt{x} - \frac{3}{x^2} + x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

---

### Detailed Mathematical Solution

#### Step 1: Rewrite the Function Using Powers
Express the square root and the fraction as fractional and negative exponents:

- $2\sqrt{x} = 2x^{1/2}$
- $-\frac{3}{x^2} = -3x^{-2}$
- $x^{3/2}$ is already in power form.

Thus:

$$
f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}.
$$

---

#### Step 2: Determine the Domain of $f(x)$
Analyze each term's restriction:

- $2\sqrt{x}$ requires $x \ge 0$.
- $-\frac{3}{x^2}$ requires $x \neq 0$.
- $x^{3/2} = (\sqrt{x})^3$ requires $x \ge 0$.

Combining $x \ge 0$ and $x \neq 0$ gives $x > 0$. Therefore, the domain of $f$ is:

$$
D_f = (0, +\infty).
$$

---

#### Step 3: Compute the Derivative $f'(x)$
Apply the **Power Rule** ($\frac{d}{dx}[x^n] = nx^{n-1}$) term by term:

- $\frac{d}{dx}\left[2x^{1/2}\right] = 2 \cdot \frac{1}{2}x^{-1/2} = x^{-1/2} = \frac{1}{\sqrt{x}}$
- $\frac{d}{dx}\left[-3x^{-2}\right] = -3 \cdot (-2)x^{-3} = 6x^{-3} = \frac{6}{x^3}$
- $\frac{d}{dx}\left[x^{3/2}\right] = \frac{3}{2}x^{1/2} = \frac{3}{2}\sqrt{x}$

Combining these terms gives:

$$
f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}.
$$

---

#### Step 4: Compare the Domains
Check the domain of $f'(x)$:

- $\frac{1}{\sqrt{x}}$ requires $x > 0$.
- $\frac{6}{x^3}$ requires $x \neq 0$.
- $\frac{3}{2}\sqrt{x}$ requires $x \ge 0$.

Thus, the domain of $f'$ is:

$$
D_{f'} = (0, +\infty).
$$

**Comparison:** In this problem, $D_f = D_{f'} = (0, +\infty)$. Because $x = 0$ was already excluded from $D_f$ by the term $-\frac{3}{x^2}$, the derivative does not lose any additional points. (Note that for a standalone $\sqrt{x}$, the domain is $[0, +\infty)$ while the domain of its derivative $\frac{1}{2\sqrt{x}}$ shrinks to $(0, +\infty)$.)

---

### Final Results

- **Power form:** $f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}$
- **Domain of $f$:** $(0, +\infty)$
- **Derivative:** $f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}$
- **Domain of $f'$:** $(0, +\infty)$ (same as $D_f$)