## Problem 3. The Product Rule — Why Is It Needed?

### Problem Definition
For

$$
f(x) = (x^2 + 1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x) \stackrel{?}{=} (2x)e^x
$$

and explain which term is missing.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Two Factors
The function $f(x)$ is a product of two differentiable functions:

- $u(x) = x^2 + 1 \implies u'(x) = 2x$
- $v(x) = e^x \implies v'(x) = e^x$

#### Step 2: Apply the Product Rule
The **Product Rule** states:

$$
(u \cdot v)' = u'v + uv'.
$$

Substituting $u, u', v, v'$ gives:

$$
f'(x) = (2x)e^x + (x^2 + 1)e^x.
$$

Factoring out the common term $e^x$:

$$
f'(x) = (x^2 + 2x + 1)e^x = (x + 1)^2 e^x.
$$

---

#### Step 3: Comparison with the Incorrect Idea
The incorrect attempt was:

$$
f'(x) \stackrel{?}{=} (2x)e^x.
$$

This mistakenly assumes that the derivative of a product equals the product of the derivatives (or differentiates only the first factor while holding the second constant).

**The missing term is:**

$$
(x^2 + 1)e^x.
$$

Because **both** factors depend on $x$ and change simultaneously, the total rate of change of the product must include both contributions:
1. The rate of change of the first factor times the second factor: $u'v = 2xe^x$.
2. The first factor times the rate of change of the second factor: $uv' = (x^2 + 1)e^x$.

---

### Final Results

- **Correct derivative:** $f'(x) = (x^2 + 2x + 1)e^x = (x + 1)^2 e^x$
- **Missing term:** $(x^2 + 1)e^x$