## Problem 11. Choose the Method First

### Problem Definition
For each integral, first write which method you choose and how you recognize it, and then compute:

1. $\int \sin(3x)\,dx$,
2. $\int x\ln x\,dx$,
3. $\int \frac{x}{\sqrt{x^2 + 1}}\,dx$.

---

### Detailed Mathematical Solution

#### 1. $\int \sin(3x)\,dx$

- **Chosen method:** Substitution ($u$-substitution).
- **How to recognize it:** This is a composite function with a linear inner function $3x$ whose derivative ($3$) is a constant.

Let:

$$
u = 3x \implies du = 3\,dx \implies dx = \frac{1}{3}\,du.
$$

Substitute and integrate:

$$
\int \sin(3x)\,dx = \frac{1}{3}\int \sin u\,du = -\frac{1}{3}\cos u + C = -\frac{1}{3}\cos(3x) + C.
$$

---

#### 2. $\int x\ln x\,dx$

- **Chosen method:** Integration by parts ($\int u\,dv = uv - \int v\,du$).
- **How to recognize it:** The integrand is a product of an algebraic function ($x$) and a logarithmic function ($\ln x$). Differentiation turns $\ln x$ into $\frac{1}{x}$, which combines cleanly with the integral of $x$.

Set up the parts:

$$
u = \ln x \implies du = \frac{1}{x}\,dx
$$

$$
dv = x\,dx \implies v = \frac{x^2}{2}
$$

Apply the integration-by-parts formula:

$$
\int x\ln x\,dx = \frac{x^2}{2}\ln x - \int \frac{x^2}{2} \cdot \frac{1}{x}\,dx = \frac{x^2}{2}\ln x - \frac{1}{2}\int x\,dx
$$

$$
= \frac{x^2}{2}\ln x - \frac{1}{2} \cdot \frac{x^2}{2} + C = \frac{x^2}{2}\ln x - \frac{x^2}{4} + C.
$$

---

#### 3. $\int \frac{x}{\sqrt{x^2 + 1}}\,dx$

- **Chosen method:** Substitution ($u$-substitution).
- **How to recognize it:** The expression inside the square root is $x^2 + 1$, and its derivative ($2x$) is a constant multiple of the factor $x$ in the numerator.

Let:

$$
u = x^2 + 1 \implies du = 2x\,dx \implies x\,dx = \frac{1}{2}\,du.
$$

Substitute and integrate using the Power Rule:

$$
\int \frac{x}{\sqrt{x^2 + 1}}\,dx = \frac{1}{2}\int u^{-1/2}\,du = \frac{1}{2} \cdot \frac{u^{1/2}}{1/2} + C = u^{1/2} + C = \sqrt{x^2 + 1} + C.
$$

---

### Final Results

1. $\int \sin(3x)\,dx = -\frac{1}{3}\cos(3x) + C$
2. $\int x\ln x\,dx = \frac{x^2}{2}\ln x - \frac{x^2}{4} + C$ (for $x > 0$)
3. $\int \frac{x}{\sqrt{x^2 + 1}}\,dx = \sqrt{x^2 + 1} + C$