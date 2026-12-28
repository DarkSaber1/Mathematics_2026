## Problem 12. Several Rules at Once

### Problem Definition
For

$$
f(x) = (x^2 + 1)^3 e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

---

### Plan Before Calculating
1. **Whole expression:** $f(x)$ is a product of two functions, $u(x) = (x^2 + 1)^3$ and $v(x) = e^x$. Therefore, the **Product Rule** applies first: $(u \cdot v)' = u'v + uv'$.
2. **Factor $u(x) = (x^2 + 1)^3$:** This factor is a composition of an outer power function $g(w) = w^3$ and an inner polynomial $w(x) = x^2 + 1$. Therefore, the **Chain Rule** is needed to compute $u'(x)$.
3. **Factor $v(x) = e^x$:** Use the standard exponential derivative $v'(x) = e^x$.
4. **Final organization:** Combine the terms and factor out the common factors $(x^2 + 1)^2$ and $e^x$.

---

### Detailed Mathematical Solution

#### Step 1: Differentiate Each Factor

1. **Compute $u'(x)$ using the Chain Rule:**

$$
u'(x) = 3(x^2 + 1)^2 \cdot \frac{d}{dx}[x^2 + 1] = 3(x^2 + 1)^2 \cdot 2x = 6x(x^2 + 1)^2.
$$

2. **Compute $v'(x)$:**

$$
v'(x) = e^x.
$$

---

#### Step 2: Apply the Product Rule
Substitute $u, u', v, v'$ into $f'(x) = u'v + uv'$:

$$
f'(x) = 6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x.
$$

---

#### Step 3: Factor Out Common Factors
Both terms share the common factors $(x^2 + 1)^2$ and $e^x$. Factor them out:

$$
f'(x) = (x^2 + 1)^2 e^x \left[6x + (x^2 + 1)\right]
$$

$$
f'(x) = (x^2 + 1)^2 (x^2 + 6x + 1) e^x.
$$

---

### Final Result

$$
f'(x) = (x^2 + 1)^2 (x^2 + 6x + 1) e^x
$$