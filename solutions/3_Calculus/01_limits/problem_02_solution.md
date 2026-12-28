## Exercise 2. Different Growth Rates

### Problem Definition
Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

---

### Detailed Mathematical Solution

#### Part 1: First Limit
$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
$$

The numerator has degree $1$ and the denominator has degree $2$. Divide both the numerator and the denominator by the highest power of $n$ in the denominator, which is $n^2$:

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4} = \lim_{n\to\infty}\frac{\frac{3n}{n^2}+\frac{1}{n^2}}{\frac{n^2}{n^2}+\frac{4}{n^2}} = \lim_{n\to\infty}\frac{\frac{3}{n}+\frac{1}{n^2}}{1+\frac{4}{n^2}}.
$$

Since $\lim_{n\to\infty}\frac{1}{n} = 0$ and $\lim_{n\to\infty}\frac{1}{n^2} = 0$:

$$
\frac{0+0}{1+0} = 0.
$$

---

#### Part 2: Second Limit
$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
$$

The numerator has degree $3$ and the denominator has degree $2$. Divide both the numerator and the denominator by the highest power of $n$ in the denominator, which is $n^2$:

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = \lim_{n\to\infty}\frac{\frac{2n^3}{n^2}-\frac{n}{n^2}}{\frac{5n^2}{n^2}+\frac{1}{n^2}} = \lim_{n\to\infty}\frac{2n-\frac{1}{n}}{5+\frac{1}{n^2}}.
$$

As $n \to \infty$, the numerator grows without bound ($2n - \frac{1}{n} \to +\infty$), while the denominator approaches a positive constant ($5 + \frac{1}{n^2} \to 5$). Therefore:

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = +\infty.
$$

---

### Comparison and General Observation
Comparing these two cases with Exercise 1 reveals that the limit at infinity of a rational expression $\frac{P(n)}{Q(n)}$—where $P(n)$ has degree $p$ with leading coefficient $a_p$ and $Q(n)$ has degree $q$ with leading coefficient $b_q \neq 0$—is completely governed by comparing the degrees $p$ and $q$:

1. **If $p < q$** (denominator has higher degree): The denominator grows faster than the numerator, so the limit is **$0$**.
2. **If $p = q$** (equal degrees, as in Exercise 1): The numerator and denominator grow at the same rate, so the limit is the ratio of their leading coefficients, **$\frac{a_p}{b_q}$**.
3. **If $p > q$** (numerator has higher degree): The numerator grows faster than the denominator, so the sequence diverges to **$+\infty$** or **$-\infty$** (depending on the sign of $\frac{a_p}{b_q}$).

---

### Final Results
- $\lim_{n\to\infty}\frac{3n+1}{n^2+4} = 0$
- $\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = +\infty$