## Problem 5. The Chain Rule as Working Through Layers

### Problem Definition
For

$$
f(x) = (3x^2 - 2x + 1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Inner and Outer Functions
The function $f(x)$ is a composition $f(x) = g(u(x))$:

- **Outer function:** $g(u) = u^5$
- **Inner function:** $u(x) = 3x^2 - 2x + 1$

---

#### Step 2: Compute the Derivatives of Each Layer

1. **Derivative of the outer function** (with respect to $u$):

$$
g'(u) = 5u^4.
$$

2. **Derivative of the inner function** (with respect to $x$):

$$
u'(x) = 6x - 2.
$$

---

#### Step 3: Combine Using the Chain Rule
The **Chain Rule** states:

$$
f'(x) = g'(u(x)) \cdot u'(x).
$$

Substitute $g'(u) = 5u^4$, $u(x) = 3x^2 - 2x + 1$, and $u'(x) = 6x - 2$:

$$
f'(x) = 5(3x^2 - 2x + 1)^4 \cdot (6x - 2).
$$

Factoring out $2$ from $(6x - 2)$ gives a cleaner form:

$$
f'(x) = 10(3x - 1)(3x^2 - 2x + 1)^4.
$$

---

#### Step 4: Origin of the Additional Factor
If we only differentiated the outer power $u^5$, we would get $5(3x^2 - 2x + 1)^4$, which measures how fast $f$ changes **with respect to $u$** ($\frac{df}{du}$). However, we want the rate of change **with respect to $x$** ($\frac{df}{dx}$). Because $u$ itself changes as $x$ changes at the rate $\frac{du}{dx} = 6x - 2$, the Chain Rule multiplies these two rates:

$$
\frac{df}{dx} = \frac{df}{du} \cdot \frac{du}{dx} = 5(3x^2 - 2x + 1)^4 \cdot (6x - 2).
$$

Thus, the additional factor $(6x - 2)$ accounts for how fast the inner expression $3x^2 - 2x + 1$ is changing as $x$ varies.

---

### Final Results

- **Outer function:** $g(u) = u^5$, with $g'(u) = 5u^4$
- **Inner function:** $u(x) = 3x^2 - 2x + 1$, with $u'(x) = 6x - 2$
- **Derivative:** $f'(x) = 5(3x^2 - 2x + 1)^4(6x - 2) = 10(3x - 1)(3x^2 - 2x + 1)^4$