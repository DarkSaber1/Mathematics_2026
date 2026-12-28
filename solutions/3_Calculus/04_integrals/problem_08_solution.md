## Problem 8. Choosing the Factors in Integration by Parts

### Problem Definition
Compute

$$
\int x\cos x\,dx.
$$

Before calculating, justify why it is convenient to differentiate $x$ and integrate $\cos x$, rather than the other way around.

---

### Detailed Mathematical Solution

#### Step 1: Justify the Choice of Factors
In integration by parts ($\int u\,dv = uv - \int v\,du$), our goal is to make the new integral $\int v\,du$ **simpler** than the original integral. Compare the two possible choices:

1. **Good choice ($u = x$, $dv = \cos x\,dx$):**
   - Differentiating $x$ reduces its power: $du = dx$.
   - Integrating $\cos x$ does not increase complexity: $v = \sin x$.
   - The new integral becomes $\int \sin x\,dx$, which is immediately solvable.

2. **Poor choice ($u = \cos x$, $dv = x\,dx$):**
   - Differentiating $\cos x$ only switches it to another trigonometric function: $du = -\sin x\,dx$.
   - Integrating $x$ *raises* its power: $v = \frac{x^2}{2}$.
   - The new integral becomes $-\frac{1}{2}\int x^2\sin x\,dx$, which is strictly harder than the original integral.

Therefore, we choose to differentiate $x$ and integrate $\cos x$.

---

#### Step 2: Set Up $u$, $du$, $dv$, and $v$

$$
u = x \implies du = dx
$$

$$
dv = \cos x\,dx \implies v = \int \cos x\,dx = \sin x
$$

---

#### Step 3: Apply the Integration-by-Parts Formula
Substitute into $\int u\,dv = uv - \int v\,du$:

$$
\int x\cos x\,dx = x\sin x - \int \sin x\,dx.
$$

Since $\int \sin x\,dx = -\cos x + C$:

$$
\int x\cos x\,dx = x\sin x - (-\cos x) + C = x\sin x + \cos x + C.
$$

---

#### Step 4: Verify by Differentiation
Differentiate the result with respect to $x$ using the **Product Rule**:

$$
\frac{d}{dx}\left(x\sin x + \cos x + C\right) = (1 \cdot \sin x + x\cos x) + (-\sin x) + 0
$$

$$
= \sin x + x\cos x - \sin x = x\cos x.
$$

This matches the original integrand identically, confirming the result.

---

### Final Result

$$
\int x\cos x\,dx = x\sin x + \cos x + C
$$