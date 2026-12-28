## Problem 6. When Does a Logarithm Appear from an Integral?

### Problem Definition
Compute

$$
\int \frac{2x}{x^2 + 5}\,dx.
$$

Identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Denominator as a Substitution Candidate
Let the substitution variable $u$ be the denominator:

$$
u = x^2 + 5.
$$

Differentiate $u$ with respect to $x$:

$$
\frac{du}{dx} = 2x \implies du = 2x\,dx.
$$

**Comparison with the numerator:** The numerator of the integrand is $2x$, which is the **exact derivative** of the denominator $x^2 + 5$. Thus, the integral has the classic structure:

$$
\int \frac{u'(x)}{u(x)}\,dx.
$$

---

#### Step 2: Substitute and Integrate
Replace $x^2 + 5$ with $u$ and $2x\,dx$ with $du$:

$$
\int \frac{2x}{x^2 + 5}\,dx = \int \frac{1}{u}\,du.
$$

Recall that the power rule $\int u^n\,du = \frac{u^{n+1}}{n+1}$ fails when $n = -1$ (it would cause division by zero). Instead, the antiderivative of $\frac{1}{u}$ is the natural logarithm:

$$
\int \frac{1}{u}\,du = \ln|u| + C.
$$

---

#### Step 3: Substitute Back and Simplify the Absolute Value
Replace $u$ with $x^2 + 5$:

$$
\ln|u| + C = \ln|x^2 + 5| + C.
$$

Since $x^2 \ge 0$ for all real numbers $x$, we have $x^2 + 5 \ge 5 > 0$ everywhere. Therefore, the absolute value bars are not needed:

$$
\ln|x^2 + 5| + C = \ln(x^2 + 5) + C.
$$

---

#### Step 4: Explain the Source of the Logarithm and Verify
**Source of the logarithm:** Whenever we differentiate a natural logarithm of a function, the Chain Rule produces:

$$
\frac{d}{dx}\bigl[\ln|u(x)|\bigr] = \frac{1}{u(x)} \cdot u'(x) = \frac{u'(x)}{u(x)}.
$$

Reading this formula in reverse shows why any fraction whose numerator is the derivative of its denominator integrates directly to a logarithm.

**Verification by differentiation:**

$$
\frac{d}{dx}\bigl[\ln(x^2 + 5) + C\bigr] = \frac{1}{x^2 + 5} \cdot 2x + 0 = \frac{2x}{x^2 + 5}.
$$

This matches the original integrand identically.

---

### Final Result

$$
\int \frac{2x}{x^2 + 5}\,dx = \ln(x^2 + 5) + C
$$