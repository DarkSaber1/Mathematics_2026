## Exercise 3. A Square Root and Removing an Indeterminate Form

### Problem Definition
Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Indeterminate Form
As $n \to \infty$, both $\sqrt{n^2+5n}$ and $n$ grow without bound ($+\infty$). Therefore, the expression has the indeterminate form $\infty - \infty$, which cannot be evaluated by direct substitution.

#### Step 2: Multiply and Divide by the Conjugate
The conjugate expression of $\sqrt{n^2+5n}-n$ is $\sqrt{n^2+5n}+n$. Multiply and divide the expression by this conjugate (which equals multiplying by $1$):

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right) = \lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)\cdot\frac{\sqrt{n^2+5n}+n}{\sqrt{n^2+5n}+n}.
$$

#### Step 3: Simplify the Numerator
Apply the difference of squares identity $(a-b)(a+b) = a^2 - b^2$ to the numerator:

$$
\lim_{n\to\infty}\frac{\left(\sqrt{n^2+5n}\right)^2 - n^2}{\sqrt{n^2+5n}+n} = \lim_{n\to\infty}\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n} = \lim_{n\to\infty}\frac{5n}{\sqrt{n^2+5n}+n}.
$$

#### Step 4: Divide by the Dominant Term $n$
Since $n > 0$ for large $n$, we have $n = \sqrt{n^2}$. Divide both the numerator and the denominator by $n$:

$$
\lim_{n\to\infty}\frac{\frac{5n}{n}}{\frac{\sqrt{n^2+5n}}{n}+\frac{n}{n}} = \lim_{n\to\infty}\frac{5}{\sqrt{\frac{n^2+5n}{n^2}}+1} = \lim_{n\to\infty}\frac{5}{\sqrt{1+\frac{5}{n}}+1}.
$$

#### Step 5: Evaluate the Limit
Using $\lim_{n\to\infty}\frac{5}{n} = 0$:

$$
\lim_{n\to\infty}\frac{5}{\sqrt{1+\frac{5}{n}}+1} = \frac{5}{\sqrt{1+0}+1} = \frac{5}{1+1} = \frac{5}{2}.
$$

---

### Explanation: Why Conjugation Removes the Difficulty
In the original expression, two terms that both grow like $n$ are subtracted from each other, hiding their exact cancellation. Multiplying by the conjugate accomplishes two things simultaneously:
1. It cancels the dominant $n^2$ terms in the numerator explicitly via $(a-b)(a+b)=a^2-b^2$, leaving only the lower-order term $5n$.
2. It moves the square root into the denominator as a **sum** of two positive terms ($\sqrt{n^2+5n}+n$), which never cancel each other out.

This converts the indeterminate $\infty - \infty$ form into a standard $\frac{\infty}{\infty}$ quotient that can be evaluated immediately by dividing by the dominant term $n$.

---

### Final Result
$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right) = \frac{5}{2}
$$