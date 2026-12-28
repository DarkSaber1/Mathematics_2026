## Problem 5. The Same Substitution in a Different Context

### Problem Definition
Compute

$$
\int xe^{x^2}\,dx.
$$

First compare the structure with Problem 4 and explain what is common despite the different appearance of the function.

---

### Detailed Mathematical Solution

#### Step 1: Compare the Structure with Problem 4
Compare the two integrands side by side:

| Feature | Problem 4: $\int 2x(x^2 + 1)^4\,dx$ | Problem 5: $\int xe^{x^2}\,dx$ |
| :--- | :--- | :--- |
| **Outer function** | Power function: $(\,\cdot\,)^4$ | Exponential function: $e^{(\,\cdot\,)}$ |
| **Inner function $u(x)$** | $x^2 + 1$ | $x^2$ |
| **Derivative $u'(x)$** | $2x$ | $2x$ |
| **Factor present outside** | $2x$ (exact derivative) | $x$ (constant multiple $\frac{1}{2}$ of $2x$) |

**What is common:** Despite one being a power of a polynomial and the other being an exponential function, **both share the exact same Chain Rule structure**:

$$
\int g(u(x)) \cdot k\,u'(x)\,dx.
$$

In both cases, an inner quadratic expression ($x^2 + 1$ or $x^2$) is paired with a linear factor ($2x$ or $x$) outside. Because constant factors can be pulled out of the integral, recognizing a substitution depends on the **structural relationship** between the inner function and its derivative—not on the type of outer function.

---

#### Step 2: Set Up the Substitution
Choose the inner function (the exponent):

$$
u = x^2.
$$

Differentiate with respect to $x$:

$$
\frac{du}{dx} = 2x \implies du = 2x\,dx \implies x\,dx = \frac{1}{2}\,du.
$$

---

#### Step 3: Substitute and Integrate with Respect to $u$
Replace $x^2$ with $u$ and $x\,dx$ with $\frac{1}{2}\,du$:

$$
\int xe^{x^2}\,dx = \int e^u \cdot \frac{1}{2}\,du = \frac{1}{2}\int e^u\,du.
$$

Since $\int e^u\,du = e^u + C$:

$$
\frac{1}{2}\int e^u\,du = \frac{1}{2}e^u + C.
$$

---

#### Step 4: Substitute Back and Verify
Replace $u$ with $x^2$:

$$
\frac{1}{2}e^u + C = \frac{1}{2}e^{x^2} + C.
$$

**Verification by differentiation (Chain Rule):**

$$
\frac{d}{dx}\left(\frac{1}{2}e^{x^2} + C\right) = \frac{1}{2} \cdot e^{x^2} \cdot 2x + 0 = xe^{x^2}.
$$

This matches the original integrand identically.

---

### Final Result

$$
\int xe^{x^2}\,dx = \frac{1}{2}e^{x^2} + C
$$