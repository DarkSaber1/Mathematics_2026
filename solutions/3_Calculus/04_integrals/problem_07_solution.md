## Problem 7. Integration by Parts as Reversing the Product Rule

### Problem Definition
Compute

$$
\int xe^x\,dx.
$$

First write the product differentiation rule and, on that basis, explain the meaning of the integration-by-parts formula. Verify the result by differentiation.

---

### Detailed Mathematical Solution

#### Step 1: Derive and Explain Integration by Parts from the Product Rule
For two differentiable functions $u(x)$ and $v(x)$, the **Product Rule** states:

$$
\frac{d}{dx}\bigl[u(x)v(x)\bigr] = u'(x)v(x) + u(x)v'(x).
$$

Integrate both sides with respect to $x$:

$$
u(x)v(x) = \int u'(x)v(x)\,dx + \int u(x)v'(x)\,dx.
$$

Rearranging terms isolates $\int u(x)v'(x)\,dx$:

$$
\int u(x)v'(x)\,dx = u(x)v(x) - \int u'(x)v(x)\,dx,
$$

or in compact differential notation (with $du = u'(x)\,dx$ and $dv = v'(x)\,dx$):

$$
\int u\,dv = uv - \int v\,du.
$$

**Meaning of the formula:** Integration by parts is the exact inverse of the Product Rule. When an integrand is a product of two functions and cannot be simplified by substitution, the formula lets us **transfer the derivative** from one factor ($v' \to v$) to the other ($u \to u'$), ideally replacing the original integral with a simpler one.

---

#### Step 2: Choose $u$ and $dv$
In $\int xe^x\,dx$, we want differentiating $u$ to simplify the product:

$$
u = x \implies du = 1\,dx = dx
$$

$$
dv = e^x\,dx \implies v = \int e^x\,dx = e^x
$$

*(Differentiating $x$ reduces it to $1$, while integrating $e^x$ keeps it equally simple.)*

---

#### Step 3: Apply the Integration-by-Parts Formula
Substitute $u$, $v$, $du$, and $dv$ into $\int u\,dv = uv - \int v\,du$:

$$
\int xe^x\,dx = xe^x - \int e^x\,dx
$$

$$
= xe^x - e^x + C
$$

$$
= (x - 1)e^x + C.
$$

---

#### Step 4: Verify by Differentiation
Differentiate the result with respect to $x$ using the **Product Rule**:

$$
\frac{d}{dx}\bigl[(x - 1)e^x + C\bigr] = 1 \cdot e^x + (x - 1)e^x + 0
$$

$$
= e^x + xe^x - e^x = xe^x.
$$

This matches the original integrand identically, verifying the solution.

---

### Final Result

$$
\int xe^x\,dx = (x - 1)e^x + C
$$