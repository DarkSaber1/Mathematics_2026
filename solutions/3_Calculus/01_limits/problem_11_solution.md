## Exercise 11. An $n$-th Root

### Problem Definition
Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Dominant Term
Inside the $n$-th root, we have the sum of two exponential terms: $5^n$ and $2^n$. Since $5 > 2 > 0$, as $n \to \infty$ the term $5^n$ grows exponentially much faster than $2^n$ (their ratio $\left(\frac{2}{5}\right)^n \to 0$). Therefore, **$5^n$ is the dominant term**.

#### Step 2: Factor Out the Dominant Term $5^n$
Factor $5^n$ out from inside the $n$-th root:

$$
\sqrt[n]{5^n + 2^n} = \sqrt[n]{5^n\left(1 + \frac{2^n}{5^n}\right)} = \sqrt[n]{5^n\left(1 + \left(\frac{2}{5}\right)^n\right)}.
$$

#### Step 3: Pull $5^n$ Out of the $n$-th Root
Using the radical property $\sqrt[n]{ab} = \sqrt[n]{a}\cdot\sqrt[n]{b}$ and $\sqrt[n]{5^n} = 5$:

$$
\sqrt[n]{5^n + 2^n} = 5\cdot\sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 5\left(1 + \left(\frac{2}{5}\right)^n\right)^{1/n}.
$$

#### Step 4: Evaluate the Limit
We can evaluate $\lim_{n\to\infty}\sqrt[n]{1 + \left(\frac{2}{5}\right)^n}$ cleanly using the **Squeeze Theorem**. Since $0 < \frac{2}{5} < 1$, for all $n \ge 1$ we have $0 < \left(\frac{2}{5}\right)^n \le 1$, so:

$$
1 < 1 + \left(\frac{2}{5}\right)^n \le 2.
$$

Taking the $n$-th root across all parts (which preserves the inequality because $x \mapsto x^{1/n}$ is strictly increasing for $x > 0$):

$$
\sqrt[n]{1} < \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} \le \sqrt[n]{2}.
$$

Since $\sqrt[n]{1} = 1$ and $\lim_{n\to\infty}\sqrt[n]{2} = 1$, by the **Squeeze Theorem**:

$$
\lim_{n\to\infty}\sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 1.
$$

Multiplying by the factor $5$ in front gives:

$$
\lim_{n\to\infty}\sqrt[n]{5^n + 2^n} = 5 \cdot 1 = 5.
$$

---

### Why This Transformation Looks Different from a Quotient of Polynomials
- In a **quotient of polynomials** (such as Exercise 1), the dominant term $n^k$ appears in both the numerator and denominator, so dividing both by $n^k$ causes the dominant powers to **cancel out** directly, leaving a ratio of leading coefficients.
- Here, there is **no denominator**—we have a sum of exponentials inside an $n$-th root. Instead of canceling, factoring out the dominant exponential $5^n$ allows us to **extract it directly out of the root** ($\sqrt[n]{5^n} = 5$), while the remaining factor $\sqrt[n]{1 + \left(\frac{2}{5}\right)^n}$ is trapped between $1$ and $\sqrt[n]{2}$ and collapses to $1$.

---

### Final Result
$$
\lim_{n\to\infty}\sqrt[n]{5^n + 2^n} = 5
$$