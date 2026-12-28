## Exercise 7. Limit at a Point and Canceling a Factor

### Problem Definition
Compute

$$
\lim_{x\to 3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

---

### Detailed Mathematical Solution

#### Step 1: Check Direct Substitution
Substituting $x = 3$ directly into the expression gives:

$$
\frac{3^2 - 4(3) + 3}{3 - 3} = \frac{9 - 12 + 3}{0} = \frac{0}{0}.
$$

This is an indeterminate form ($\frac{0}{0}$), meaning the expression needs to be simplified before evaluating the limit.

#### Step 2: Factor the Numerator
Factor the quadratic polynomial $x^2 - 4x + 3$ by finding two numbers that multiply to $3$ and add to $-4$ (which are $-3$ and $-1$):

$$
x^2 - 4x + 3 = (x-3)(x-1).
$$

#### Step 3: Cancel the Common Factor
Substitute the factored form back into the limit:

$$
\lim_{x\to 3}\frac{x^2-4x+3}{x-3} = \lim_{x\to 3}\frac{(x-3)(x-1)}{x-3}.
$$

Since we are taking the limit as $x \to 3$, we only consider values of $x$ where $x \neq 3$, so $x - 3 \neq 0$. Therefore, we can safely cancel the common factor $(x-3)$:

$$
\lim_{x\to 3}\frac{(x-3)(x-1)}{x-3} = \lim_{x\to 3}(x-1).
$$

#### Step 4: Evaluate the Limit
Now the expression is a simple polynomial, so we can apply direct substitution:

$$
\lim_{x\to 3}(x-1) = 3 - 1 = 2.
$$

---

### Explanation: Why the Value at $x = 3$ Is Not Needed
By the definition of a limit, $\lim_{x\to c} f(x)$ describes the value that $f(x)$ approaches as $x$ gets arbitrarily close to $c$, **with $x \neq c$**. What happens *at* $x = 3$ itself is completely irrelevant to the limit. Even though the original function has a removable discontinuity (a "hole") at $x = 3$ and $f(3)$ is undefined, it agrees identically with the linear function $g(x) = x - 1$ for every $x \neq 3$, so both functions must share the exact same limit as $x \to 3$.

---

### Final Result
$$
\lim_{x\to 3}\frac{x^2-4x+3}{x-3} = 2
$$