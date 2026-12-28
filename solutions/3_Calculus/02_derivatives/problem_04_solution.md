## Problem 4. A Quotient and Domain Control

### Problem Definition
For

$$
f(x) = \frac{x^2 + 1}{x - 1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x \neq 1$ remains important.

---

### Detailed Mathematical Solution

#### Step 1: Determine the Domain of $f(x)$
A rational function is defined everywhere its denominator is nonzero. Setting the denominator equal to zero:

$$
x - 1 = 0 \implies x = 1.
$$

Therefore, $x = 1$ must be excluded, and the domain is:

$$
D_f = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, +\infty).
$$

---

#### Step 2: Apply the Quotient Rule
Identify the numerator and denominator functions:

- $u(x) = x^2 + 1 \implies u'(x) = 2x$
- $v(x) = x - 1 \implies v'(x) = 1$

Apply the **Quotient Rule**:

$$
\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}.
$$

Substituting $u, u', v, v'$ gives:

$$
f'(x) = \frac{2x(x - 1) - (x^2 + 1)(1)}{(x - 1)^2}.
$$

---

#### Step 3: Simplify the Numerator
Expand and combine like terms in the numerator:

$$
2x(x - 1) - (x^2 + 1) = 2x^2 - 2x - x^2 - 1 = x^2 - 2x - 1.
$$

Thus, the simplified derivative is:

$$
f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2}.
$$

---

#### Step 4: Why the Restriction $x \neq 1$ Remains Important
1. **A function cannot be differentiable where it is not defined:** Since $f(1)$ does not exist (there is a vertical asymptote at $x = 1$), $f'(1)$ cannot exist either.
2. **The derivative's formula also forbids $x = 1$:** In $f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2}$, the denominator $(x - 1)^2$ is zero at $x = 1$, causing division by zero.
3. **Domain consistency:** The domain of the derivative is $D_{f'} = \mathbb{R} \setminus \{1\}$, matching $D_f$. Explicitly keeping $x \neq 1$ ensures we do not attempt to evaluate slopes or analyze critical points at a nonexistent point on the graph.

---

### Final Results

- **Domain of $f$:** $\mathbb{R} \setminus \{1\}$ (i.e., $x \neq 1$)
- **Derivative:** $f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2}$ (for $x \neq 1$)