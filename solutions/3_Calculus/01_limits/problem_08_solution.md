## Exercise 8. A Square Root in a Function Limit

### Problem Definition
Compute

$$
\lim_{x\to 4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

---

### Detailed Mathematical Solution

#### Step 1: Check Direct Substitution
Substituting $x = 4$ directly into the expression gives:

$$
\frac{\sqrt{4}-2}{4-4} = \frac{2-2}{0} = \frac{0}{0}.
$$

This is an indeterminate form ($\frac{0}{0}$), so we must transform the expression algebraically before taking the limit.

#### Step 2: Rationalize the Numerator
The conjugate expression of $\sqrt{x}-2$ is $\sqrt{x}+2$. Multiply both the numerator and the denominator by $\sqrt{x}+2$ (which is equivalent to multiplying by $1$):

$$
\lim_{x\to 4}\frac{\sqrt{x}-2}{x-4} = \lim_{x\to 4}\frac{\sqrt{x}-2}{x-4} \cdot \frac{\sqrt{x}+2}{\sqrt{x}+2}.
$$

#### Step 3: Simplify Using the Difference of Squares
Apply $(a-b)(a+b) = a^2 - b^2$ to the numerator:

$$
\lim_{x\to 4}\frac{\left(\sqrt{x}\right)^2 - 2^2}{(x-4)(\sqrt{x}+2)} = \lim_{x\to 4}\frac{x-4}{(x-4)(\sqrt{x}+2)}.
$$

#### Step 4: Cancel the Common Factor
Since we are evaluating the limit as $x \to 4$, we only consider values of $x$ with $x \neq 4$, meaning $x - 4 \neq 0$. Therefore, we can cancel the factor $(x-4)$:

$$
\lim_{x\to 4}\frac{x-4}{(x-4)(\sqrt{x}+2)} = \lim_{x\to 4}\frac{1}{\sqrt{x}+2}.
$$

#### Step 5: Evaluate the Limit
Now direct substitution is valid because the denominator is no longer zero:

$$
\lim_{x\to 4}\frac{1}{\sqrt{x}+2} = \frac{1}{\sqrt{4}+2} = \frac{1}{2+2} = \frac{1}{4}.
$$

---

### Comparison with Exercise 3

| Aspect | Sequence (Exercise 3) | Function (Exercise 8) |
| :--- | :--- | :--- |
| **Limit Type** | $n \to \infty$ | $x \to 4$ |
| **Initial Indeterminate Form** | $\infty - \infty$ | $\frac{0}{0}$ |
| **Conjugate Used** | $\sqrt{n^2+5n} + n$ | $\sqrt{x} + 2$ |
| **What Cancels** | The $n^2$ terms in the numerator | The $(x-4)$ factor between numerator and denominator |

- **What stays the same:** In both problems, a square root appears inside a difference that causes an indeterminate form. Multiplying by the conjugate uses $(a-b)(a+b)=a^2-b^2$ to eliminate the square root from the problematic part of the expression and turn the difference into a sum of positive terms.
- **What changes:** In Exercise 3, conjugation converts $\infty - \infty$ into a $\frac{\infty}{\infty}$ quotient solved by dividing by the dominant term $n$. In Exercise 8, conjugation reveals a hidden $(x-4)$ factor that cancels directly, removing the $\frac{0}{0}$ indeterminacy.

---

### Final Result
$$
\lim_{x\to 4}\frac{\sqrt{x}-2}{x-4} = \frac{1}{4}
$$