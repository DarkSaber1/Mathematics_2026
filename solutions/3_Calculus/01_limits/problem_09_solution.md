## Exercise 9. One-Sided Limits and an Asymptote

### Problem Definition
Analyze the left-hand and right-hand limits of

$$
f(x) = \frac{1}{x-2}
$$

as $x \to 2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Domain and Problem Point
The denominator $x - 2$ equals $0$ when $x = 2$, so $f(x)$ is undefined at $x = 2$. We must examine the behavior of $f(x)$ as $x$ approaches $2$ from the left ($x \to 2^-$) and from the right ($x \to 2^+$).

---

#### Step 2: Left-Hand Limit ($x \to 2^-$)
When $x$ approaches $2$ from the left, we have $x < 2$, which means $x - 2$ is a very small **negative** number ($x - 2 \to 0^-$).

Dividing the positive constant $1$ by a tiny negative number produces a negative number of arbitrarily large magnitude:

| $x$ | $x - 2$ | $f(x) = \frac{1}{x-2}$ |
| :---: | :---: | :---: |
| $1.9$ | $-0.1$ | $-10$ |
| $1.99$ | $-0.01$ | $-100$ |
| $1.999$ | $-0.001$ | $-1{,}000$ |

Therefore:

$$
\lim_{x\to 2^-} \frac{1}{x-2} = -\infty.
$$

---

#### Step 3: Right-Hand Limit ($x \to 2^+$)
When $x$ approaches $2$ from the right, we have $x > 2$, which means $x - 2$ is a very small **positive** number ($x - 2 \to 0^+$).

Dividing the positive constant $1$ by a tiny positive number produces a positive number of arbitrarily large magnitude:

| $x$ | $x - 2$ | $f(x) = \frac{1}{x-2}$ |
| :---: | :---: | :---: |
| $2.1$ | $+0.1$ | $+10$ |
| $2.01$ | $+0.01$ | $+100$ |
| $2.001$ | $+0.001$ | $+1{,}000$ |

Therefore:

$$
\lim_{x\to 2^+} \frac{1}{x-2} = +\infty.
$$

---

#### Step 4: Does the Two-Sided Limit Exist?
**No.** A two-sided limit $\lim_{x\to 2} f(x)$ exists only if both one-sided limits exist as finite numbers and are equal. Here:
- $\lim_{x\to 2^-} f(x) = -\infty$ (infinite, not finite),
- $\lim_{x\to 2^+} f(x) = +\infty$ (infinite, not finite),
- Moreover, the two sides go to opposite infinities ($-\infty \neq +\infty$).

Thus, $\lim_{x\to 2}\frac{1}{x-2}$ **does not exist**.

---

#### Step 5: Geometric Interpretation and Vertical Asymptote
Because at least one of the one-sided limits as $x \to 2$ is infinite, the vertical line **$x = 2$** is a **vertical asymptote** of the graph of $f(x)$.

On the graph (a hyperbola shifted $2$ units to the right from $y = \frac{1}{x}$):
- To the **left** of $x = 2$, the curve plunges downward toward $-\infty$, getting arbitrarily close to the dashed line $x = 2$ without ever touching it.
- To the **right** of $x = 2$, the curve shoots upward toward $+\infty$, also hugging the line $x = 2$ without touching it.
- As $x \to \pm\infty$, $f(x) \to 0$, so the $x$-axis ($y = 0$) is a horizontal asymptote.

---

### Final Results
- **Left-hand limit:** $\lim_{x\to 2^-}\frac{1}{x-2} = -\infty$
- **Right-hand limit:** $\lim_{x\to 2^+}\frac{1}{x-2} = +\infty$
- **Two-sided limit:** Does not exist
- **Vertical asymptote:** $x = 2$