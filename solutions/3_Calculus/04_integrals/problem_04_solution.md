## Problem 4. Substitution as Reversing the Chain Rule

### Problem Definition
Compute

$$
\int 2x(x^2 + 1)^4\,dx.
$$

Before calculating, identify a candidate for the new variable $u$ and show that its derivative appears in the integral. Finally, verify the result by differentiation.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Substitution Candidate $u$
Look at the composite expression $(x^2 + 1)^4$. Its **inner function** is:

$$
u = x^2 + 1.
$$

Differentiate $u$ with respect to $x$:

$$
\frac{du}{dx} = 2x \implies du = 2x\,dx.
$$

Notice that the exact factor $2x\,dx$ already appears in the integrand! This confirms that the integral has the Chain Rule structure $\int g'(u(x))\,u'(x)\,dx$, making $u = x^2 + 1$ the ideal substitution.

---

#### Step 2: Substitute and Integrate with Respect to $u$
Replace $x^2 + 1$ with $u$ and $2x\,dx$ with $du$:

$$
\int 2x(x^2 + 1)^4\,dx = \int u^4\,du.
$$

Apply the Power Rule:

$$
\int u^4\,du = \frac{u^5}{5} + C.
$$

---

#### Step 3: Substitute Back in Terms of $x$
Replace $u$ with $x^2 + 1$:

$$
\frac{u^5}{5} + C = \frac{(x^2 + 1)^5}{5} + C.
$$

---

#### Step 4: Verify by Differentiation
Differentiate the result with respect to $x$ using the **Chain Rule**:

$$
\frac{d}{dx}\left[\frac{(x^2 + 1)^5}{5} + C\right] = \frac{1}{5} \cdot 5(x^2 + 1)^4 \cdot \frac{d}{dx}(x^2 + 1) + 0
$$

$$
= (x^2 + 1)^4 \cdot 2x = 2x(x^2 + 1)^4.
$$

This matches the original integrand identically, verifying the solution.

---

### Final Result

$$
\int 2x(x^2 + 1)^4\,dx = \frac{(x^2 + 1)^5}{5} + C
$$