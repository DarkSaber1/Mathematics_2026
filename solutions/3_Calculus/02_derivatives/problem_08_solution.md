## Problem 8. Two Exponential Functions

### Problem Definition
For

$$
f(x) = e^{2x-3} + 5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln 5$ appears in the second.

---

### Detailed Mathematical Solution

#### Step 1: Differentiate the First Term ($e^{2x-3}$)
This term is a composite function with:

- **Outer function:** $g(u) = e^u \implies g'(u) = e^u$
- **Inner function:** $u(x) = 2x - 3 \implies u'(x) = 2$

By the **Chain Rule**:

$$
\frac{d}{dx}\left[e^{2x-3}\right] = e^{2x-3} \cdot \frac{d}{dx}[2x - 3] = 2e^{2x-3}.
$$

---

#### Step 2: Differentiate the Second Term ($5^x$)
Rewrite $5^x$ using base $e$ via the identity $5 = e^{\ln 5}$:

$$
5^x = \left(e^{\ln 5}\right)^x = e^{x\ln 5}.
$$

Now differentiate using the **Chain Rule** (with inner function $v(x) = x\ln 5$, whose derivative is $\ln 5$ since $\ln 5$ is a constant):

$$
\frac{d}{dx}\left[5^x\right] = \frac{d}{dx}\left[e^{x\ln 5}\right] = e^{x\ln 5} \cdot \ln 5 = 5^x \ln 5.
$$

(This matches the general rule $\frac{d}{dx}[a^x] = a^x \ln a$ for $a > 0$, $a \neq 1$.)

---

#### Step 3: Combine the Results
By the **Sum Rule**:

$$
f'(x) = 2e^{2x-3} + 5^x \ln 5.
$$

---

### Explanation of the Additional Factors

- **Why the factor $2$ appears in the first term:** It comes directly from the **Chain Rule**. The inner exponent $u(x) = 2x - 3$ is a linear function with slope (rate of change) $u'(x) = 2$, so the derivative of $e^{2x-3}$ must be multiplied by $2$.
- **Why the factor $\ln 5$ appears in the second term:** Unlike base $e$ (where $\ln e = 1$), base $5$ is not the natural base. When $5^x$ is rewritten as $e^{x\ln 5}$ to use the natural exponential derivative rule, the constant $\ln 5$ becomes the coefficient of $x$ in the exponent. Applying the Chain Rule brings down $\frac{d}{dx}[x\ln 5] = \ln 5$ as a scaling factor.

---

### Final Result

$$
f'(x) = 2e^{2x-3} + 5^x \ln 5
$$