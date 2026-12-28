## Exercise 6. From a Sequence to a Function — Limit at Infinity

### Problem Definition
Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Dominant Term
Both the numerator $3x^2 - x + 1$ and the denominator $5x^2 + 4x - 2$ are polynomials of degree $2$. The dominant term as $x \to \infty$ is $x^2$.

#### Step 2: Divide Numerator and Denominator by $x^2$
For $x \neq 0$, divide both the numerator and the denominator by $x^2$:

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} = \lim_{x\to\infty}\frac{\frac{3x^2}{x^2} - \frac{x}{x^2} + \frac{1}{x^2}}{\frac{5x^2}{x^2} + \frac{4x}{x^2} - \frac{2}{x^2}} = \lim_{x\to\infty}\frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}}.
$$

#### Step 3: Evaluate the Limit
Since $\lim_{x\to\infty}\frac{1}{x} = 0$ and $\lim_{x\to\infty}\frac{1}{x^2} = 0$, applying the limit laws gives:

$$
\lim_{x\to\infty}\frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}} = \frac{3 - 0 + 0}{5 + 0 - 0} = \frac{3}{5}.
$$

---

### Comparison with Exercise 1

| Aspect | Sequence (Exercise 1) | Function (Exercise 6) |
| :--- | :--- | :--- |
| **Domain** | Discrete natural numbers $n \in \mathbb{N}$ | Continuous real numbers $x \in \mathbb{R}$ |
| **Direction of Infinity** | Only $n \to +\infty$ | Both $x \to +\infty$ and $x \to -\infty$ can be studied |
| **Algebraic Technique** | Divide by highest power ($n^2$) | Divide by highest power ($x^2$) |
| **Key Limit Fact Used** | $\lim_{n\to\infty}\frac{1}{n^k} = 0$ ($k > 0$) | $\lim_{x\to\infty}\frac{1}{x^k} = 0$ ($k > 0$) |

- **What stays the same:** The core algebraic strategy is identical. We isolate the highest-degree term, divide through by it, apply the fact that reciprocal powers vanish at infinity, and take the ratio of the leading coefficients.
- **What changes:** The variable $n$ jumps through discrete integers ($1, 2, 3, \dots$), whereas $x$ varies continuously over the real line. For functions, it is also meaningful to ask about $x \to -\infty$ (though for a rational function where numerator and denominator have equal degrees, the limit as $x \to -\infty$ is the same).

---

### Final Result
$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} = \frac{3}{5}
$$