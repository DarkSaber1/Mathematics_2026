## Exercise 5. The Classical Limit Leading to the Number $e$

### Problem Definition
Compute

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

---

### Detailed Mathematical Solution

#### Step 1: Compute Numerical Values for Increasing $n$
Let $a_n = \left(1+\frac{1}{n}\right)^n$. Evaluating the sequence for progressively larger values of $n$:

| $n$ | Expression | Approximate Value |
| :---: | :---: | :---: |
| $1$ | $(1+1)^1$ | $2.00000$ |
| $2$ | $\left(1+\frac{1}{2}\right)^2$ | $2.25000$ |
| $5$ | $\left(1+\frac{1}{5}\right)^5$ | $2.48832$ |
| $10$ | $\left(1+\frac{1}{10}\right)^{10}$ | $2.59374$ |
| $100$ | $\left(1+\frac{1}{100}\right)^{100}$ | $2.70481$ |
| $1{,}000$ | $\left(1+\frac{1}{1{,}000}\right)^{1{,}000}$ | $2.71692$ |
| $10{,}000$ | $\left(1+\frac{1}{10{,}000}\right)^{10{,}000}$ | $2.71815$ |

#### Step 2: Classical Limit Value
By definition of Euler's number $e$:

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e \approx 2.718281828\ldots
$$

#### Step 3: Comparison with Observed Behavior
- The sequence starts at $2$ for $n = 1$ and increases steadily.
- As $n$ grows by powers of $10$, the terms increase more and more slowly, stabilizing around $2.718$.
- This matches the known value of $e \approx 2.71828$: the sequence approaches $e$ from below.

---

### Why a Few Values Do Not Constitute a Proof
1. **No guarantee about large $n$:** Checking finitely many values (even up to $n = 10{,}000$ or $n = 10^9$) tells us nothing with mathematical certainty about what happens for even larger $n$. A sequence can appear to stabilize near a number for millions of terms and then diverge or converge to a completely different value later.
2. **Rounding hides true behavior:** Finite decimal approximations cannot distinguish between converging to $e \approx 2.71828$ and converging to a nearby number such as $2.7183$ or $2.72$.
3. **What a proof actually requires:** To prove convergence rigorously, one must show for **all** $n \ge 1$ that the sequence is:
   - **Monotonically increasing** ($a_n < a_{n+1}$), and
   - **Bounded above** (for example, $a_n < 3$, often shown using the binomial expansion).
   Then the **Monotone Convergence Theorem** guarantees that the limit exists and is finite.

---

### Final Result
$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e \approx 2.71828
$$