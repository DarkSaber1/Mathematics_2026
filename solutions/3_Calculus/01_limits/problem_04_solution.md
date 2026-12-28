## Exercise 4. Powers and Oscillation

### Problem Definition
Analyze

$$
\left(\frac{2}{3}\right)^n,\qquad \left(\frac{3}{2}\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

---

### Detailed Mathematical Analysis

#### 1. $a_n = \left(\frac{2}{3}\right)^n$
- **Type of Behavior:** **Convergent to $0$** (strictly decreasing, positive).
- **Justification:** For any geometric sequence $r^n$ with $|r| < 1$, we have $\lim_{n\to\infty} r^n = 0$. Here, $r = \frac{2}{3}$ satisfies $0 < \frac{2}{3} < 1$, so each term is two-thirds of the preceding term. As $n \to \infty$, the terms shrink monotonically toward $0$:
  $$
  \lim_{n\to\infty}\left(\frac{2}{3}\right)^n = 0.
  $$

---

#### 2. $b_n = \left(\frac{3}{2}\right)^n$
- **Type of Behavior:** **Divergent to $+\infty$** (strictly increasing, unbounded).
- **Justification:** For any geometric sequence $r^n$ with $r > 1$, the terms grow exponentially without bound. Here, $r = \frac{3}{2} = 1.5 > 1$, so each term is $50\%$ larger than the previous one. Therefore:
  $$
  \lim_{n\to\infty}\left(\frac{3}{2}\right)^n = +\infty.
  $$

---

#### 3. $c_n = (-1)^n$
- **Type of Behavior:** **Divergent by oscillation** (bounded, alternating between $-1$ and $1$).
- **Justification:** The sequence alternates indefinitely: $-1, 1, -1, 1, \dots$. Consider its two subsequences:
  - For even indices ($n = 2k$): $c_{2k} = (-1)^{2k} = 1 \implies \lim_{k\to\infty} c_{2k} = 1$.
  - For odd indices ($n = 2k-1$): $c_{2k-1} = (-1)^{2k-1} = -1 \implies \lim_{k\to\infty} c_{2k-1} = -1$.

  A sequence converges if and only if all of its subsequences converge to the same limit. Because the even and odd subsequences approach different values ($1 \neq -1$), the limit does not exist.

---

#### 4. $d_n = \frac{(-1)^n}{n}$
- **Type of Behavior:** **Convergent to $0$** (alternating/oscillating, damped).
- **Justification:** Although the factor $(-1)^n$ alternates the sign on every term, the denominator $n$ forces the magnitude to shrink to $0$. For all $n \ge 1$, since $-1 \le (-1)^n \le 1$, we can bound the sequence as:
  $$
  -\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}.
  $$
  Since $\lim_{n\to\infty}\left(-\frac{1}{n}\right) = 0$ and $\lim_{n\to\infty}\frac{1}{n} = 0$, by the **Squeeze Theorem**:
  $$
  \lim_{n\to\infty}\frac{(-1)^n}{n} = 0.
  $$

---

### Summary Table

| Sequence | Behavior | Limit as $n \to \infty$ | Key Reason |
| :--- | :--- | :---: | :--- |
| $\left(\frac{2}{3}\right)^n$ | Convergent | $0$ | Geometric with $\lvert r \rvert < 1$ |
| $\left(\frac{3}{2}\right)^n$ | Divergent | $+\infty$ | Geometric with $r > 1$ |
| $(-1)^n$ | Divergent (oscillating) | Does not exist | Even/odd subsequences go to $1$ and $-1$ |
| $\frac{(-1)^n}{n}$ | Convergent (oscillating) | $0$ | Squeeze Theorem with $\pm \frac{1}{n}$ |

---

### Key Insight
Oscillation does **not** automatically prevent convergence. A sequence diverges by oscillation only when its swings fail to shrink; when the amplitude of the oscillation tends to $0$ (as in $\frac{(-1)^n}{n}$), the sequence still converges.