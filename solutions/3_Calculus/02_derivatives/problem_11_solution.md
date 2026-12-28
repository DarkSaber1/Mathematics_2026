## Problem 11. Derivative from the Definition

### Problem Definition
Using only

$$
f'(x) = \lim_{h\to 0}\frac{f(x+h)-f(x)}{h},
$$

find the derivative of $f(x) = x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

---

### Detailed Mathematical Solution

#### Step 1: Write the Difference Quotient
For $f(x) = x^2$, we have $f(x+h) = (x+h)^2$. Substitute both into the difference quotient:

$$
\frac{f(x+h)-f(x)}{h} = \frac{(x+h)^2 - x^2}{h}.
$$

---

#### Step 2: Expand and Simplify the Numerator
Expand $(x+h)^2 = x^2 + 2xh + h^2$:

$$
\frac{(x^2 + 2xh + h^2) - x^2}{h} = \frac{2xh + h^2}{h}.
$$

Factor out $h$ in the numerator:

$$
\frac{h(2x + h)}{h}.
$$

---

#### Step 3: Cancel $h$ and Take the Limit
Since we are evaluating the limit as $h \to 0$, we only consider values of $h \neq 0$. Therefore, we can cancel the common factor $h$:

$$
f'(x) = \lim_{h\to 0}\frac{h(2x+h)}{h} = \lim_{h\to 0}(2x + h).
$$

**Where the limit is used:** At this exact step, passing to the limit as $h \to 0$ replaces $h$ with $0$:

$$
\lim_{h\to 0}(2x + h) = 2x + 0 = 2x.
$$

---

#### Step 4: Comparison with the Power Rule
The Power Rule states that for $f(x) = x^n$, $f'(x) = nx^{n-1}$. For $n = 2$:

$$
\frac{d}{dx}[x^2] = 2x^{2-1} = 2x.
$$

The result obtained from the limit definition matches the Power Rule exactly.

---

### Final Result

$$
f'(x) = 2x
$$