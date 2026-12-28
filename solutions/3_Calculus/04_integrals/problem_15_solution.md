## Problem 15. Recovering a Function from Its Derivative and a Condition

### Problem Definition
The function $F$ satisfies

$$
F'(x) = 2xe^{x^2}
$$

and

$$
F(0) = 3.
$$

1. Recognize the method needed to find the function $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0) = 3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x = 0$.

---

### Detailed Mathematical Solution

#### 1. Recognize the Method
To recover $F(x)$ from its derivative $F'(x) = 2xe^{x^2}$, we need to compute the indefinite integral:

$$
F(x) = \int 2xe^{x^2}\,dx.
$$

**Method:** **Substitution ($u$-substitution)**.  
Notice that the integrand is a composite exponential function $e^{x^2}$ multiplied by $2x$, which is the **exact derivative** of the inner exponent $x^2$. This is the classic Chain Rule structure in reverse.

---

#### 2. Determine the Entire Family of Functions
Let:

$$
u = x^2 \implies \frac{du}{dx} = 2x \implies du = 2x\,dx.
$$

Substitute $x^2 = u$ and $2x\,dx = du$ into the integral:

$$
F(x) = \int 2xe^{x^2}\,dx = \int e^u\,du = e^u + C.
$$

Substitute back $u = x^2$ to obtain the complete family of antiderivatives (with $C \in \mathbb{R}$):

$$
F(x) = e^{x^2} + C.
$$

---

#### 3. Determine the Constant Using $F(0) = 3$
Substitute $x = 0$ into the general family $F(x) = e^{x^2} + C$ and set the result equal to $3$:

$$
F(0) = e^{0^2} + C = 3
$$

$$
e^0 + C = 3
$$

$$
1 + C = 3 \implies C = 2.
$$

Thus, the unique function satisfying both conditions is:

$$
F(x) = e^{x^2} + 2.
$$

---

#### 4. Verify the Final Result

1. **Check the derivative (using the Chain Rule):**

$$
F'(x) = \frac{d}{dx}\left(e^{x^2} + 2\right) = e^{x^2} \cdot 2x + 0 = 2xe^{x^2}.
$$

This matches the given derivative identically.

2. **Check the initial condition ($x = 0$):**

$$
F(0) = e^{0^2} + 2 = e^0 + 2 = 1 + 2 = 3.
$$

This matches $F(0) = 3$ identically.

---

### Final Results

- **Method:** $u$-substitution with $u = x^2$, $du = 2x\,dx$
- **Family of functions:** $F(x) = e^{x^2} + C$ ($C \in \mathbb{R}$)
- **Constant:** $C = 2$
- **Unique solution:** $F(x) = e^{x^2} + 2$