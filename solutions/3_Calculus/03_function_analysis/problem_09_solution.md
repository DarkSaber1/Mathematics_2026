## Problem 9. An Oblique Asymptote

### Problem Definition
Analyze the asymptotes of

$$
f(x) = \frac{x^2 + 1}{x - 1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

---

### Detailed Mathematical Solution

#### Step 1: Domain and Vertical Asymptote
The denominator cannot be zero:

$$
x - 1 \neq 0 \implies x \neq 1.
$$

So the domain is $D_f = \mathbb{R} \setminus \{1\}$.

Check the one-sided limits as $x \to 1$:

$$
\lim_{x\to 1^-} \frac{x^2 + 1}{x - 1} = \frac{2}{0^-} = -\infty, \qquad \lim_{x\to 1^+} \frac{x^2 + 1}{x - 1} = \frac{2}{0^+} = +\infty.
$$

Therefore, **$x = 1$** is a **vertical asymptote**.

---

#### Step 2: Check for a Horizontal Asymptote
Since the degree of the numerator ($2$) is strictly greater than the degree of the denominator ($1$):

$$
\lim_{x\to +\infty} \frac{x^2 + 1}{x - 1} = +\infty, \qquad \lim_{x\to -\infty} \frac{x^2 + 1}{x - 1} = -\infty.
$$

Thus, there is **no horizontal asymptote**. Because the numerator's degree exceeds the denominator's degree by exactly $1$, there is an **oblique (slant) asymptote**.

---

#### Step 3: Polynomial Division
Divide $x^2 + 1$ by $x - 1$ using polynomial long division (or algebraic rearrangement):

$$
x^2 + 1 = (x^2 - 1) + 2 = (x - 1)(x + 1) + 2.
$$

Dividing both sides by $(x - 1)$ gives the exact decomposition:

$$
f(x) = \frac{x^2 + 1}{x - 1} = x + 1 + \frac{2}{x - 1}.
$$

- **Quotient (linear part):** $x + 1$
- **Remainder term:** $\frac{2}{x - 1}$

---

#### Step 4: Identify the Oblique Asymptote and Explain the Remainder Term
Compute the difference between $f(x)$ and the line $y = x + 1$ as $x \to \pm\infty$:

$$
\lim_{x\to \pm\infty} \bigl[f(x) - (x + 1)\bigr] = \lim_{x\to \pm\infty} \frac{2}{x - 1} = 0.
$$

**Why the remainder term vanishes for large $|x|$:** In the fraction $\frac{2}{x - 1}$, the numerator is a fixed constant ($2$), while the magnitude of the denominator $|x - 1|$ grows without bound as $|x| \to \infty$. Dividing a constant by an arbitrarily large number produces a value arbitrarily close to $0$.

Geometrically, this means the vertical distance between the graph of $f(x)$ and the line $y = x + 1$ shrinks to $0$ as $x \to \pm\infty$:
- For $x > 1$, $\frac{2}{x - 1} > 0$, so the graph approaches $y = x + 1$ from **above**.
- For $x < 1$, $\frac{2}{x - 1} < 0$, so the graph approaches $y = x + 1$ from **below**.

---

### Final Results

- **Domain:** $\mathbb{R} \setminus \{1\}$
- **Vertical asymptote:** $x = 1$
- **Horizontal asymptote:** None
- **Polynomial division:** $f(x) = x + 1 + \frac{2}{x - 1}$
- **Oblique asymptote:** $y = x + 1$ (since $\lim_{x\to\pm\infty} \frac{2}{x-1} = 0$)