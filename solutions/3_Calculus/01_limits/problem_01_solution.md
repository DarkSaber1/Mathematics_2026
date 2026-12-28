## Exercise 1. Dominant Terms in a Sequence

### Problem Definition
Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Dominant Term
The numerator $4n^2 - 3n + 1$ and the denominator $2n^2 + 5n - 7$ are both polynomials of degree $2$. The highest power of $n$ present is $n^2$.

#### Step 2: Divide Numerator and Denominator by $n^2$
To isolate the behavior as $n \to \infty$, factor out $n^2$ from both the numerator and the denominator (equivalently, divide every term by $n^2$):

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} = \lim_{n\to\infty}\frac{n^2\left(4 - \frac{3}{n} + \frac{1}{n^2}\right)}{n^2\left(2 + \frac{5}{n} - \frac{7}{n^2}\right)} = \lim_{n\to\infty}\frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}.
$$

#### Step 3: Evaluate the Limit
Using the standard limits $\lim_{n\to\infty}\frac{1}{n} = 0$ and $\lim_{n\to\infty}\frac{1}{n^2} = 0$, apply the limit laws:

$$
\lim_{n\to\infty}\frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}} = \frac{4 - 0 + 0}{2 + 0 - 0} = \frac{4}{2} = 2.
$$

---

### Explanation: Why Highest-Degree Terms Determine the Result
As $n$ grows without bound ($n \to \infty$), $n^2$ grows much faster than both $n$ and the constant terms. When we divide through by the dominant power $n^2$, all lower-degree terms become fractions with $n$ or $n^2$ in the denominator, which shrink to $0$. Consequently, the lower-degree terms become negligible compared to the leading terms, and only the ratio of the leading coefficients ($\frac{4}{2} = 2$) survives in the limit.

---

### Final Result
$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} = 2
$$